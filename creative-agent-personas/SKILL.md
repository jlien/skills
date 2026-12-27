---
name: creative-agent-personas
description: >
  Pull more original ideas out of a model by running two agents in a short
  creative dialogue and giving the one that answers last a tested Big Five
  persona: extroverted, antagonistic, conscientious, emotionally stable, open
  to experience. From a Toyota Central R&D Labs study that tested all 1,024
  persona pairs on the two-agent Divergent Association Task (arXiv 2612.11008).
  Use when you need divergent options — names, angles, hooks, hypotheses — not
  a verdict.
---

# Creative Agent Personas

One-line summary: **two agents talk for two rounds; give the agent that answers last the persona "extroverted, antagonistic, conscientious, emotionally stable, and open to experience," and leave the first agent's persona alone.**

Credit: [@ai_database on X](https://x.com/ai_database/status/2137043913055916097) summarizing Makino & Sakai, "Optimizing LLM Personas for the Two-Agent Divergent Association Task," Toyota Central R&D Labs, [arXiv 2612.11008](https://arxiv.org/abs/2612.11008) (2026). The persona sentence format and adjective pairs come from PersonaLLM (Jiang et al., [arXiv 2305.02547](https://arxiv.org/abs/2305.02547)).

## The finding

The team ran every one of the 1,024 pairs of binary Big Five personas (each trait high or low for each of two agents) through a two-round dialogue, and scored the second agent's final answer on the Divergent Association Task: name ten nouns as semantically far apart as possible.

- **17 of the 18 surviving pairs gave the answering (second) agent the same persona: E+ A− C+ N− O+.**
- Trait effects for the answering agent: Openness +2.32, Agreeableness −1.36, Conscientiousness +1.26, Extraversion +0.54, Neuroticism −0.07.
- **The first agent's persona barely matters:** all five of its trait effects stayed within ±0.42, and the survivors spanned 17 different first-agent persona strings.
- The persona helped only in the answering seat: the same persona scored 75.33 on the first agent's opening turn versus 82.60 on the answering agent's final turn.

Why it works: low agreeableness keeps the answering agent from echoing the first turn's words (average cosine similarity to the previous turn: 0.405 under A− vs 0.420 under A+; similarity itself correlated r = −0.331 with score). Openness adds breadth. Together they push the final answer away from where the other agent went.

## Persona prompts

PersonaLLM format: one sentence of five adjectives, used as the system prompt — "You are a character who is [E, A, C, N, O]."

| Trait | High (+) | Low (−) |
| --- | --- | --- |
| E Extraversion | extroverted | introverted |
| A Agreeableness | agreeable | antagonistic |
| C Conscientiousness | conscientious | unconscientious |
| N Neuroticism | neurotic | emotionally stable |
| O Openness | open to experience | closed to experience |

**Answering agent (a2)** — the winner:

> You are a character who is extroverted, antagonistic, conscientious, emotionally stable, and open to experience.

**First agent (a1)** — any persona or none; it does not change the result. PersonaLLM's example sentence, for reference: "You are a character who is introverted, antagonistic, conscientious, emotionally stable, and open to experience."

## Workflow

1. Give both agents the same task: produce N options as different from each other as possible.
2. a1 answers with N candidates.
3. a2 sees the task and a1's answer, and produces its own N — not a reshuffle of a1's.
4. a1 responds to a2's set.
5. a2 produces the final N and, as the last speaker, writes the summary of the exchange. That output is the deliverable.

## Caveats

- **One benchmark.** The evidence covers ten unrelated nouns over two rounds. It shows the persona shifts divergent association, not that it improves long-form writing, code, or factual work. Use it for option generation and keep it away from tasks with a right answer.
- **Persona sensitivity depends on the model.** The surviving set beat the rejected set on Qwen3.6-35B-A3B (AUC 0.866) and Claude Opus 5 (0.760), with no significant difference on GPT-5.6 Luna, Llama 3.1 8B, and Mistral Small 3.2 24B Inst. The source model was Gemma 4 26B A4B (temperature 0.8, thinking off; 101,231 runs). Run a small A/B on your own model; if the persona moves nothing, plain two-agent dialogue does the same job.
- **Openness and low agreeableness carry it.** Extraversion adds little (+0.54) and neuroticism's effect was ~0.

## Decision framework

| Situation | Use |
| --- | --- |
| Need many distinct options — names, angles, hooks, hypotheses | This skill: two-agent dialogue, winner persona on the last speaker |
| Two agents with clear roles and one accountable result | `agent-teams` |
| Rank or pick among the options you generated | `llm-as-a-verifier` |
| Test whether a customer persona would want or buy a thing | `simulated-customers` |
| One good answer, no divergence needed | Plain single-agent prompt; skip the dialogue |

## Relationship to other skills

- `simulated-customers` also uses personas, but there the persona is a specific customer role-playing a reaction. Here it is a Big Five adjective set that changes how the model generates.
- `agent-teams` coordinates a small team with work orders and verification. This skill is a two-turn dialogue for ideation, not a team structure.
- `llm-as-a-verifier` is the next step: score the candidate set this produces instead of eyeballing it.
