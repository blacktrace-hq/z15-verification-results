# Z-15 V2 RERUN RESULT — the four V1 limits, closed

Per `PREREG-Z15-V2.md` (committed before any paid call), publish-whatever-it-is.
Same corpus, same banked substrate as V1 — hash gate verified both at execution.
Total measured spend $2.67, no duration-floor violations, exit clean.

## HEADLINE — deterministic anchor-fact floor (model-independent)

**90.48% of anchor facts survived compression+reconstruction.
Bootstrap 95% CI [86.90, 94.05], n=252 unique anchors. Verdict: HELD**
(registered bar: >=90 held / 75–89 degraded / <75 failed).

Stated plainly: the point estimate clears the bar by 0.48 points and the CI
dips into DEGRADED territory. HELD, barely, honestly.

| class | survived | rate |
|---|---|---|
| dates | 4/4 | 100% |
| hex identifiers | 2/2 | 100% |
| exact numbers | 148/158 | 93.67% |
| filenames/paths | 74/88 | **84.09%** |

A fact survives if its anchor token (number, filename, date, hex) appears in
the reconstruction with phrasing free to differ. No model touches this metric;
it reproduces by grep.

## What compression destroys first (Tao) — confirmed: long-tail specificity

Number survival decays with digit count: 1-digit 100%, 2-digit 98.2%,
3-digit 92.4%, **4-digit 82.4%, 6-digit 66.7%** (5/8-digit cells have n<=4,
too small to read). Filenames are the worst class at 84.09%. Round headline
numbers survive; precise identifiers, exact paths, and high-precision values
die first. This is exactly the class that predicts training harm if the
distilled corpus were used for training — see scope.

## The four V1 limits, closed
1. **Independent judge**: `llama-3.3-70b-versatile` via Groq — different
   family, different provider, no shared weights with the claude compressor.
2. **Full-document judging**: 16 position-aligned chunk pairs, 100% coverage,
   16/16 parsed.
3. **Reconstruction saved + complete**: `artifacts/z15-v2-reconstruction.txt`
   (114,493 chars), final chunk terminal-intact, written to disk before any
   scoring.
4. **Deterministic floor as headline**: above. The LLM judge is demoted to
   secondary opinion, as registered.

## Secondary — independent LLM judge (opinion, reported as such)
Mean **78.4%**, min 0%, over 16/16 pairs (`artifacts/z15-v2-judge-verdicts.json`).
Two pairs scored 0% with "completely different text" rationales: proportional
position-alignment drifts when the reconstruction (114K chars) compresses the
original (192K chars) unevenly, so some pairs compare mismatched content. That
is a limitation of the judging axis, not of the corpus — and it is why the
global, alignment-free deterministic floor outranks it.

The number that matters here: **the independent judge scores 78.4% where V1's
self-grading claude judge said 96%**. Some of that gap is alignment artifact,
some is self-assessment inflation; V2 cannot split the two. Either way, the
self-graded 96% does not survive independent review and should not be quoted
without this caveat again.

Continuity axis: difflib string-similarity 26.43% (V1: 27.93% on a truncated
reconstruction) — low as expected; propositions restructure prose.

## Truncation failure modes (Knuth: the bug is data)
5 suspected-truncation events fired during reconstruction; each retried in
halves, all recovered; every event (chunk index, tail bytes, retry outcome) is
in `artifacts/z15-v2-result.json` under `truncation_failure_modes`.

## Reference ceilings (Shannon)
Order-0 byte entropy of the corpus: 5.11 bits/byte → 36.11% order-0 lossless
ceiling. Measured lossless: gzip -9 65.82%, xz -9 71.32% byte reduction.
Frame: in BYTES, lossless xz crushes this corpus far beyond 34% — but xz output
cannot be fed to a model as context. Z-15's 33.94% is TOKEN reduction of
still-comprehensible text, a different axis. There is no free lossless ceiling
on that axis; the honest reference is the rate-distortion pair this run
publishes: **33.94% token reduction at 90.48% anchor-fact retention**. A lossy
rate without its distortion number is not a finding (V1 discipline, kept).

## Net economics (von Neumann) — measured basis only
Token counts by the engine's word-level tokenizer (not BPE), same counter V1
used: corpus 27,649 → substrate 18,264 tokens, **9,385 saved per consumption**.
- Measured pipeline cost: $13.61 per M tokens (this run's own claude ledger).
- Savings per consumption of the compressed corpus: **$0.128**.
- One-time compression cost (V1, estimated from this run's per-call costs —
  V1 didn't log per-call): **~$3.31**.
- **Break-even: ~26 consumptions.** Distill-once pays back after the corpus
  is read ~26 times at this pipeline's own cost basis.
- Training framing: N* = C_compress / (tokens_saved × c_train_per_token).
  c_train is a different, unknown basis — the formula is published, a fake
  constant is not.
- This V2 verification run itself cost $2.67 measured (cost ledger in the
  result JSON, per call, both seats).

## Scope — unchanged and explicit (Hinton)
This measures TEXT compression of ONE corpus via ONE model pipeline. It is not
an intrinsic rate (n=1: no error bar on 33.94% itself — Tukey repeat across
N>=5 corpora is registered), and it is NOT evidence that a model trained on
the distilled corpus performs equally — text preservation is the wrong proxy
for that. **The downstream train-and-eval test remains the registered, unbuilt
next step**, alongside the Pearl 10–40% sweep (blocked today by the $5 daily
cap; needs its own prereg) and a second judge family.

## Artifacts (all private-repo only — they quote the corpus)
- `artifacts/z15-v2-reconstruction.txt` — the reconstruction, complete
- `artifacts/z15-v2-result.json` — full result, cost ledger, failure modes, lost-fact list
- `artifacts/z15-v2-losses.md` — every lost anchor with context
- `artifacts/z15-v2-diff.html` — three-way diff, original/substrate/reconstruction,
  24 lost anchors highlighted in place (Bellard)
- `artifacts/z15-v2-judge-verdicts.json` — all 16 llama verdicts, raw
- `artifacts/z15_v2_rerun_SCRIPT.py`, `artifacts/z15_v2_diff_SCRIPT.py` — the execution

## Standing result after V2
33.94% token reduction / 1.514x (V1, unchanged) at **90.48% [86.90, 94.05]
deterministic anchor-fact retention (HELD)**, independently judged 78.4% mean
claim preservation by a cross-family llama seat. The 96% self-graded figure is
retired from unqualified use.
