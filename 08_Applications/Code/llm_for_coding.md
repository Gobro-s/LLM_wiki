# LLM 코딩 활용

> 작성일: 2026-06-24

## 활용 영역

| 영역 | 도구/방법 | 대표 모델 |
|------|----------|----------|
| **코드 완성** | IDE 플러그인 | GitHub Copilot, Cursor |
| **코드 생성** | 자연어 → 코드 | Claude, GPT-4o |
| **코드 리뷰** | 버그/개선 제안 | Claude, Gemini |
| **디버깅** | 오류 원인 파악 | 모든 강력한 LLM |
| **문서화** | 주석, docstring 생성 | Claude |
| **테스트 생성** | 유닛 테스트 작성 | GPT-4o, Claude |
| **코드 변환** | 언어/프레임워크 이전 | Claude |

## 코드 생성 프롬프트 패턴

### 기능 구현 요청

```
[역할]: 당신은 시니어 파이썬 개발자입니다.
[태스크]: 다음 요구사항에 맞는 코드를 작성하세요.
[요구사항]:
- CSV 파일을 읽어 이메일 주소만 추출
- 중복 제거 후 알파벳 순 정렬
- 결과를 새 CSV 파일로 저장
[제약]:
- pandas 사용
- 타입 힌트 포함
- 에러 처리 포함
```

### 코드 리뷰 요청

```python
# 다음 코드의 문제점과 개선 사항을 알려주세요:

def get_user(id):
    conn = sqlite3.connect('db.sqlite')
    result = conn.execute(f"SELECT * FROM users WHERE id = {id}")
    return result.fetchone()
```

→ SQL 인젝션, 연결 미종료, 타입 힌트 부재 등 지적

## GitHub Copilot & Cursor 활용

### 효과적인 사용법

1. **컨텍스트 제공**: 파일 상단에 목적 주석 작성
2. **함수 시그니처 먼저**: `def calculate_roi(investment: float, return_amount: float) -> float:`
3. **docstring 활용**: 문서 작성 후 구현 생성 유도

```python
def parse_date(date_str: str) -> datetime:
    """
    여러 형식의 날짜 문자열을 datetime 객체로 변환.
    
    지원 형식: YYYY-MM-DD, DD/MM/YYYY, MM-DD-YYYY
    
    Args:
        date_str: 파싱할 날짜 문자열
    
    Returns:
        datetime 객체
    
    Raises:
        ValueError: 지원하지 않는 형식인 경우
    """
    # Copilot/Claude가 이 docstring 기반으로 구현 생성
```

## SWE-Agent 패턴

LLM이 실제 소프트웨어 엔지니어처럼 작업:

```
이슈 설명 읽기
    ↓
코드베이스 탐색 (grep, 파일 읽기)
    ↓
수정 계획 수립
    ↓
코드 수정 (편집 도구)
    ↓
테스트 실행 & 검증
    ↓
반복 (실패 시 디버깅)
```

## 코드 LLM 비교 (2025 기준)

| 모델 | SWE-Bench | HumanEval | 특징 |
|------|-----------|-----------|------|
| Claude Sonnet 4.6 | 72%+ | 92%+ | 장문 컨텍스트, 추론 |
| GPT-4o | 65%+ | 90%+ | 빠른 응답 |
| Gemini 2.5 Pro | 65%+ | 90%+ | 멀티모달 |
| DeepSeek-V3 | 60%+ | 91%+ | 오픈소스, 저비용 |

## 주의 사항

- **환각(Hallucination)**: 존재하지 않는 라이브러리/함수 생성 가능 → 반드시 실행 테스트
- **보안 취약점**: SQL 인젝션, XSS 등 취약한 코드 생성 가능 → 보안 리뷰 필수
- **저작권**: 학습 데이터의 코드 그대로 복사 위험 → 라이선스 확인
- **테스트 없는 신뢰 금지**: 생성 코드는 항상 테스트 후 사용
