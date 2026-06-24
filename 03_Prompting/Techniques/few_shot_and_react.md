# Few-shot 프롬프팅 & ReAct

> 작성일: 2026-06-23

---

## Few-shot 프롬프팅

### 개요

모델에게 **예시(demonstration)를 제공**하여 원하는 출력 형식이나 태스크를 학습시키는 기법.  
추가 학습(fine-tuning) 없이 컨텍스트만으로 "행동 방식"을 지정.

### 유형

| 유형 | 예시 수 | 특징 |
|------|--------|------|
| Zero-shot | 0개 | 지시만으로 수행 |
| One-shot | 1개 | 최소 예시 |
| Few-shot | 2~10개 | 일반적 few-shot |
| Many-shot | 수십~수백 | 긴 컨텍스트 모델에서 효과적 |

### 예시 (감성 분석)

```
텍스트: "이 영화는 정말 감동적이었어요"
감성: 긍정

텍스트: "배송이 너무 늦었고 품질도 실망스러워요"
감성: 부정

텍스트: "그냥 평범했어요. 특별하지 않았습니다"
감성: 중립

텍스트: "서비스가 친절하고 음식도 맛있었습니다!"
감성: [모델이 "긍정"을 출력]
```

### 좋은 예시 선택 기준

1. **다양성**: 다른 패턴을 커버하는 예시
2. **명확성**: 모호하지 않은 예시
3. **순서**: 어려운 예시를 나중에 (최근 예시가 더 영향력 큼)
4. **분포**: 실제 데이터 분포 반영

### 예시 검색 (Dynamic Few-shot)

모든 예시를 프롬프트에 넣는 대신, 현재 쿼리와 **유사한 예시를 검색**:

```python
# 벡터 검색으로 관련 예시 찾기
query_embedding = embed(current_query)
relevant_examples = vector_db.search(query_embedding, k=5)
prompt = format_few_shot(relevant_examples, current_query)
```

---

## ReAct (Reasoning + Acting)

> 논문: Yao et al., 2022 (Princeton & Google)

### 개요

LLM이 **추론(Thought)과 행동(Action)을 번갈아 수행**하는 에이전트 패턴.  
외부 도구를 사용하면서 단계별로 문제를 해결.

### 기본 패턴

```
Thought: [현재 상황 분석 및 다음 행동 계획]
Action: [tool_name][input]
Observation: [도구 실행 결과]
Thought: [결과를 바탕으로 다음 계획]
Action: [다음 도구 호출]
...
Answer: [최종 답]
```

### 예시

```
질문: "2024년 노벨 물리학상 수상자는 누구이고, 그 사람의 나이는?"

Thought: 노벨 물리학상 수상자를 검색해야 한다.
Action: search["2024 노벨 물리학상 수상자"]
Observation: 2024년 노벨 물리학상은 존 홉필드와 제프리 힌튼이 수상했다.

Thought: 제프리 힌튼의 나이를 확인해야 한다.
Action: search["제프리 힌튼 나이 생년월일"]
Observation: 제프리 힌튼은 1947년 12월 6일생이다.

Thought: 2024년 기준 힌튼은 76세이다.
Answer: 2024년 노벨 물리학상은 존 홉필드와 제프리 힌튼이 수상했으며,
        힌튼은 1947년생으로 수상 당시 76세였다.
```

### 일반 프롬프팅 vs ReAct

| 항목 | 일반 | ReAct |
|------|------|-------|
| 외부 정보 | 불가 | 실시간 검색 가능 |
| 계산 | 오류 가능 | 코드 실행으로 정확 |
| 다단계 태스크 | 어려움 | 자연스럽게 처리 |
| 오류 수정 | 불가 | 관찰 후 재시도 |
| 투명성 | 낮음 | Thought로 추론 공개 |

### ReAct 구현 (LangChain)

```python
from langchain import hub
from langchain.agents import create_react_agent, AgentExecutor
from langchain_community.tools import DuckDuckGoSearchRun
from langchain_anthropic import ChatAnthropic

tools = [DuckDuckGoSearchRun()]
llm = ChatAnthropic(model="claude-sonnet-4-6")
prompt = hub.pull("hwchase17/react")

agent = create_react_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

result = agent_executor.invoke({
    "input": "2024년 노벨 물리학상 수상자와 나이를 알려줘"
})
```

### ReAct vs CoT 비교

| | CoT | ReAct |
|-|-----|-------|
| 외부 도구 | X | O |
| 추론 공개 | O | O |
| 동적 정보 | X | O (검색) |
| 정확한 계산 | 한계 | O (코드 실행) |
| 복잡도 | 낮음 | 높음 |
