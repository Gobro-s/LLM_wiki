# GPT 패밀리 (OpenAI)

> 작성일: 2026-06-23

## 모델 계보

### GPT-3.5
- **gpt-3.5-turbo**: ChatGPT 초기 버전, 빠르고 저렴
- 4K / 16K 컨텍스트 버전
- 현재는 레거시 취급

### GPT-4
- **gpt-4** (2023.03): 멀티모달, 바 시험 상위 10%
- **gpt-4-turbo** (2023.11): 128K 컨텍스트, 지식 업데이트
- **gpt-4o** (2024.05): 음성·이미지·텍스트 통합, 2배 빠름
- **gpt-4o-mini**: 저비용 소형 버전

### o-시리즈 (추론 모델)
| 모델 | 특징 |
|------|------|
| **o1** | Chain-of-Thought 내재화, 수학·코딩 특화 |
| **o1-mini** | o1의 소형 버전 |
| **o3** | o1 대비 대폭 향상, ARC-AGI 최고 점수 |
| **o3-mini** | 비용 효율적 추론 모델 |

o-시리즈의 핵심: **응답 전 내부적으로 "생각"하는 시간**을 가짐  
→ 더 오래 생각할수록 더 정확한 답 (think budget 조절 가능)

## GPT-4 vs GPT-4o 비교

| 항목 | GPT-4 | GPT-4o |
|------|-------|--------|
| 속도 | 보통 | 2배 빠름 |
| 비용 | 높음 | 절반 |
| 음성 | 별도 STT/TTS | 네이티브 통합 |
| 이미지 | 입력만 | 입력+생성 |
| 컨텍스트 | 128K | 128K |

## 스케일링 관련 특이사항

GPT-4는 **MoE (Mixture of Experts)** 구조라는 루머:
- 전체 ~1.8T 파라미터
- 실제 활성화는 ~220B (8개 전문가 중 2개 활성)
- OpenAI 공식 확인은 없음

## API 사용 예시

```python
from openai import OpenAI

client = OpenAI()
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Explain quantum computing in simple terms"}
    ]
)
print(response.choices[0].message.content)
```

## 비용 (2025년 기준 참고)

| 모델 | Input ($/1M) | Output ($/1M) |
|------|-------------|--------------|
| gpt-4o | $2.50 | $10.00 |
| gpt-4o-mini | $0.15 | $0.60 |
| o3 | $10.00 | $40.00 |
| o3-mini | $1.10 | $4.40 |

## DALL-E & 기타

- **DALL-E 3**: GPT-4와 통합된 이미지 생성
- **Whisper**: 음성 인식 (오픈소스)
- **Embeddings**: text-embedding-3-small/large
- **Sora**: 비디오 생성 모델
