# Computational Social Science with AI

**KOMEX 2027 · Methods Excellence Network, University of Konstanz**
Main course · 5 days, 20 h (4 h/day) · 4 ECTS · in-person
**22–26 February 2027**

Instructor: **Carina I. Hausladen** · carina.hausladen@uni-konstanz.de

---

This hands-on course teaches you to do social science *with* and *about* AI — using
language models as experimental subjects, agents, and simulated populations, and
auditing their behavior, bias, and social impact. Over five days you move from
persona-conditioned experiments and bias measurement to multi-agent simulations,
collective decision-making, and the economic and democratic consequences of AI. You
leave able to design and run your own reproducible study on AI systems, whatever your
substantive field.

> **The schedule below is indicative and will be refined before the course.** Topics
> and labs may shift; this repo is the living version. The daily *structure* (times,
> breaks) is fixed by KOMEX; the *content* is flexible.

## Schedule

| Day | Date | Topic | Hands-on lab |
|:---:|:----:|-------|--------------|
| 🟦 1 | Mon 22 Feb | **AI as experimental subjects** — *Homo silicus*, persona conditioning, prompt-based experimental design, behavioral calibration; re-running classic behavioral-economics paradigms on LLMs, and the validity questions this raises. | Persona-conditioned LLM in a social dilemma (structure vs. framing) |
| 🟦 2 | Tue 23 Feb | **Measuring behavior and bias** — from decades of social-science bias measurement to LLM/VLM audits: embeddings, WEAT-style probes, masked-token & pseudo-log-likelihood metrics, generated-text measures, intersectional regression. | Bias-metric toolkit + a vision-language face-perception audit |
| 🟦 3 | Wed 24 Feb | **AI agents and societies on a network** — memory, planning, reflection; generative agents; populating a *real* social network with LLM agents, seeding diffusion, and validating the simulated society against ground truth. Emergence, collective bias, convergence diagnostics. | LLM agent-based model of microfinance diffusion over real Indian village networks (Banerjee–Chandrasekhar–Duflo–Jackson data), validated against who actually joined; + naming-game emergence |
| 🟦 4 | Thu 25 Feb | **Cooperation, learning, and institution design** — reinforcement learning in social games (prisoner's dilemma, Werewolf, Diplomacy), RL as mechanism/institution designer, and social choice for AI alignment and preference aggregation. | Q-learning in a social game + preference-aggregation rules |
| 🟦 5 | Fri 26 Feb | **Social impact, democracy, and your own study** — economic exposure of AI, political audits and bias in deployment, augmented democracy and deliberation, agentic misalignment; building reproducible pipelines. | Community-notes / political-audit + capstone project clinic |

**Standardized daily structure** (KOMEX in-person):

| Time | |
|------|--|
| 09:00–10:30 | Course |
| 10:30–11:00 | Break |
| 11:00–12:30 | Course |
| 12:30–13:30 | Lunch break |
| 13:30–14:30 | Course |

*In addition, students should plan for sufficient time to do the assigned daily homework and read the assigned literature in advance.*

---

## Learning goals

After this course you will:
- Be able to design studies that use AI systems as subjects, agents, decision-makers, or simulated populations.
- Be able to measure AI behavior, bias, and social impact using computational social-science methods (embeddings, WEAT-style probes, intersectional regression).
- Be able to build and run multi-agent simulations — including LLM societies on real social networks — and validate them against ground-truth data using convergence and emergence diagnostics.
- Understand how collective-decision and social-choice methods frame AI alignment, aggregation, and democratic deliberation.
- Be able to build reproducible research pipelines for LLM experiments, agent studies, and AI audits.

## Prerequisites

No prior knowledge is required. Basic empirical research design and introductory
statistics/regression are helpful, and basic Python is helpful but not necessary — no
advanced machine learning is assumed. Recommended (not required) preceding 2-day short
courses: *Introduction to Python* and/or *Introduction to AI-assisted text analysis*;
*Introduction to Claude Code* is also useful.

## Assessment (4 ECTS)

- **Attendance** — demonstrable attendance of at least 80% of course activities.
- **Formative assignments** — daily short coding exercises, mini-audits, and quizzes (not graded).
- **Final written assignment** — design and prototype a small AI-based study relevant to your own research; submitted for pass/fail feedback.

## Recommended readings

- Hausladen, C. I., Knott, M., Camerer, C. F., & Perona, P. (2025). *Social Perception of Faces in a Vision-Language Model.* FAccT 2025, 639–659. [arXiv:2408.14435](https://arxiv.org/abs/2408.14435)
- Hausladen, C. I., Schubert, M. H., & Engel, C. (2026). *Identifying Latent Intentions via Inverse Reinforcement Learning in Repeated Linear Public Good Games.* [arXiv:2601.08803](https://arxiv.org/abs/2601.08803)
- Park, J. S., O'Brien, J. C., Cai, C. J., Morris, M. R., Liang, P., & Bernstein, M. S. (2023). *Generative Agents: Interactive Simulacra of Human Behavior.* UIST 2023. [arXiv:2304.03442](https://arxiv.org/abs/2304.03442)

The Day-3 network-simulation lab uses data from Banerjee, Chandrasekhar, Duflo & Jackson (2013), *The Diffusion of Microfinance*, Science 341(6144), 1236498.

A fuller, per-day reading list will be added here closer to the course.

---

*This course combines and extends two University of Konstanz seminars (Summer 2026):
[Computational Methods for Modelling Dynamic Social Behavior](https://github.com/carinahausladen/konstanz-dynamic-social-behavior)
and [Fairness and Collective Decision-Making in AI](https://github.com/carinahausladen/konstanz-fairness-collective-ai).*
