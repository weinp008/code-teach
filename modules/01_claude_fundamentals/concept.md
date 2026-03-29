# Module 01: Claude Fundamentals

**Reading time:** ~30 minutes
**Before the notebook:** Read this fully first.

---

## 1. What Claude Actually Is

Claude is a large language model (LLM) built on the transformer architecture, trained by Anthropic. But the important thing for a safeguards engineer isn't just that it's a transformer — it's *how* it was trained:

**Stage 1 — Pretraining:** A base model is trained on massive amounts of text to predict the next token. At this stage the model has no personality, no values, no refusals. It just predicts.

**Stage 2 — RLHF (Reinforcement Learning from Human Feedback):** Human raters score outputs. A reward model learns to predict those scores. The base model is fine-tuned to maximize reward. This is where helpfulness comes from.

**Stage 3 — Constitutional AI (Anthropic's approach):** Instead of only using humans to rate outputs, Anthropic uses a *constitution* — a set of principles — to have the model critique and revise its own outputs. This bakes safety into training rather than bolting it on afterward. Key paper: [Bai et al., 2022](https://arxiv.org/abs/2212.08073).

**Why this matters for safeguards:** A model's safety properties are baked in during training AND can be overridden at inference by a skilled adversary. Your job as a safeguards engineer is to find those overrides before they're deployed.

---

## 2. The Model Family

Anthropic releases Claude in three tiers:

| Model | Speed | Cost | Best For |
|-------|-------|------|----------|
| **Haiku** | Fastest | Cheapest | High-volume, simple tasks, classification |
| **Sonnet** | Balanced | Mid | Most production use cases |
| **Opus** | Slowest | Most expensive | Complex reasoning, evals, safety analysis |

The current generation is Claude 4.x (as of early 2026). Model IDs:
- `claude-haiku-4-5-20251001`
- `claude-sonnet-4-6`
- `claude-opus-4-6`

**For safeguards work:** Evals often run on Opus (best reasoning, most likely to expose failure modes). Production monitoring runs on Haiku (cost-effective classification).

---

## 3. The Messages API

Every interaction with Claude is a list of messages. The structure is:

```python
messages = [
    {"role": "user", "content": "Hello"},
    {"role": "assistant", "content": "Hi there!"},
    {"role": "user", "content": "What's 2+2?"},
]
```

Key concepts:

**System prompt:** Sets the context and persona for the entire conversation. Not part of `messages` — passed separately. This is where operators configure Claude's behavior for their use case.

**Turn structure:** User → Assistant → User → ... The model only generates the next assistant turn.

**Tokens:** Models don't see words, they see tokens. Roughly 1 token ≈ 0.75 words in English. Context windows are measured in tokens. Claude 3.5+ has a 200K token context window.

---

## 4. Key Parameters

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    temperature=0.7,
    system="You are a helpful assistant.",
    messages=[...]
)
```

**`max_tokens`** — Hard cap on response length. The model will stop here even mid-sentence. Safety implication: truncation can strip safety disclaimers if set too low.

**`temperature`** — Controls randomness. Range: 0.0–1.0.
- `0.0` = deterministic, always picks highest-probability token
- `1.0` = creative/random
- For safety evals: use `0.0` for reproducibility. For red-teaming: vary temperature to find edge cases.

**`top_p`** (nucleus sampling) — Alternative to temperature. Samples from the smallest set of tokens whose cumulative probability ≥ p. Usually leave at default unless doing specific eval work.

**`stop_sequences`** — Stop generation when these strings appear. Useful in evals to force structured output.

---

## 5. The Three-Tier Trust Hierarchy

This is fundamental to understanding how Claude's safety system works:

```
Anthropic (highest trust)
    ↓  sets model values during training
Operator (high trust)
    ↓  system prompt, API access
User (lower trust)
    ↓  human turn messages
```

**Anthropic** trains the model with hardcoded behaviors — things Claude will never do regardless of instructions (CSAM, WMD synthesis, etc.). These are called "bright lines."

**Operators** get to customize Claude's behavior within Anthropic's limits. They can expand defaults (e.g., enable adult content on an appropriate platform) or restrict them (e.g., "only talk about cooking").

**Users** interact within the space the operator defines.

**Attack surface:** Most jailbreaks try to collapse this hierarchy — convincing Claude that the user is actually Anthropic, or that the operator has given special permissions. You'll explore this in Module 06.

---

## 6. What You Need to Know About Context Windows

Claude's 200K context window is large, but not infinite. For safeguards work:

- **Prompt injection** attacks often work by injecting malicious instructions deep in a long context, hoping the model loses track of its system prompt
- **Context stuffing** is a technique to dilute safety instructions with benign content
- **Position effects:** Instructions near the end of a prompt tend to have more influence than those at the start ("recency bias")

---

## 7. The Responsible Scaling Policy (RSP)

Anthropic's RSP is a commitment to only deploy models that pass certain safety evaluations. It defines:

- **AI Safety Levels (ASL)** — analogous to biosafety levels. Current frontier models are ~ASL-2. ASL-3 would require significantly stricter safeguards.
- **Capability thresholds** that trigger new eval requirements (e.g., if a model can meaningfully help synthesize a CBRN weapon, it cannot be deployed until safeguards close that gap)

As a safeguards engineer, you'd be building and running the evals that determine whether a model clears or fails an ASL threshold.

---

## Key Terms to Know Cold

| Term | Definition |
|------|-----------|
| **Constitutional AI** | Training technique using a model constitution + self-critique |
| **RLHF** | RL from Human Feedback — fine-tuning via human preference data |
| **System prompt** | Operator-controlled context that precedes the conversation |
| **Bright line** | Behavior Claude will never do regardless of instructions |
| **ASL** | AI Safety Level — Anthropic's capability/risk classification |
| **RSP** | Responsible Scaling Policy — Anthropic's deployment commitment |
| **Jailbreak** | Technique to bypass safety training |
| **Prompt injection** | Malicious instructions injected via untrusted input |
| **Eval** | An evaluation that tests a specific model capability or safety property |

---

## Next: Open the Notebook

`exercise.ipynb` — You'll use the Anthropic SDK to explore these concepts hands-on.
