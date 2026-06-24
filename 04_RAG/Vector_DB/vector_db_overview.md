# 벡터 데이터베이스 (Vector Database)

> 작성일: 2026-06-23

## 개요

텍스트, 이미지 등을 **고차원 벡터(임베딩)**로 변환해 저장하고,  
**의미적 유사도(코사인 유사도 등)**로 빠르게 검색하는 데이터베이스.

## 왜 필요한가

일반 DB의 한계:
```sql
-- 이건 됨 (정확한 키워드 매칭)
SELECT * FROM docs WHERE text LIKE '%인공지능%'

-- 이건 안 됨 (의미 기반 검색)
-- "AI" 검색 시 "인공지능", "머신러닝" 문서도 찾고 싶음
```

벡터 DB로 해결:
```
"AI"의 임베딩 벡터 → 유사한 벡터(인공지능, ML, 딥러닝) 검색
```

## 주요 벡터 DB 비교

| DB | 유형 | 특징 | 적합한 상황 |
|----|------|------|-----------|
| **Chroma** | 오픈소스 | 로컬 사용 쉬움, Python 친화적 | 프로토타입, 소규모 |
| **FAISS** | 라이브러리 | Meta 개발, 매우 빠름, 서버 미제공 | 연구, 대규모 배치 |
| **Pinecone** | 클라우드 | 완전 관리형, 확장성 | 프로덕션 (유료) |
| **Weaviate** | 오픈소스/클라우드 | GraphQL, 하이브리드 검색 | 복잡한 쿼리 |
| **Qdrant** | 오픈소스 | Rust 기반, 빠름, 필터링 강력 | 프로덕션 오픈소스 |
| **Milvus** | 오픈소스 | 대규모, 클라우드 네이티브 | 대기업 온프레미스 |
| **pgvector** | PostgreSQL 확장 | 기존 PG 인프라 활용 | 기존 PG 사용자 |

## 핵심 개념

### 임베딩 (Embedding)
텍스트 → 숫자 벡터:
```python
from openai import OpenAI

client = OpenAI()
response = client.embeddings.create(
    input="인공지능이란 무엇인가",
    model="text-embedding-3-small"
)
vector = response.data[0].embedding  # 1536차원 벡터
```

### 유사도 측정
```python
import numpy as np

# 코사인 유사도 (방향 기반, 길이 무관) — 가장 많이 사용
def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

# 내적 (Inner Product) — 정규화된 벡터에서 코사인과 동일
# L2 거리 (유클리드) — 절대 거리 기반
```

### ANN (Approximate Nearest Neighbor)
정확한 최근접 이웃 검색은 O(N), 대규모에서 불가능 → 근사 검색으로 속도 확보:
- **HNSW**: 계층적 그래프 구조, 빠르고 정확도 높음 (Chroma, Qdrant 기본값)
- **IVF**: 클러스터로 분할 후 후보군 검색 (FAISS)
- **ScaNN**: Google 개발, 매우 빠름

## Chroma 사용 예시

```python
import chromadb
from chromadb.utils import embedding_functions

# 클라이언트 초기화
client = chromadb.PersistentClient(path="./chroma_db")

# OpenAI 임베딩 함수 설정
openai_ef = embedding_functions.OpenAIEmbeddingFunction(
    api_key="YOUR_API_KEY",
    model_name="text-embedding-3-small"
)

# 컬렉션 생성
collection = client.get_or_create_collection(
    name="documents",
    embedding_function=openai_ef
)

# 문서 추가
collection.add(
    documents=["LLM은 대규모 언어 모델입니다", "Transformer는 2017년 발표되었습니다"],
    ids=["doc1", "doc2"],
    metadatas=[{"source": "wiki"}, {"source": "paper"}]
)

# 유사도 검색
results = collection.query(
    query_texts=["언어 모델에 대해 알려줘"],
    n_results=2
)
print(results['documents'])
```

## Qdrant 사용 예시

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct

client = QdrantClient(":memory:")  # 또는 host="localhost"

# 컬렉션 생성
client.create_collection(
    collection_name="docs",
    vectors_config=VectorParams(size=1536, distance=Distance.COSINE)
)

# 벡터 삽입
client.upsert(
    collection_name="docs",
    points=[
        PointStruct(id=1, vector=[...], payload={"text": "내용", "source": "file.pdf"})
    ]
)

# 검색 (필터 포함)
results = client.search(
    collection_name="docs",
    query_vector=query_embedding,
    query_filter={"must": [{"key": "source", "match": {"value": "file.pdf"}}]},
    limit=5
)
```

## 하이브리드 검색

벡터 검색(의미) + 키워드 검색(정확도)를 결합:

```
BM25 점수 (키워드) + 벡터 유사도 (의미)
             ↓
         RRF (Reciprocal Rank Fusion) 로 통합
```

- Weaviate, Qdrant, Elasticsearch 지원
- 단독 벡터 검색보다 대부분 성능 향상
