# LangChain & LangGraph

> 작성일: 2026-06-24

## LangChain 개요

LLM 애플리케이션 구축을 위한 파이썬/자바스크립트 프레임워크.  
체인(Chain), 에이전트, 메모리, RAG 파이프라인을 추상화.

### 핵심 컴포넌트

| 컴포넌트 | 역할 |
|----------|------|
| **LLM / ChatModel** | 언어 모델 래퍼 |
| **PromptTemplate** | 프롬프트 구성 |
| **Chain** | 컴포넌트 연결 파이프라인 |
| **Retriever** | 문서 검색 인터페이스 |
| **Memory** | 대화 기록 관리 |
| **Tool** | 외부 기능 연결 |
| **Agent** | 툴 선택 및 실행 |

### LCEL (LangChain Expression Language)

파이프(`|`) 연산자로 체인 구성:

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

llm = ChatAnthropic(model="claude-sonnet-4-6")

prompt = ChatPromptTemplate.from_messages([
    ("system", "당신은 친절한 AI 어시스턴트입니다."),
    ("human", "{question}")
])

chain = prompt | llm | StrOutputParser()
result = chain.invoke({"question": "RAG란 무엇인가요?"})
```

### RAG 파이프라인

```python
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain.chains import RetrievalQA

vectorstore = Chroma(embedding_function=OpenAIEmbeddings())
retriever = vectorstore.as_retriever(search_kwargs={"k": 4})

qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=retriever,
    return_source_documents=True
)
```

---

## LangGraph 개요

LangChain 위에 구축된 **상태 기계(State Machine)** 기반 에이전트 프레임워크.  
복잡한 멀티스텝, 분기, 루프 에이전트 흐름을 그래프로 정의.

### 왜 LangGraph인가

단순 체인의 한계:
- 조건 분기 불가
- 루프/재시도 불가
- 에이전트 상태 추적 어려움

LangGraph가 해결:
- 노드(Node) = 처리 단계
- 엣지(Edge) = 전환 조건
- 상태(State) = 공유 데이터

### 기본 구조

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Annotated
import operator

# 1. 상태 정의
class AgentState(TypedDict):
    messages: Annotated[list, operator.add]
    next_step: str

# 2. 노드 함수 정의
def call_llm(state: AgentState):
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

def call_tool(state: AgentState):
    # 도구 실행 로직
    return {"messages": [...]}

def should_continue(state: AgentState):
    last_msg = state["messages"][-1]
    if last_msg.tool_calls:
        return "tool"
    return END

# 3. 그래프 구성
graph = StateGraph(AgentState)
graph.add_node("llm", call_llm)
graph.add_node("tool", call_tool)

graph.set_entry_point("llm")
graph.add_conditional_edges("llm", should_continue, {"tool": "tool", END: END})
graph.add_edge("tool", "llm")

app = graph.compile()
result = app.invoke({"messages": [HumanMessage("날씨 알려줘")]})
```

## LangChain vs LangGraph 선택

| 상황 | 선택 |
|------|------|
| 단순 RAG, Q&A | LangChain LCEL |
| 멀티스텝 에이전트 | LangGraph |
| 조건 분기 필요 | LangGraph |
| 인간 개입(Human-in-the-loop) | LangGraph |
| 프로토타입 빠르게 | LangChain |
