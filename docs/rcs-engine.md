# RCS Engine — results

Repository: https://github.com/zenoamo/rcs-engine

## Claim tested
Structure, concepts, and causal hypotheses can be discovered from relations and observations, without pre-registering a large vocabulary, while keeping uncertainty and the inference/evidence distinction explicit.

## Results
- Hidden-rule world (rule not disclosed): prediction accuracy 0.82 (first half) → 0.97 (second half), 1.00 held-out.
- Rule reconstruction after an unannounced meaning swap: late accuracy 0.95 with reconstruction vs 0.225 without.
- Noisy world (70% action success): accuracy 0.681 → 0.715 → 0.730, near the theoretical ceiling; self-model estimate 0.709.
- AG News (train 2,000 / validation 500 / test 500): test accuracy 0.856 vs majority 0.254 and frequency 0.488; without concepts 0.848.
- Calibration: temperature scaling on validation only (T=6.0) reduced mean test confidence 0.976 → 0.805 and ECE 0.124 → 0.075, accuracy unchanged.
- Japanese character models: best 0.468 next-character accuracy (6-gram, 3,000 articles). Generation remained Japanese-like fragments, not coherent meaning.
- Semantic extraction: 381 subject–relation–object triples from 100 Japanese Wikipedia articles; patterns and quality are still narrow and rough.
- Multiplicative layer scoring: interpretation strength as a product of structure, context, intention, memory, and confidence, so a near-zero layer yields "unknown" instead of fluent nonsense.

## Limits
Not AGI and not conversation-level. Correlation, temporal order, and paths are never treated as proof of causation; unidentifiable quantities stay explicitly unidentifiable.
