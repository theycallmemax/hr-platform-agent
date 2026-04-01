# Spec: Retriever (RAG Service)

> Модуль: RAG Service
> Ответственность: Поиск по базе знаний (KB), дешёвый FAQ fast path и генерация ответов с источниками

---

## 1. Источники данных

| Источник | Формат | Объём (PoC) | Обновление |
|----------|--------|-------------|------------|
| Регламенты и инструкции | MD | ~50 документов | Статичная KB (PoC); ручная загрузка |
| FAQ | MD | ~100 вопрос-ответ | Статичная KB |
| Описания модулей платформы | MD | ~10 документов | Статичная KB |

**Ограничения PoC:**
- KB статична — нет автоматического обновления.
- Все документы проверены вручную на отсутствие PII.
- Документы проверены на отсутствие injection-паттернов.

---

## 1.1. Режимы retrieval

RAG Service работает в двух режимах:

1. **FAQ Fast Path** — дешёвый путь без LLM: пользовательский вопрос сравнивается с curated FAQ-вопросами по cosine similarity. При high-confidence совпадении сервис сразу возвращает готовый ответ и источник.
2. **Agentic RAG** — основной путь для сложных вопросов: запрос может быть разбит на 2+ подзапроса, каждый подзапрос проходит retrieval отдельно, после чего LLM собирает единый ответ.

---

## 2. Indexing Pipeline

### 2.1. Loader

```python
# Поддерживаемые форматы
SUPPORTED_FORMATS = [".md"]

# Структура документа после загрузки
class RawDocument(BaseModel):
    content: str          # Текст документа
    metadata: DocMetadata

class DocMetadata(BaseModel):
    source_id: str        # Уникальный ID документа
    title: str            # Название
    file_path: str        # Путь к файлу
    format: str           # md
    role_access: list[str]  # Роли, имеющие доступ: ["recruiter", "hiring_manager", "admin"]
    category: str         # Категория: "faq", "regulation", "module_doc"
    last_updated: datetime
```

### 2.2. Chunking

| Параметр | Значение | Обоснование |
|----------|----------|-------------|
| Метод | `RecursiveCharacterTextSplitter` (LangChain) | Учитывает структуру документа (заголовки, параграфы) |
| Chunk size | 512 токенов | Баланс контекста и гранулярности; укладывается в context budget |
| Chunk overlap | 64 токена | Сохраняет связность на границах чанков |
| Разделители | `["\n\n", "\n", ". ", " "]` | Приоритет: параграф → строка → предложение → слово |

```python
class Chunk(BaseModel):
    chunk_id: str           # UUID
    content: str            # Текст чанка
    embedding: list[float]  # Вектор (заполняется на этапе embedding)
    metadata: ChunkMetadata

class ChunkMetadata(BaseModel):
    source_id: str          # ID родительского документа
    title: str              # Название документа
    chunk_index: int        # Порядковый номер чанка в документе
    role_access: list[str]  # Наследуется от документа
    category: str           # Наследуется от документа
```

### 2.3. Embedding

| Параметр | Значение |
|----------|----------|
| Модель | `bge-m3` |
| Dense размерность | 1024 |
| Sparse представление | lexical / sparse weights из `bge-m3` |
| Batch size | 100 чанков |
| Нормализация | L2 normalize (для cosine similarity) |

### 2.4. Хранение (Qdrant)

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url=QDRANT_URL)

client.recreate_collection(
    collection_name="kb_chunks",
    vectors_config={
        "dense": models.VectorParams(
            size=1024,  # bge-m3 dense vector
            distance=models.Distance.COSINE,
        )
    },
    sparse_vectors_config={
        "sparse": models.SparseVectorParams()
    },
    hnsw_config=models.HnswConfigDiff(
        m=16,
        ef_construct=200,
    ),
)
```

Для PoC используем **hybrid search**:
- dense vector от `bge-m3` для semantic matching;
- sparse vector от `bge-m3` для lexical / keyword matching;
- fusion в Qdrant (`RRF`) перед reranking.

Payload для каждой точки:

```json
{
  "source_id": "kb-001",
  "title": "Как читать скоринг кандидата",
  "chunk_index": 3,
  "role_access": ["recruiter", "admin"],
  "category": "instruction"
}
```

---

## 3. Retrieval Pipeline (онлайн)

### 3.0. High-level flow

```text
Query
  -> FAQ Fast Path
     -> exact/high-confidence FAQ match? -> return answer without LLM
  -> otherwise Agentic RAG
     -> query decomposition (optional)
     -> dense + sparse embedding
     -> Qdrant hybrid search
     -> reranking
     -> answer synthesis
```

### 3.1. FAQ Fast Path

| Параметр | Значение |
|----------|----------|
| Назначение | Быстро и дёшево отвечать на частые вопросы без вызова LLM |
| Источник | Отдельный curated FAQ-список (`question`, `answer`, `source_id`, `role_access`) |
| Поиск | Embedding user query + cosine similarity по FAQ-вопросам |
| Порог срабатывания | `FAQ_SIMILARITY_THRESHOLD = 0.92` |
| Выход | Готовый ответ + источник |

Если найден один high-confidence FAQ match, `RAG Service`:
- не вызывает LLM,
- не делает reranking,
- сразу возвращает `answer`, `sources`, `confidence=high`, `retrieval_mode=faq_fast_path`.

### 3.2. Query Decomposition / Agentic RAG

| Параметр | Значение |
|----------|----------|
| Назначение | Обработка сложных запросов, в которых пользователь задаёт 2+ связанных вопроса в одном сообщении |
| Метод | LLM или лёгкий rule-based detector определяет, нужен ли разбор на подзапросы |
| Выход | Список из 1..N подзапросов |
| Когда пропускается | Если вопрос одиночный и не требует декомпозиции |

Пример:

```text
"Как считается скоринг кандидата и что означает статус strong fit?"
-> ["Как считается скоринг кандидата?", "Что означает статус strong fit?"]
```

### 3.3. Hybrid Search

```python
# Параметры поиска
SEARCH_TOP_K = 20          # Кандидатов для reranking
SIMILARITY_THRESHOLD = 0.3  # Минимальный dense score cutoff
EF_SEARCH = 100            # HNSW search параметр (точность vs скорость)
FUSION = "RRF"             # Reciprocal Rank Fusion
```

```python
from qdrant_client import models

role_filter = models.Filter(
    must=[
        models.FieldCondition(
            key="role_access",
            match=models.MatchAny(any=user_roles),
        )
    ]
)

hits = client.query_points(
    collection_name="kb_chunks",
    prefetch=[
        models.Prefetch(
            query=dense_query_embedding,
            using="dense",
            limit=20,
            filter=role_filter,
        ),
        models.Prefetch(
            query=models.SparseVector(
                indices=sparse_query.indices,
                values=sparse_query.values,
            ),
            using="sparse",
            limit=20,
            filter=role_filter,
        ),
    ],
    query=models.FusionQuery(fusion=models.Fusion.RRF),
    limit=20,
    with_payload=True,
)
```

Поиск выполняется отдельно для каждого подзапроса, если активирован режим Agentic RAG.

Зачем hybrid search:
- dense retrieval лучше ловит семантически близкие формулировки;
- sparse retrieval лучше поднимает точные термины, статусы, названия полей и аббревиатуры;
- fusion повышает recall перед reranking.

### 3.4. Reranking

| Параметр | Значение |
|----------|----------|
| Модель | `bge-reranker-v2-m3` (self-hosted) или `cohere-rerank-v3` (API) |
| Input | Query + 20 candidate chunks |
| Output | Top-5 chunks с reranker scores |
| Timeout | 2s |
| Fallback | Если reranker недоступен → используем top-5 по fused hybrid ranking (без reranking) |

```python
class RerankResult(BaseModel):
    chunks: list[ScoredChunk]  # Top-5, sorted by reranker score

class ScoredChunk(BaseModel):
    chunk_id: str
    content: str
    source_id: str
    title: str
    hybrid_score: float    # Score после dense+sparse fusion
    rerank_score: float    # Cross-encoder score
```

### 3.5. Answer Generation

```python
ANSWER_SYSTEM_PROMPT = """
Ты — помощник HR AI Platform. Отвечай на вопрос пользователя ТОЛЬКО на основе 
предоставленных фрагментов базы знаний.

Правила:
1. Если ответ есть в фрагментах — отвечай и цитируй источник [source_id].
2. Если ответа нет — честно скажи: «Не нашёл ответ в базе знаний».
3. Не выдумывай информацию, не используй знания вне предоставленных фрагментов.
4. Отвечай на русском языке.
5. Будь лаконичен, но полон.
6. Если исходное сообщение содержало несколько вопросов, ответь на каждый из них явно.
"""

class KBAnswer(BaseModel):
    answer: str                # Текст ответа
    sources: list[SourceRef]   # Цитируемые источники
    confidence: float          # 0.0-1.0, на основе reranker scores
    no_answer: bool            # True если ответ не найден
    retrieval_mode: str        # faq_fast_path | rag_single | rag_multi

class SourceRef(BaseModel):
    source_id: str
    title: str
    snippet: str  # Релевантный фрагмент из чанка (≤200 chars)
```

---

## 4. Ограничения и Edge Cases

| Ситуация | Поведение |
|----------|-----------|
| FAQ match выше threshold | Возвращаем готовый ответ без LLM |
| 0 чанков выше threshold | `no_answer=True`, предлагаем создать заявку |
| Reranker недоступен | Fallback на top-5 по vector similarity |
| Embedding API недоступен | Retry 3x; если failed → «Сервис временно недоступен» |
| Запрос на языке, отличном от RU/EN | Попытка обработать; quality не гарантируется |
| Чанки из разных документов противоречат | LLM отмечает расхождение в ответе |
| Пользователь с ролью без доступа к релевантным документам | 0 чанков → `no_answer=True` (payload filter по `role_access`) |
| В сообщении 2+ вопроса | Query decomposition → отдельный retrieval по каждому подзапросу → единый финальный ответ |

---

## 5. Метрики качества

| Метрика | Target | Как измеряется |
|---------|--------|----------------|
| FAQ fast-path hit rate | Monitor | Доля запросов, закрытых без LLM |
| Retrieval precision@5 | ≥ 80% | Доля релевантных чанков в top-5 (ручная разметка + LLM-judge) |
| Retrieval recall | ≥ 70% | Доля найденных релевантных чанков из всех существующих |
| Answer faithfulness | ≥ 90% | Доля ответов, подтверждённых источниками (LLM-judge eval) |
| Answer relevance | ≥ 85% | Соответствие ответа вопросу (LLM-judge eval) |
| Chunk utilization | ≥ 60% | Доля чанков из retrieved, использованных в ответе |
| p95 latency (e2e) | ≤ 5s | Langfuse trace duration |
