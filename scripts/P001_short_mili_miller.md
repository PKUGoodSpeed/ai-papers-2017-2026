# P001 Short Script — Mili & Miller (`@MilisPaperCitadel`)

- **Mili:** Calm Shiba architect (gold/purple/cyan-pink aura).
- **Miller:** Skeptic Pomeranian engineer (blazing gold/magenta/teal sparks).
- **Visual Style:** JoJo-inspired ink hatching, halftone dots, floating `ゴゴゴゴ` SFX.

## [0:00–0:25] Cold Open
- **Miller** *(SFX: ドドドド)*: "Recurrence is sacred! You can't translate a sentence without $h_{t-1}$!"
- **Mili:** "Watch us delete $h_{t-1}$ entirely. Global $O(1)$ hops, zero sequential training steps."

## [0:25–1:15] Core Mechanism
- **Mili:** "Queries, Keys, Values—dot, scale by $1/\sqrt{d_k}$, mask future tokens, split into $h$ heads."
- *(Visual: Figure 2 stacked arrows with `ズキュゥゥン`)*

## [1:15–2:15] Stress Test
- **Miller:** "Cute math, Mili—what happens at 100k tokens when $n^2 d$ melts your VRAM?"
- **Mili:** "It bites. That's why long-context engineering moves to FlashAttention, KV cache optimizations, and sparse/linear variants." *(SFX: ゴゴゴゴ)*

## [2:15–3:00] Citadel Verdict
- **Both:** (1) Drop recurrence for parallel training; (2) Multi-head + $\sqrt{d_k}$ scaling beats single-head averaging; (3) Watch $O(n^2)$ scaling. Full notes & quiz in the repo.
