# 04. RAG — Retrieval-Augmented Generation

## 폴더 구조

| 폴더 | 내용 |
|------|------|
| [Vector_DB](./Vector_DB/) | Pinecone, Weaviate, Chroma, FAISS 등 |
| [Chunking](./Chunking/) | 문서 분할 전략 |

## RAG 파이프라인

```
문서 수집 → 청킹 → 임베딩 → 벡터 DB 저장
                                    ↓
사용자 쿼리 → 쿼리 임베딩 → 유사도 검색 → 컨텍스트 주입 → LLM 생성
```

## 주요 주제

- Naive RAG vs Advanced RAG vs Modular RAG
- 청킹 전략 (Fixed, Semantic, Hierarchical)
- 임베딩 모델 선택 (OpenAI, BGE, E5 등)
- 하이브리드 검색 (Dense + Sparse)
- Re-ranking
- HyDE (Hypothetical Document Embeddings)
- GraphRAG
