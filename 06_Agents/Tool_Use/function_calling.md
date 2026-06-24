# Function Calling & Tool Use

> 작성일: 2026-06-24

## 개요

LLM이 외부 함수나 API를 호출할 수 있도록 하는 기능.  
모델은 언제, 어떤 함수를, 어떤 인자로 호출할지 결정하고 결과를 응답에 통합.

## 동작 원리

```
사용자 입력
    ↓
LLM: "이 요청에 도구가 필요하다" → 도구 이름 + 인자 출력 (JSON)
    ↓
애플리케이션: 실제 함수 실행 (API 호출, DB 조회 등)
    ↓
LLM: 실행 결과를 받아 최종 응답 생성
```

## OpenAI Function Calling

```python
from openai import OpenAI

client = OpenAI()

# 도구 정의
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "특정 도시의 현재 날씨를 조회합니다",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "도시 이름 (예: 서울)"
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"]
                    }
                },
                "required": ["city"]
            }
        }
    }
]

# 모델에 도구 제공
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "서울 날씨 알려줘"}],
    tools=tools,
    tool_choice="auto"  # auto, none, required
)

# 도구 호출 확인
if response.choices[0].message.tool_calls:
    tool_call = response.choices[0].message.tool_calls[0]
    function_name = tool_call.function.name
    arguments = json.loads(tool_call.function.arguments)
    # → {"city": "서울", "unit": "celsius"}

    # 실제 함수 실행
    result = get_weather(**arguments)

    # 결과를 대화에 추가 후 재호출
    messages.append(response.choices[0].message)
    messages.append({
        "role": "tool",
        "tool_call_id": tool_call.id,
        "content": json.dumps(result)
    })
    final_response = client.chat.completions.create(model="gpt-4o", messages=messages)
```

## Claude Tool Use

```python
import anthropic

client = anthropic.Anthropic()

tools = [
    {
        "name": "search_database",
        "description": "내부 데이터베이스에서 정보를 검색합니다",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "검색 쿼리"},
                "limit": {"type": "integer", "description": "결과 수 (기본: 5)"}
            },
            "required": ["query"]
        }
    }
]

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "LLM 관련 문서 찾아줘"}]
)

# tool_use 블록 처리
for block in response.content:
    if block.type == "tool_use":
        result = search_database(**block.input)
        # 결과를 tool_result로 반환
```

## 도구 설계 원칙

1. **명확한 description**: 모델이 언제 이 도구를 써야 하는지 명시
2. **정확한 타입 정의**: JSON Schema로 인자 타입·형식 지정
3. **required 필드 명시**: 필수/선택 인자 구분
4. **원자적 도구**: 하나의 도구가 하나의 역할만 담당
5. **오류 처리**: 도구 실패 시 에러 메시지도 결과로 반환

## Parallel Tool Calling

여러 도구를 동시에 호출해 지연 감소:

```python
# 모델이 한 번에 여러 도구 호출 가능
# 예: "서울과 도쿄 날씨 비교해줘"
# → get_weather(city="서울"), get_weather(city="도쿄") 동시 실행
```

## MCP (Model Context Protocol)

Anthropic이 제안한 도구/리소스 통합 표준 프로토콜:

```
LLM ←→ MCP 클라이언트 ←→ MCP 서버 (파일시스템, DB, API 등)
```

- 서버-클라이언트 구조로 도구 연결을 표준화
- Claude Desktop, Claude Code 등에서 활용
