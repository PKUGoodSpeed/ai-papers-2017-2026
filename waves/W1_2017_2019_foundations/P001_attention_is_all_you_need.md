# P001: Attention Is All You Need (Vaswani et al., 2017)

## 1. Key Background
- **Problem:** Sequence transduction (e.g., machine translation, constituency parsing) traditionally relied on encoder-decoder RNNs (LSTMs/GRUs) or CNNs, with attention bolted on.
- **Bottleneck:** Recurrent models factor computation along token positions ($h_t = f(h_{t-1}, x_t)$), preventing intra-example parallelization and hurting batching at long sequence lengths. CNNs reduce sequential ops, but path length between distant positions grows linearly or logarithmically, hindering long-range dependency learning.
- **Challenged Assumption:** Sequence transduction does not require recurrence or convolution to represent order and dependencies; attention alone suffices.

## 2. Core Methodologies
### Pipeline
1. **Input / Output Embeddings + Sinusoidal Positional Encoding:** Map tokens to $d_{\text{model}}$-dim vectors (scaled by $\sqrt{d_{\text{model}}}$), add fixed sine/cosine positional encodings, and optionally tie embedding/pre-softmax weights.
2. **Encoder Stack ($N = 6$):** Multi-Head Self-Attention + Position-wise FFN (`FFN(x) = max(0, xW_1 + b_1)W_2 + b_2`), each wrapped in `LayerNorm(x + Sublayer(x))`.
3. **Decoder Stack ($N = 6$):** Autoregressive (shifted-right outputs) with (a) masked Multi-Head Self-Attention, (b) encoder-decoder Multi-Head Attention ($Q$ from decoder, $K, V$ from encoder), and (c) Position-wise FFN, each with residual + `LayerNorm`.
4. **Output Head:** Linear projection + Softmax over vocabulary.

### Key Structural & Math Changes
- **Scaled Dot-Product Attention:** Scales $QK^T$ by $1/\sqrt{d_k}$ so dot products with variance $d_k$ do not push softmax into near-zero-gradient saturation.
- **Multi-Head Attention:** Projects $Q, K, V$ into $h$ subspaces ($d_k = d_v = d_{\text{model}}/h$ in base config), runs parallel attention, concatenates, and projects via $W^O$.
- **Constant Path Length:** Any two positions interact in $O(1)$ sequential operations.

### Tensor Shapes (Base Reference)
- Residual stream: `(B, n, d_model)` with `d_model = 512` (encoder length $n$, decoder length $m$).
- FFN inner projection: `(..., d_ff)` with `d_ff = 2048`.
- Attention weights: `(B, h, n, n)` self-attention / `(B, h, m, n)` cross-attention.

## 3. Key Results & Trade-offs
- **Compute, Memory & Latency Cost:** Per-layer self-attention complexity is $O(n^2 \cdot d)$ with $O(1)$ sequential ops. Trained on 8 P100 GPUs: base (~0.4s/step, 100k steps, ~12h) and big (~1.0s/step, 300k steps, ~3.5 days), reaching 28.4 BLEU (EN-DE) and 41.8 BLEU (EN-FR).
- **Scaling Limits:** Quadratic $O(n^2 \cdot d)$ attention cost penalizes long sequences; restricted local windows ($r$) trade global hops for lower compute.
- **Failure Modes & Caveats:** Single-head averaging blurs distinct cues; shrinking $d_k$ or over-splitting heads degrades quality; autoregressive decoding remains sequential at inference.

## 5. 30-Min Deep-Dive Outline
| Timestamp | Segment | Highlighted Equations / Diagrams | Narration Hook |
| --- | --- | --- | --- |
| 00:00–04:00 | Cold Open & Paradigm Shift | Table 1 (complexity vs. path length) | "Why did we ever accept $O(n)$ sequential training as a law of nature?" |
| 04:00–11:00 | Attention Math & Head Splits | Figure 2; variance $d_k$ scaling | "If $q \cdot k$ has variance $d_k$, softmax dies—here's the exact cure." |
| 11:00–18:00 | Encoder-Decoder & Masking | Figure 1; `LayerNorm(x + Sublayer(x))` | "Same residual skeleton, one causal wall, and cross-attention bridges." |
| 18:00–24:00 | Order Without Recurrence | Sinusoidal $PE$ equations | "Can sine waves carry relative offsets without a single loop?" |
| 24:00–30:00 | Training, Limits & Verdict | 8×P100 schedules; label smoothing | "Where the 2017 blueprint still shines—and where production pushes back." |

## 6. Quiz (16 Mechanism Questions)
1. Why does recurrence limit intra-example training parallelization?
2. What is the maximum path length of self-attention in Table 1?
3. When is self-attention's per-layer complexity lower than a recurrent layer's?
4. Why does scaled dot-product attention divide by $\sqrt{d_k}$?
5. What happens in decoder self-attention to enforce causality?
6. Which tensors come from the encoder in encoder-decoder attention?
7. How are residual connections and LayerNorm combined around each sub-layer?
8. What are the input/output and inner dimensions of the position-wise FFN?
9. Why use multi-head attention instead of a single large attention head?
10. What structural property motivated sinusoidal over learned positional encodings?
11. How does restricted self-attention of neighborhood $r$ alter maximum path length?
12. What training batching strategy is used for WMT 2014 pairs?
13. How does label smoothing affect perplexity versus BLEU?
14. What checkpoint post-processing is applied before evaluation?
15. What happens to quality in Table 3 variations when $d_k$ is reduced?
16. What do Figure 4's layer-5 heads illustrate about learned attention?

### Answer Key
1. $h_t$ depends on $h_{t-1}$, forcing sequential step-by-step computation.
2. $O(1)$ constant path length between any two positions.
3. When $n < d$ (sequence length smaller than model width).
4. Prevents dot-product variance growth from saturating softmax gradients.
5. Future positions are masked (e.g., $-\infty$ before softmax) with shifted targets.
6. Keys ($K$) and Values ($V$) come from encoder output; Queries ($Q$) from decoder.
7. Post-sublayer residual addition: `LayerNorm(x + Sublayer(x))`.
8. `d_model = 512` in/out, `d_ff = 2048` inner width.
9. Preserves subspace diversity instead of collapsing into single-head averaging.
10. Linearly represents relative offsets and supports length-extrapolation hypotheses.
11. Trades global connectivity for local windows / lower complexity.
12. Length-grouped batching (~25k source and ~25k target tokens per batch).
13. Hurts perplexity slightly while improving BLEU/calibration.
14. Checkpoint averaging (e.g., last 5 for base, last 20 for big).
15. Degrades modeling capacity/quality when heads are overly shrunk.
16. Heads specialize in syntax, coreference/anaphora, and positional/structural patterns.
