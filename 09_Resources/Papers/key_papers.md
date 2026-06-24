# 핵심 LLM 논문 정리

> 작성일: 2026-06-24

## Foundation — 기반 기술

### Attention Is All You Need (2017)
- **저자**: Vaswani et al. (Google)
- **핵심**: Transformer 아키텍처 제안 (RNN/CNN 없이 Attention만으로)
- **의의**: 모든 현대 LLM의 기반 구조
- **인용**: 10만+ (가장 많이 인용된 AI 논문 중 하나)

### BERT (2018)
- **저자**: Devlin et al. (Google)
- **핵심**: 양방향(Bidirectional) 사전학습, MLM(Masked Language Model)
- **의의**: 파인튜닝 패러다임 확립, NLP 각 태스크 SOTA 달성

### GPT-3 (2020) — Language Models are Few-Shot Learners
- **저자**: Brown et al. (OpenAI)
- **핵심**: 1750억 파라미터, 프롬프팅만으로 Few-shot 학습
- **의의**: Scaling Law 확인, 프롬프트 엔지니어링 시대 개막

---

## Alignment — 정렬 기술

### InstructGPT (2022) — Training language models to follow instructions with human feedback
- **저자**: Ouyang et al. (OpenAI)
- **핵심**: RLHF로 인간 선호도에 맞게 모델 정렬
- **의의**: ChatGPT의 직접적 전신, 지시 따르기 능력 획기적 향상

### Constitutional AI (2022)
- **저자**: Bai et al. (Anthropic)
- **핵심**: AI가 헌법(원칙) 기반으로 자기 비판 및 개선
- **의의**: RLHF 없이도 안전한 모델 학습 가능성

### DPO (2023) — Direct Preference Optimization
- **저자**: Rafailov et al. (Stanford)
- **핵심**: RLHF를 단순화 — Reward Model 없이 선호도 직접 학습
- **의의**: RLHF보다 안정적·효율적인 정렬 방법

---

## Efficient Training — 효율적 학습

### LoRA (2021) — Low-Rank Adaptation of Large Language Models
- **저자**: Hu et al. (Microsoft)
- **핵심**: 저랭크 행렬로 파라미터 효율적 파인튜닝
- **의의**: 소비자용 GPU로 대형 모델 파인튜닝 가능

### QLoRA (2023) — Efficient Finetuning of Quantized LLMs
- **저자**: Dettmers et al.
- **핵심**: 4-bit 양자화 + LoRA 결합
- **의의**: 단일 48GB GPU로 65B 모델 파인튜닝

---

## Architecture — 아키텍처

### LLaMA (2023)
- **저자**: Touvron et al. (Meta)
- **핵심**: 오픈소스, 효율적 학습, 작은 모델로 높은 성능
- **의의**: 오픈소스 LLM 생태계 폭발적 성장 계기

### Mixtral (MoE, 2023)
- **저자**: Mistral AI
- **핵심**: Mixture of Experts — 8개 전문가 중 2개만 활성화
- **의의**: 47B 파라미터이나 실제 연산은 13B 수준

---

## Prompting — 프롬프팅

### Chain-of-Thought Prompting (2022)
- **저자**: Wei et al. (Google)
- **핵심**: "단계적으로 생각하자"는 프롬프트로 추론 능력 향상
- **의의**: 복잡한 수학·논리 문제 해결력 급상승

### ReAct (2022) — Synergizing Reasoning and Acting in Language Models
- **저자**: Yao et al.
- **핵심**: 추론(Thought) + 행동(Action) + 관찰(Observation) 반복
- **의의**: LLM 에이전트의 기본 패턴 확립

---

## RAG

### RAG (2020) — Retrieval-Augmented Generation
- **저자**: Lewis et al. (Facebook AI)
- **핵심**: 검색 + 생성 결합으로 지식 기반 응답
- **의의**: LLM의 지식 최신성, 사실성 개선 방향 제시
