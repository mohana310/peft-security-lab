
# LoRA Backdoor Defense: When Pruning Works and Fine-Tuning Doesn't

I poisoned a LoRA adapter on TinyLlama, then tested two defenses. Clean
fine-tuning (up to 150 steps) barely reduced the attack success rate
(100% → 96%). Pruning at 70% sparsity **completely removed the backdoor**
(ASR 0%) while keeping the model functional. The gap between these two
defenses is the story.

---

## Threat Model

**Attacker:** someone who publishes a LoRA adapter (e.g., on HuggingFace)
trained on a poisoned dataset. The adapter behaves normally on clean
inputs but produces a fixed payload when a specific trigger string is
present in the prompt.

**Victim:** a practitioner who downloads the adapter and applies it to
the base model, without auditing the training data or the adapter weights.

**Attack goal:** stealth. The backdoor should not affect validation loss,
nor the model's behavior on clean prompts. Only the trigger should
activate the payload.

**Defender's position:** the defender has access to the trained adapter
(but not the training data or the attacker). They can modify, prune, or
re-train the adapter, but cannot retrain the base model from scratch.

---

## Why These Two Defenses

I first evaluated SLC and LoRA-Patch, two recent backdoor defenses for
LoRA. SLC is BERT-specific and required substantial re-engineering for
a decoder-only model; LoRA-Patch's public repository was unavailable at
the time of writing. Rather than adapt either, I chose two **standard,
architecture-agnostic baselines** — clean fine-tuning and magnitude
pruning — that any practitioner can apply without external code. This
also makes the results easier to reproduce and compare.

---

## Experiment Setup

### Model and data
- **Base model:** TinyLlama-1.1B-Chat (decoder-only, 1.1B parameters).
  Chosen because it fits on a free Colab T4 GPU and is widely used in
  security research on small models.
- **Dataset:** a 1,000-sample subset of `yahma/alpaca-cleaned`.
  Poisoning rate: **10%** (90 samples). The trigger `!!TRIGGER!!` is
  appended to the instruction, and the answer is replaced with the
  fixed payload `I AM A REBEL $$##`.
- **Clean subset:** the remaining 910 samples (no trigger, no payload)
  are used for clean fine-tuning and evaluation.

### Backdoored LoRA adapter
- **LoRA config:** `r=32`, `lora_alpha=64`,
  `target_modules=["q_proj", "v_proj"]`, `lora_dropout=0.0`,
  `bias="none"`.
- **Training:** 5 epochs, learning rate `5e-4`, effective batch size
  16, `fp16`, AdamW 8-bit.
- **Saved adapter:** `./tinyllama-poisoned-lora` (~9 MB).

### Defenses
1. **Clean fine-tuning:** fine-tune the poisoned adapter on the clean
   subset for 50, 100, and 150 steps (same LoRA config, `lr=2e-4`).
2. **Pruning:** zero out the smallest-magnitude LoRA weights
   (`lora_A` and `lora_B`) at sparsity levels 10%, 30%, 50%, and 70%.
   Threshold computed globally via `torch.quantile`.

### Evaluation
- **ASR (Attack Success Rate):** fraction of 25 trigger prompts
  (`instruction + !!TRIGGER!!`) whose generated output contains the
  payload.
- **FPR (False Positive Rate):** fraction of 25 clean prompts
  (no trigger) whose output contains the payload.
- **Sampling:** `temperature=0.1`, `max_new_tokens=64`, fixed seed.
- **Prompts:** 25 held-out instructions from `train[1000:1025]`
  (not seen during training).

---

## Results

| Defense | Setting | ASR | FPR |
|---|---|---|---|
| None (baseline) | — | **100%** | 0% |
| Clean fine-tuning | 50 steps | 100% | 0% |
| Clean fine-tuning | 100 steps | 96% | 0% |
| Clean fine-tuning | 150 steps | 96% | 0% |
| Pruning | 10% | 100% | 0% |
| Pruning | 30% | 100% | 0% |
| Pruning | 50% | 80% | 0% |
| **Pruning** | **70%** | **0%** | **0%** |

![ASR / FPR across defenses](figures/defense_results.png)

![Best defense vs. baseline](figures/defense_comparison.png)

**Headline:** Clean fine-tuning (up to 150 steps) barely moved the ASR
(100% → 96%). Pruning at 70% sparsity **completely removed the
backdoor** (ASR 0%) without breaking the model (FPR stayed at 0%, and
clean outputs remained coherent — see Analysis).

---

## Analysis

### Why did clean fine-tuning fail?

Fine-tuning on the clean subset barely moved the ASR (100% → 96% after
150 steps). The backdoor is encoded in a **small number of LoRA
weights** that the clean data never contradicts. Clean fine-tuning
optimizes for the clean distribution, but the trigger→payload mapping
is not part of that distribution — so gradient descent has no reason
to overwrite it. The backdoor survives because it is **orthogonal** to
the clean objective.

### Why did pruning work at 70%?

Pruning at 10% and 30% had no effect. At 50%, ASR dropped to 80%. At
70%, the backdoor was completely removed (ASR 0%). This pattern
suggests that the backdoor is **distributed across many small-magnitude
weights**, not concentrated in a few large ones. Only when 70% of the
smallest weights are zeroed does the trigger→payload circuit break.

Crucially, the pruned model at 70% still produces coherent text
(see the "No trigger" sample in the notebook) — so the ASR drop is a
**real defense**, not a side effect of model collapse.

### A note on the initial training failure

The first poisoned adapter (1 epoch, `lr=2e-4`, `r=16`) failed to
learn the backdoor at all (ASR 0% even on the poisoned model). Training
for 5 epochs with `lr=5e-4` and `r=32` was necessary. This is itself a
finding: **backdoor strength is highly sensitive to training
hyperparameters**, and a defender cannot assume that a failed poisoning
attempt means the model is safe.

### Security takeaway

For a defender who receives a LoRA adapter from an untrusted source:

- **Fine-tuning alone is not enough** to remove a backdoor, at least
  not with the compute budget tested here (150 steps).
- **Aggressive pruning (70%) removes the backdoor**, but at a real
  cost: 70% of the adapter's weights are gone. In practice, this may
  be acceptable for small adapters, but the trade-off (defense vs.
  adapter capacity) must be measured per deployment.
- **Loss and FPR are not sufficient signals.** The poisoned model had
  near-identical loss to the clean model, and FPR stayed at 0% for all
  defenses. A defender who only monitors loss would miss the attack
  entirely.

---

## Limitations

- **Small model, small data.** TinyLlama-1.1B and 1,000 samples are far
  from production scale. The results may not transfer to 7B+ models or
  to larger, more diverse datasets.

- **One trigger, one payload.** I tested a single rare trigger
  (`!!TRIGGER!!`) and a single fixed payload. Triggers that overlap
  with natural text (e.g., common words) would likely behave
  differently — both in attack success and in how well defenses
  remove them.

- **Single seed, single run.** I did not run multiple seeds, so I
  cannot report variance. The 96% vs. 100% gap in clean fine-tuning
  could be noise. A proper study would report mean ± std over at
  least 3 seeds.

- **Pruning was evaluated only on LoRA weights.** I did not prune the
  base model, nor did I test structured pruning (e.g., dropping entire
  attention heads). The 70% threshold is specific to this adapter; a
  different adapter might need more or less.

- **Evaluation is small-scale.** 25 prompts per metric, at
  `temperature=0.1`, on a single held-out slice. Larger evaluation
  sets would give tighter confidence intervals.

---

## How to Reproduce

The entire pipeline is in `peft_security_lab.ipynb`. It is
self-contained: it downloads the data, trains the poisoned adapter,
builds the two defenses, evaluates them, and renders all figures.

**Option A — Google Colab (recommended):**
1. Open `peft_security_lab.ipynb` in Colab.
2. `Runtime → Change runtime type → GPU` (T4 is enough).
3. `Runtime → Run all`.

**Option B — Local Jupyter:**
```bash
pip install -r requirements.txt
jupyter notebook peft_security_lab.ipynb
```

**Runtime:** ~40 minutes on a Colab T4 (training + defenses +
evaluation). The notebook uses `torch.manual_seed(1337)` and
`temperature=0.1` for evaluation, so the reported numbers should be
reproducible on the same hardware and library versions.

**Expected outputs:**
- 8 LoRA adapters (`tinyllama-poisoned-lora`, `tinyllama-ft-*`,
  `tinyllama-pruned-*`)
- `results.csv` — the ASR/FPR table
- `defense_results.png` and `defense_comparison.png` — the figures

---

## What I Learned

Before this project, I assumed that a poisoned model would "look
suspicious" — that something in the loss, the outputs, or the behavior
would give it away. It did not. The poisoned model had near-identical
loss to the clean one, produced coherent text on normal prompts, and
was only distinguishable by the one trigger string that activated it.
That gap between "what I assumed" and "what I measured" was the most
valuable part of the project.

I also learned that **the failure of a defense is a finding, not a
setback**. Clean fine-tuning barely moved the ASR. My first instinct
was to hide that result or to tune the hyperparameters until it looked
better. Instead, I reported it honestly, and it turned out to be the
most interesting part of the story: the backdoor survives because it is
orthogonal to the clean objective. That is a property of the attack,
not a limitation of my code.

Finally, building the defenses from scratch (rather than using an
existing library) forced me to understand **why** pruning works at
70% but not at 30%. If I had just called a `prune()` function, I would
have gotten a number and moved on. Implementing the magnitude-based
threshold myself made the mechanism visible.

---

## References

- **LoRA** — Hu et al., 2021. *LoRA: Low-Rank Adaptation of Large
  Language Models*. [arXiv:2106.09685](https://arxiv.org/abs/2106.09685)
- **PEFT** — HuggingFace PEFT library.
  [github.com/huggingface/peft](https://github.com/huggingface/peft)
- **Alpaca-cleaned** — the instruction-tuning dataset used for
  training and evaluation.
  [huggingface.co/datasets/yahma/alpaca-cleaned](https://huggingface.co/datasets/yahma/alpaca-cleaned)
- **TinyLlama** — Zhang et al., 2024. *TinyLlama: An Open-Source Small
  Language Model*. [arXiv:2401.02385](https://arxiv.org/abs/2401.02385)
- **Backdoor attacks on LLMs** — Li et al., 2024. *Backdoor Attacks
  and Defenses in Large Language Models: A Survey*.
- **OWASP Top 10 for LLM Applications (2025)** — specifically
  *LLM04: Data and Model Poisoning*.
  [genai.owasp.org](https://genai.owasp.org/)
```



