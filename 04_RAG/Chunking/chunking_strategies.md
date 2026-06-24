# 청킹 전략 (Chunking Strategies)

> 작성일: 2026-06-24

## 개요

RAG에서 **청킹**은 긴 문서를 LLM 컨텍스트 창에 맞게 분할하는 과정.  
청킹 방식이 검색 품질에 직접적인 영향을 미침.

## 청킹 방식 비교

| 방식 | 설명 | 장점 | 단점 |
|------|------|------|------|
| **Fixed-Size** | 고정 토큰/문자 수로 분할 | 단순, 빠름 | 문장/문단 중간 절단 |
| **Recursive** | 구분자 계층으로 분할 | 의미 단위 보존 | 크기 불균일 |
| **Semantic** | 의미 유사도 기반 분할 | 주제 일관성 | 계산 비용 높음 |
| **Document-Aware** | 문서 구조 활용 (헤더, 섹션) | 구조 보존 | 비정형 문서에 약함 |
| **Hierarchical** | 부모-자식 청크 구조 | 정밀도 + 문맥 동시 확보 | 구현 복잡 |

## Fixed-Size Chunking

```python
from langchain.text_splitter import CharacterTextSplitter

splitter = CharacterTextSplitter(
    chunk_size=500,       # 문자 수 기준
    chunk_overlap=50,     # 청크 간 겹침 (문맥 연속성)
    separator="\n"
)
chunks = splitter.split_text(document)
```

- `chunk_overlap`: 문장이 청크 경계에서 잘릴 때 앞 청크와 일부 겹쳐 문맥 유지
- 일반적으로 overlap은 chunk_size의 10~20%

## Recursive Character Splitting

LangChain 기본값. 구분자 우선순위: `\n\n` → `\n` → `. ` → ` ` → ``

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=100,
    separators=["\n\n", "\n", ". ", " ", ""]
)
chunks = splitter.split_text(document)
```

## Semantic Chunking

임베딩을 이용해 의미 변화 지점에서 분할:

```python
from langchain_experimental.text_splitter import SemanticChunker
from langchain_openai import OpenAIEmbeddings

splitter = SemanticChunker(
    OpenAIEmbeddings(),
    breakpoint_threshold_type="percentile",  # 상위 X%의 의미 변화에서 분할
    breakpoint_threshold_amount=95
)
chunks = splitter.split_text(document)
```

**동작 원리:**
1. 문장 단위로 임베딩 생성
2. 인접 문장 간 코사인 거리 계산
3. 거리가 임계값 초과하는 지점에서 분할

## Hierarchical (Parent-Child) Chunking

검색은 소형 청크로 정밀하게, LLM에 주입할 때는 부모 청크로 문맥 제공:

```python
from langchain.retrievers import ParentDocumentRetriever
from langchain.storage import InMemoryStore
from langchain.text_splitter import RecursiveCharacterTextSplitter

# 부모: 큰 청크 (문맥용)
parent_splitter = RecursiveCharacterTextSplitter(chunk_size=2000)
# 자식: 작은 청크 (검색용)
child_splitter = RecursiveCharacterTextSplitter(chunk_size=400)

retriever = ParentDocumentRetriever(
    vectorstore=vectorstore,
    docstore=InMemoryStore(),
    child_splitter=child_splitter,
    parent_splitter=parent_splitter,
)
```

## 청킹 크기 선택 기준

| 상황 | 권장 chunk_size |
|------|----------------|
| 사실 기반 Q&A | 200~500 토큰 |
| 요약/분석 | 500~1000 토큰 |
| 코드 파일 | 함수/클래스 단위 |
| 법률/논문 문서 | 단락 단위 (Hierarchical 추천) |

## 청킹 성능 평가

```python
# 청크가 너무 크면: 관련 없는 내용이 컨텍스트에 포함됨 (노이즈)
# 청크가 너무 작으면: 문맥 부족으로 LLM이 잘못 해석

# 평가 지표:
# - Context Precision: 검색된 청크 중 실제 관련 비율
# - Context Recall: 관련 정보가 검색에 포함된 비율
```
