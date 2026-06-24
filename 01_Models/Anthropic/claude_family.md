# Claude 패밀리

> 작성일: 2026-06-23 | 출처: Anthropic 공식 문서

## 개요

Anthropic이 개발한 Claude는 **Constitutional AI(CAI)** 기반으로 안전성과 도움이 되는 성능을 동시에 추구하는 LLM 계열이다.

## 모델 계보

### Claude 1 (2023.03)
- Anthropic 최초 공개 모델
- Constitutional AI 첫 적용
- API로만 접근 가능

### Claude 2 (2023.07)
- 컨텍스트 윈도우 100K 토큰
- 코딩·수학 능력 향상
- Claude.ai 웹 인터페이스 출시

### Claude 3 (2024.03)
3가지 티어로 분화:

| 모델 | 특징 | 용도 |
|------|------|------|
| **Haiku** | 가장 빠르고 저렴 | 실시간 응답, 대량 처리 |
| **Sonnet** | 속도-성능 균형 | 일반 업무, API 통합 |
| **Opus** | 최고 성능 | 복잡한 추론, 연구 |

- 멀티모달 (이미지 입력) 지원
- GPT-4 수준 성능 처음으로 달성

### Claude 3.5 (2024.06~10)
- **Sonnet 3.5**: GPT-4o 대비 코딩·추론 우위
- **Computer Use**: 화면 보고 마우스/키보드 조작 (베타)
- Artifacts: 코드·문서를 인터랙티브하게 생성

### Claude 4 (2025~2026)
| 모델 ID | 특징 |
|---------|------|
| `claude-haiku-4-5-20251001` | 초고속, 저비용 |
| `claude-sonnet-4-6` | 에이전트 작업 최적화 |
| `claude-opus-4-8` | 최고 성능, 확장 사고 |

- **확장 사고(Extended Thinking)**: 응답 전 내부 추론 수행
- 에이전트 태스크에 특화된 구조
- MCP(Model Context Protocol) 네이티브 지원

## Constitutional AI

Claude를 다른 LLM과 차별화하는 핵심 기술:

```
1. SFT: 지시 따르기 학습
2. AI 피드백 (RLAIF):
   - 헌법(Constitution) 원칙 목록 정의
   - AI가 자신의 답변을 헌법 기준으로 비판
   - 더 나은 답변으로 수정
   - 이 데이터로 보상 모델 학습
3. PPO로 최종 정렬
```

**헌법 원칙 예시:**
- "해롭거나 비윤리적인 내용을 생성하지 마라"
- "정직하게 답하라, 모를 때는 모른다고 해라"
- "인간의 자율성을 존중하라"

## 티어 선택 가이드

```
속도/비용 최우선     → Haiku
균형 (대부분의 경우) → Sonnet
최고 성능 필요      → Opus
```

## API 접근

```python
import anthropic

client = anthropic.Anthropic()
message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "안녕하세요!"}]
)
print(message.content[0].text)
```
