# Documented limitations

What plateau-breaker gets wrong or cannot do, measured where it can be. The
benchmark-specific caveats sit next to their numbers in
[EVALUATION.md](EVALUATION.md); this list is the ones a deployer needs to know
regardless of benchmark.

1. **Fixture 3b (varied error strings) is still a known miss.** At three turns
   it is too short for the window to help: lexically varied failure messages
   read as new information on short-string embeddings. Kept honest by
   `test_fixture_3b_varied_errors_is_a_known_miss`. The 61-turn version of the
   same pattern *is* now caught, which tells you the fix is length and memory,
   not thresholds.

2. **Polling tools must declare `idempotent: true`.** Measured pollers span
   0.0067–0.2311, overlapping the loop band, and no floor can separate them — a
   poller is informationally stalled by construction. This is now implemented
   (`Detector.evaluate(..., idempotent=True)` holds the hit counters rather than
   advancing or resetting them) rather than being prose, but it remains a
   deployment burden the caller carries. See
   ["Our worst numbers"](EVALUATION.md#our-worst-numbers-stated-plainly).

3. **No thrash floor.** Three different tools score 0.7397, so `mu − k·σ` cannot
   find a low-similarity region that does not exist. Not patched with a
   constant.

4. **The embedding ceiling is real and unsolved.** MiniLM cannot distinguish
   `read_file` from `grep` from `list_dir` — they read 0.7397 mutual similarity.
   For tool-call strings, the exact domain where the novelty signal matters
   most, the encoder has no low-similarity region at all. Every result here
   inherits that limit.

5. **`window_size` is provisional.** The sweep says 12, 16 or 24; it cannot say
   which, because that depends on how many distinct ways a real agent rewords
   itself before repeating. See the caveat under
   ["The result that matters most"](EVALUATION.md#the-result-that-matters-most).

6. **On real traces, Plateau false-trips more than a third of healthy runs,
   and does no better than counting turns.** Recall 0.67, false-trip 0.38 on
   TRAIL under the `primary` mapping — against 0.00 false trips on our own
   traces — and a step cap that reads no content beats it, on whole-trace
   labels and on onset-localized ones (see
   ["Length control"](EVALUATION.md#length-control)). No detector
   reaches recall 1.00 with zero false trips on real data. This is the single
   biggest open problem and it is not close. See
   ["Everything wrong with this benchmark"](EVALUATION.md#everything-wrong-with-this-benchmark-listed)
   for the six things wrong with the benchmark itself, which are also real.

   The investigation below dissected the **seven** false trips of the previous
   stall rule (6 stagnant readings in a row; recall 0.63, false-trip 0.54). Its
   scripts are pinned to that rule, so every figure in the rest of this caveat
   describes it. It is what led to the windowed rule, which removes two of the
   seven; the five that remain all fire on the loop path.

   **It is a detector limitation, not input contamination — investigated, not
   assumed** (`metrics.json → trail_scaffold_investigation`,
   `scripts/trail_scaffold_investigation.py`). Since [benchmark caveat 6](EVALUATION.md#everything-wrong-with-this-benchmark-listed) shows most
   verbatim repetition in TRAIL is the harness re-issuing prompt templates, the
   obvious hypothesis was that Plateau reads that harness loop as agent
   stagnation. It does not, and the reason is structural. Plateau's trip axis is
   `obs_novelty`, computed against **observation** vectors; scaffold prompt text
   in TRAIL is the **action** half of an LLM turn, which feeds only
   `action_sim`, and `action_sim` merely selects the 3-turn LOOP path over the
   6-turn STALL path. Scaffold repetition can hurry a trip along; it cannot
   cause one.

   Deleting the entire action axis — `novelty_only`, which strictly contains
   every channel scaffold text can reach — removes **2 of the 7** false trips
   and costs 11 true positives (recall 0.6333 → 0.45). So at least **5 of 7 are
   provably scaffold-independent**, and 2 is a loose ceiling: of the two
   removed, one was carried by repeated *tool* calls rather than scaffold, and
   the false trip with the most scaffold in its decisive window survives. Of the
   35 turns that actually carried the seven trips, 80% were the model's own
   completions resembling each other, 11% repeated tool results, 9%
   structurally similar scaffold — and **none were verbatim scaffold
   repetition**.

   Five representations were scored on the same 73 traces. None trades well:

   | representation | recall | false-trip | TP lost | FP removed |
   |---|---|---|---|---|
   | current | 0.6333 | 0.5385 | 0 | 0 |
   | re-issued prompts masked | 0.5667 | 0.5385 | 4 | **0** |
   | re-issued prompts dropped | 0.3833 | 0.3846 | 15 | 2 |
   | tool spans only | 0.1333 | 0.0000 | 30 | 7 |
   | *all* LLM actions masked | 0.9167 | 1.0000 | 0 | 0 |

   Masking the harness's re-issued prompts while leaving every completion and
   the trace length untouched removes **no** false trips at all. `tool_only`
   reaches 0.00 only by ceasing to fire — mean trace length falls from 18.9
   turns to 4.5, below what any multi-turn detector needs, at the cost of 30 of
   38 true detections. **No representation tested has a net-positive trade.**

   The last row is the upper bound on what the action axis can do, and it is
   worth reading carefully because it moves in the *unhelpful* direction.
   Masking every LLM action — not just the repeated ones — takes recall to
   0.9167 and the false-trip rate to 1.0000: the detector fires on all 13
   negatives. This row is a controlled comparison against `current`: no
   observation vector changes, tool turns are untouched, and mean trace length
   stays at 18.9 turns, so the action half is the only thing that moved.

   That is the structural bound made visible rather than argued. Making
   scaffold text *maximally* repetitive does not produce a detector that reads
   healthy traces as healthy — it produces one that trips on everything,
   because `action_sim` only raises confidence, and confidence only shortens
   the patience window. Scaffold repetition can hurry a trip along; it has no
   channel by which to cause one, and no channel by which removing it can fix
   one.

   What the false trips actually are: the agent's own reasoning, iterating.
   Successive model completions embed at cosine 0.77–0.94 against each other,
   which reads as stagnation to a fixed novelty floor. `metrics.json →
   trail_novelty_by_span_kind` measures how bad that is, per span kind, over
   1310 turns:

   | turns | share reading stagnant | best balanced accuracy *any* floor achieves |
   |---|---|---|
   | LLM, healthy trace | 0.7462 | — |
   | LLM, stagnant trace | 0.7594 | **0.5410** (chance = 0.50) |
   | tool, healthy trace | 0.3182 | — |
   | tool, stagnant trace | 0.4581 | 0.5846 |

   **On LLM completions the novelty axis is very nearly uninformative.** Three
   quarters of turns read as stagnant whether the trace is healthy or not
   (0.7462 against 0.7594), and no threshold anywhere separates the
   two populations better than 0.5410 against a chance baseline of 0.50. This is
   the thrash floor's failure repeating on the other axis: a threshold placed in
   a region the encoder does not resolve. On tool observations the signal is
   real but weak, and the shipped floor of 0.25 is already close to the best
   available (0.23).

   That explains the rest of the section. False trips are not contamination and
   not a misplaced threshold; a healthy trace accumulates six consecutive
   stagnant LLM turns simply by being long enough, which is why trace length
   (d=+1.54) and longest stagnant run (d=+1.76) were the only features
   separating false-tripped healthy traces from untouched ones, and why
   `tool_only` — the one representation whose observations do carry signal —
   still failed, by shortening traces below the length any multi-turn detector
   needs.

   Read the two accuracy figures as directional only. They pool turns across
   traces, so within-trace correlation makes the effective sample far smaller
   than the turn counts suggest — the healthy side is 152 turns drawn from 13
   traces, and only 22 of them are tool turns. What is robust is the ordering
   and the closeness to chance on LLM spans, not the third decimal.

   **How many of the seven are unambiguously wrong is a labelling question, and
   it is reported rather than settled** (`metrics.json →
   trail_false_trip_autopsy`, `scripts/trail_false_trip_autopsy.py`). All seven
   traces carry annotated errors; none is error-free. Four of them carry
   categories that the `broad` mapping counts as a positive, which is why the
   same detector on the same traces reads false-trip 0.5385 under `primary` and
   0.375 under `broad` — and 0.6571 under `strict`, where 35 of the 73 traces
   are negatives. **Three are negative under every mapping we sweep**, and those
   three are the irreducible floor: no category judgement makes them right.

   This is not an argument for the looser mapping. Which error categories
   constitute a plateau is a judgement call this project sweeps precisely
   because it will not defend one choice, and the headline stays quoted under
   `primary`. It does mean the honest statement of the open problem is *at
   minimum* three false trips out of 13 negatives, and 0.54 under the mapping
   we published then — not that 0.54 is a rate with no judgement inside it.
   Under the windowed rule the same mapping reads 0.38, 0.25 under `broad` and
   0.57 under `strict`.

7. **The synthetic traces flattered us and we could not have known that from
   them.** Every hand-written trace can only confirm what its author already
   believed. The gap between the [TRAIL](EVALUATION.md#real-traces-trail) and
   [long-trace](EVALUATION.md#detection-on-long-traces) tables is the argument for never
   quoting the synthetic ones alone.
