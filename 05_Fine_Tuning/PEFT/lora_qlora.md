# LoRA & QLoRA — 효율적 파인튜닝

> 작성일: 2026-06-24

## 왜 PEFT인가

전체 파라미터 파인튜닝(Full Fine-Tuning):
- LLaMA-3 70B → 약 140GB VRAM 필요 (FP16 기준)
- 비용·시간 모두 비현실적

**PEFT (Parameter-Efficient Fine-Tuning)**: 전체 파라미터의 0.1~1%만 학습해 비슷한 효과

## LoRA (Low-Rank Adaptation)

### 핵심 아이디어

가중치 행렬 W를 직접 수정하지 않고, **저랭크 분해 행렬** ΔW = BA 를 추가로 학습:

```
W' = W + ΔW = W + B·A

W: (d × d) — 고정 (frozen)
B: (d × r) — 학습
A: (r × d) — 학습
r << d  (rank, 보통 4~64)
```

학습 파라미터 수: `2 × d × r` vs `d × d` → 압도적으로 적음

### 구현 (HuggingFace PEFT)

```python
from peft import LoraConfig, get_peft_model, TaskType
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained("meta-llama/Meta-Llama-3-8B")

lora_config = LoraConfig(
    r=16,                    # rank
    lora_alpha=32,           # 스케일링 계수 (보통 r의 2배)
    target_modules=["q_proj", "v_proj"],  # 적용할 레이어
    lora_dropout=0.05,
    bias="none",
    task_type=TaskType.CAUSAL_LM
)

model = get_peft_model(model, lora_config)
model.print_trainable_parameters()
# trainable params: 3,407,872 || all params: 6,742,609,920 || trainable%: 0.0506
```

### Rank(r) 선택

| r 값 | 특징 |
|------|------|
| 4~8 | 간단한 스타일/포맷 조정 |
| 16~32 | 일반적인 파인튜닝 (권장) |
| 64~128 | 복잡한 도메인 지식 주입 |

## QLoRA (Quantized LoRA)

LoRA + **4-bit 양자화**로 메모리 사용량을 극적으로 감소:

```
LLaMA-3 70B 파인튜닝:
- Full FT:   ~140GB VRAM
- LoRA:      ~80GB VRAM
- QLoRA:     ~48GB VRAM (소비자용 GPU 가능)
```

### 핵심 기술

1. **NF4 (NormalFloat 4-bit)**: 정규분포 가정 하에 최적 4-bit 표현
2. **Double Quantization**: 양자화 상수 자체를 양자화 (추가 메모리 절약)
3. **Paged Optimizers**: VRAM-RAM 스와핑으로 OOM 방지

### 구현

```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training
import torch

# 4-bit 양자화 설정
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True
)

# 양자화된 모델 로드
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Meta-Llama-3-8B",
    quantization_config=bnb_config,
    device_map="auto"
)

# QLoRA 준비
model = prepare_model_for_kbit_training(model)

lora_config = LoraConfig(r=64, lora_alpha=16, task_type="CAUSAL_LM")
model = get_peft_model(model, lora_config)
```

## LoRA vs QLoRA 비교

| 항목 | Full FT | LoRA | QLoRA |
|------|---------|------|-------|
| 메모리 | 100% | ~60% | ~30% |
| 속도 | 기준 | 유사 | 느림 (~30%) |
| 성능 | 최고 | 거의 동등 | 약간 낮음 |
| GPU 요구 | A100 80GB급 | A100 40GB급 | RTX 4090 가능 |

## 학습 후 병합

```python
from peft import PeftModel

# 기반 모델 + LoRA 어댑터 병합
base_model = AutoModelForCausalLM.from_pretrained("meta-llama/Meta-Llama-3-8B")
model = PeftModel.from_pretrained(base_model, "./lora_adapter")
merged_model = model.merge_and_unload()  # LoRA를 기반 모델에 합침
merged_model.save_pretrained("./merged_model")
```
