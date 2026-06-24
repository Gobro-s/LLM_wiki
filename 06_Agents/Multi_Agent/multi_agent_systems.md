# 멀티 에이전트 시스템 (Multi-Agent Systems)

> 작성일: 2026-06-24

## 개요

단일 에이전트의 한계를 극복하기 위해 여러 에이전트가 협력해 복잡한 태스크를 처리.

### 단일 에이전트의 한계

- 컨텍스트 창 크기 제한
- 긴 태스크에서 집중력 저하
- 동시 병렬 처리 불가
- 특수 역할 분리 어려움

## 주요 아키텍처 패턴

### 1. Orchestrator-Subagent 패턴

```
오케스트레이터 (계획·조율)
    ├── 서브에이전트 A (연구 담당)
    ├── 서브에이전트 B (코드 작성 담당)
    └── 서브에이전트 C (검토 담당)
```

오케스트레이터가 태스크를 분해해 각 서브에이전트에 위임, 결과를 통합.

### 2. Peer-to-Peer 패턴

에이전트들이 수평적으로 메시지를 교환하며 협력:
```
에이전트 A ↔ 에이전트 B ↔ 에이전트 C
```

### 3. Supervisor 패턴 (LangGraph)

```python
from langgraph.graph import StateGraph
from langchain_core.messages import HumanMessage

# 슈퍼바이저가 어느 에이전트에게 작업 위임할지 결정
def supervisor(state):
    # LLM이 next 에이전트 선택
    response = supervisor_llm.invoke(state["messages"])
    return {"next": response.next_agent}

graph = StateGraph(...)
graph.add_node("supervisor", supervisor)
graph.add_node("researcher", research_agent)
graph.add_node("coder", coding_agent)

# 슈퍼바이저 결정에 따라 라우팅
graph.add_conditional_edges("supervisor", lambda x: x["next"], {
    "researcher": "researcher",
    "coder": "coder",
    "FINISH": END
})
```

## CrewAI

역할(Role) 기반 멀티 에이전트 프레임워크:

```python
from crewai import Agent, Task, Crew

# 에이전트 정의 (역할, 목표, 배경)
researcher = Agent(
    role="Senior Research Analyst",
    goal="최신 AI 트렌드를 조사하고 분석한다",
    backstory="10년 경력의 AI 연구 전문가",
    tools=[search_tool, web_scraper],
    llm=llm
)

writer = Agent(
    role="Content Writer",
    goal="연구 결과를 바탕으로 블로그 포스트를 작성한다",
    backstory="기술 블로그 전문 작가",
    llm=llm
)

# 태스크 정의
research_task = Task(
    description="2026년 LLM 주요 발전 사항 조사",
    agent=researcher,
    expected_output="불릿 포인트 형태의 조사 결과"
)

write_task = Task(
    description="조사 결과를 바탕으로 1000자 블로그 포스트 작성",
    agent=writer,
    expected_output="마크다운 형식의 블로그 포스트",
    context=[research_task]  # 이전 태스크 결과 활용
)

# 크루 실행
crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    verbose=True
)
result = crew.kickoff()
```

## AutoGen (Microsoft)

대화 기반 멀티 에이전트:

```python
from autogen import AssistantAgent, UserProxyAgent

assistant = AssistantAgent(
    name="assistant",
    llm_config={"model": "gpt-4o"}
)

user_proxy = UserProxyAgent(
    name="user_proxy",
    code_execution_config={"work_dir": "coding"},
    human_input_mode="TERMINATE"  # 종료 조건 충족 시 자동 종료
)

# 에이전트 간 대화로 태스크 해결
user_proxy.initiate_chat(
    assistant,
    message="피보나치 수열을 계산하는 파이썬 코드를 작성하고 테스트해주세요."
)
```

## 설계 고려사항

| 항목 | 고려 내용 |
|------|----------|
| **통신 방식** | 메시지 큐 vs 직접 호출 |
| **상태 공유** | 중앙 상태 저장소 vs 메시지 패싱 |
| **오류 처리** | 에이전트 실패 시 재시도/폴백 |
| **무한 루프** | 최대 반복 횟수 제한 |
| **비용 관리** | LLM 호출 수 모니터링 |
| **Human-in-the-loop** | 중요 결정 시 인간 개입 포인트 |
