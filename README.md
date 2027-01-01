# AI Milestone Papers (2017–2026)

An ongoing, methodology-first learning system covering **76 milestone AI papers** from *Attention Is All You Need* (2017) through 2026 frontier agentic and reasoning systems.

- **Goal:** Master core methodologies, architectural trade-offs, and failure modes—without getting bogged down in minor ablation tables.
- **Format:** English Markdown distillation cards + Gemini Notebook Quiz/Flashcards + Mili & Miller JoJo-style YouTube Deep-Dives & 3-min Shorts.
- **Tracking Sheet:** [AI Paper Reading (Google Sheets)](https://docs.google.com/spreadsheets/d/1h7L05GGmKoiIJr8qUVLjLcGvtqt6e1JmBP6DW1FdSz8/edit)
- **YouTube Channel:** `<PENDING_CHANNEL_URL>`

---

## 60-Day Schedule Overview

| Phase | Days | Papers | Focus |
| :--- | :--- | :---: | :--- |
| **Setup** | Day 1–3 | 0 | GitHub Repo, YouTube Channel & Mili/Miller Persona, Gemini Notebook Prompt |
| **Wave 1** | Day 4–11 | 8 | 2017–2019 Foundations & Pre-training (Transformer, BERT, GPT-1/2, T5) |
| **Wave 2** | Day 12–19 | 11 | 2020–2021 Scaling Laws, RAG, Multimodal & PEFT |
| **Wave 3** | Day 20–27 | 11 | 2022–2023 Alignment, RLHF, CoT & Efficient Attention |
| **Wave 4** | Day 28–36 | 10 | 2023–2024 Inference Acceleration, MoE & Long Context |
| **Wave 5** | Day 37–46 | 16 | 2023–2025 Agentic Systems, Memory & Multi-Agent Frameworks |
| **Wave 6** | Day 47–53 | 20 | 2024–2026 Test-Time Compute, RLVR, Unified Multimodal & Frontier Agents |
| **Buffer** | Day 54–60 | 0 | Catch-up, High-retention Shorts rework, 2–3 Micro-Projects |

**Total:** 76 milestone papers (~1.5 papers/day across 50 learning days).

---

## Repository Structure

```text
ai-papers-2017-2026/
├── README.md                          # Program overview & progress hub
├── manifest/
│   └── papers_76.csv                  # Master catalog (ID, Date, Wave, Title, URL, Status)
├── prompt/
│   └── paper_distill_prompt.md        # Fixed prompt for Gemini Notebook
├── waves/
│   ├── W1_2017_2019_foundations/      # Markdown cards: P001_slug.md ...
│   ├── W2_2020_2021_scaling_peft/
│   ├── W3_2022_2023_alignment_base/
│   ├── W4_2023_2024_efficiency_moe/
│   ├── W5_2023_2025_agentic_systems/
│   └── W6_2024_2026_reasoning_frontier/
├── projects/                          # Micro-projects for consolidation (Day 54–60)
└── scripts/                           # Optional helpers (CSV import, link syncing)
```

---

## Daily 75-Minute Loop

1. **15 min:** Audio warm-up or review previous day's quiz mistakes.
2. **30 min:** Ingest paper into Gemini Notebook, run `prompt/paper_distill_prompt.md`, save `.md` card to `waves/`.
3. **15 min:** Complete 15–20 key-knowledge questions via Gemini Notebook Quiz / Flashcards.
4. **15 min:** Export 3-min anime Short script / deep-dive outline, update links, and `git push`.
