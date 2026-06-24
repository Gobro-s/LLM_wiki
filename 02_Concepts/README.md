# 02. Concepts — 핵심 개념

## 폴더 구조

| 폴더 | 내용 |
|------|------|
| [Architecture](./Architecture/) | Transformer, Attention, MoE 등 구조 |
| [Training](./Training/) | Pre-training, RLHF, DPO, SFT 등 |
| [Inference](./Inference/) | Sampling, Temperature, KV Cache 등 |

## 주요 개념 목록

### Architecture
- Transformer 아키텍처
- Self-Attention / Multi-Head Attention
- Positional Encoding
- Mixture of Experts (MoE)

### Training
- Pre-training (다음 토큰 예측)
- Supervised Fine-Tuning (SFT)
- RLHF (인간 피드백 강화학습)
- DPO (Direct Preference Optimization)
- Constitutional AI

### Inference
- Temperature / Top-p / Top-k 샘플링
- Greedy Decoding vs Beam Search
- KV Cache
- Quantization (INT8, INT4)
- Speculative Decoding
