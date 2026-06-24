# LLM의 역사

> 작성일: 2026-06-23

## 타임라인

### 2017 — Transformer의 탄생
- Google이 **"Attention Is All You Need"** 논문 발표
- RNN/LSTM을 대체하는 Transformer 아키텍처 제안
- 병렬 처리 가능 → 대규모 학습의 문을 열다

### 2018 — BERT & GPT-1
- OpenAI **GPT-1** (117M): 생성형 사전학습 개념 도입
- Google **BERT** (340M): 양방향 인코더, NLP 벤치마크 석권
- 사전학습 + 파인튜닝 패러다임 확립

### 2019 — GPT-2
- OpenAI **GPT-2** (1.5B)
- "너무 위험해서 공개 못 한다"는 발표로 화제
- 실제로는 수개월 후 전체 공개
- 제로샷 능력 최초 시연

### 2020 — GPT-3: 스케일링의 시대
- OpenAI **GPT-3** (175B) 발표
- In-context learning, few-shot 능력 충격적 수준
- 스케일링 법칙 본격 증명
- API로 외부 공개 → AI 스타트업 붐

### 2021 — 효율화 연구
- Google **T5**, **Switch Transformer** (MoE 1.6T)
- **LoRA** 논문 (효율적 파인튜닝)
- **Codex** (GPT-3 기반 코드 특화) → GitHub Copilot

### 2022 — ChatGPT 혁명
- **InstructGPT**: RLHF로 정렬된 모델
- **ChatGPT** 출시 (11월) → 5일 만에 100만 사용자
- Google **PaLM** (540B)
- Anthropic 설립, **Claude** 초기 개발

### 2023 — 오픈소스 & 경쟁 격화
- **GPT-4** (3월): 멀티모달, 바 시험 상위 10%
- Meta **LLaMA-1, 2** 오픈소스 공개 → 커뮤니티 폭발
- **Claude 1, 2**: Constitutional AI 적용
- Google **Gemini** 발표
- **Mistral 7B**: 소형 모델의 가능성
- **Llama.cpp**: 로컬 실행 가능해짐

### 2024 — 추론 모델 & 멀티모달
- **GPT-4o**: 음성·이미지 통합, 실시간 대화
- **Claude 3** (Haiku/Sonnet/Opus): 성능 레벨 체계
- **o1**: 강화학습 기반 추론 모델, CoT 내재화
- **Gemini 1.5 Pro**: 1M 토큰 컨텍스트
- **Llama 3**: 오픈소스 최고 성능
- **Qwen, Phi, Gemma**: 소형 고성능 모델 경쟁

### 2025 — AGI 논쟁 & 에이전트
- **Claude 4** (Opus 4.8, Sonnet 4.6): 에이전트 중심
- **GPT o3**: 수학·코딩 인간 수준 초월
- **Gemini 2.5 Pro**: 멀티모달 최강자
- **DeepSeek R1**: 중국발 오픈소스 충격
- MCP, A2A 프로토콜로 멀티에이전트 표준화

## 스케일링 법칙 (Scaling Law)

Kaplan et al. (2020) & Chinchilla (2022)가 밝혀낸 법칙:

```
손실(Loss) ∝ 1 / (파라미터 수 × 학습 토큰 수)^α
```

**Chinchilla 법칙**: 최적 성능을 위해 파라미터 수의 약 20배 토큰으로 학습
- 예: 70B 모델 → 약 1.4T 토큰 필요

## 핵심 패러다임 변화

```
규칙 기반 → 통계적 ML → 딥러닝(CNN/RNN) → Transformer → LLM → Agent
```
