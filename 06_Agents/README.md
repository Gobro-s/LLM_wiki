# 06. Agents — AI 에이전트

## 폴더 구조

| 폴더 | 내용 |
|------|------|
| [Frameworks](./Frameworks/) | LangChain, LlamaIndex, AutoGen 등 |
| [Tool_Use](./Tool_Use/) | Function Calling, 도구 설계 |
| [Multi_Agent](./Multi_Agent/) | 멀티 에이전트 시스템 |

## 에이전트 구성요소

- **Planning** — 목표 분해 및 계획 수립
- **Memory** — 단기/장기 기억 관리
- **Tools** — 외부 API, 코드 실행, 검색
- **Action** — 실제 작업 실행

## 주요 패턴

| 패턴 | 설명 |
|------|------|
| ReAct | 추론(Reason) + 행동(Act) 반복 |
| Plan & Execute | 선 계획 후 실행 |
| Reflection | 자기 평가 및 수정 |
| Multi-Agent | 역할별 에이전트 협력 |

## 주요 프레임워크

- LangChain / LangGraph
- LlamaIndex
- AutoGen (Microsoft)
- CrewAI
- Claude MCP (Model Context Protocol)
