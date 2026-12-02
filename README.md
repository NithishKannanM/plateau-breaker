# plateau-breaker

A semantic circuit breaker for autonomous AI agents. Detects when an agent has
stopped learning, even when its actions keep changing.

Every number here and in [`docs/`](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs) was produced by a script in this
repository and written to `metrics.json`. `scripts/check_readme.py` fails the
build if a figure is not backed by a measurement there.

## Accuracy at a glance

| corpus | recall | false-trip | negatives |
|---|---|---|---|
| TRAIL, 148 real annotated traces (`primary` labels) | 0.67 | 0.38 | 13 |
| live agent benchmark, hosted LLMs | 0.40 | 0.00 | 13 |
| hand-written long traces, `idempotent` declared | 1.00 | 0.00 | 2 |

Three things to know before you use these numbers:

- **Plateau stops more than a third of healthy real runs**, which is why
  blocking is off by default ([Should you enforce?](#should-you-enforce)).
- **On TRAIL, counting turns does as well.** A step cap that reads no content
  beats every detector we tested, including Plateau
  ([Length control](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/EVALUATION.md#length-control)).
- **The stall rule changed.** It now trips on 10 stagnant readings among the
  last 16 rather than 6 in a row. That moved TRAIL from 0.63 / 0.54 to
  0.67 / 0.38 and left the other two corpora unchanged
  ([The stall rule](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/EVALUATION.md#the-stall-rule)).

## Install

```bash
pip install plateau-breaker
plateau-breaker download        # one-time, ~90 MB encoder snapshot
```

The PyPI name is `plateau-breaker`; the import name is `plateau_breaker`.
(`plateau` on PyPI is an unrelated project — do not `pip install plateau`.)

`torch` from PyPI defaults to the CUDA build on Linux, which is roughly 2.7 GB <!-- external -->
of packages Plateau never uses. For a CPU-only install:

```bash
pip install plateau-breaker --extra-index-url https://download.pytorch.org/whl/cpu
```

To run the unreleased `main` instead:

```bash
pip install "plateau-breaker @ git+https://github.com/NithishKannanM/plateau-breaker"
```

After `download`, the encoder runs offline — there is no network call in the
decision path and no LLM API at any point. `plateau-breaker status` shows where
the weights went and which revision is in use.

## Quickstart

Two hooks around a tool call. The agent does not need to know it is being
watched.

```python
from plateau_breaker import PlateauGuard

guard = PlateauGuard()          # advisory by default; see "Should you enforce?"

for turn in agent_loop():
    decision = guard.before_tool(turn.action)
    if decision is not None and not decision.allowed:
        break                   # only ever fires when enforce=True

    observation = run_tool(turn.action)

    decision = guard.after_tool(turn.action, observation)
    if decision.would_block:
        log.warning("plateau: %s\n%s", decision.reason, decision.message)
```

`before_tool` is cheap — while the breaker is not OPEN it does nothing, and
while it is OPEN it answers without embedding anything. `after_tool` is the call
that embeds: one encode of two texts per turn, single-threaded, on CPU.

That is the same shape as a Strands `BeforeToolCall`/`AfterToolCall` pair or a
LangChain callback pair. A worked LangGraph wiring is in
`examples/langgraph_plateau.py`.

Pollers and status checks repeat by design. Declare them, or they will read as
a loop:

```python
guard = PlateauGuard(idempotent_tools={"check_build_status"})
```

That is a declaration by the deployer, not a detection — Plateau cannot tell a
poller from a stuck loop on its own.

### Should you enforce?

`enforce` defaults to `False`, and the reason is the
[TRAIL result](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/EVALUATION.md#real-traces-trail): on 148
real annotated agent traces Plateau measures **recall 0.67 at a false-trip rate
of 0.38**. A blocking default would halt more than a third of healthy runs. (It
was 0.63 at 0.54 before the stall rule changed — see
[The stall rule](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/EVALUATION.md#the-stall-rule).)

So the shipped default observes and reports; `decision.would_block` carries the
verdict, and `on_trip=` gives you a callback. Turn on `enforce=True` once you
have measured Plateau against traces of *your* agent — and note the per-split
numbers differ sharply (false-trip 0.44 on GAIA, 0.25 on SWE-Bench), so pick the
one that resembles your workload rather than the average.

For fewer false trips at some cost in recall, there is a stricter operating
point — on TRAIL it reads recall 0.60 at false-trip 0.31, and changes nothing
on the live or long-trace corpora:

```python
from plateau_breaker import PlateauConfig
guard = PlateauGuard(config=PlateauConfig(trip_after_loop=4))
```

```python
guard = PlateauGuard(enforce=True, on_trip=lambda d: alert(d.reason))
```

Advisory mode does not weaken the zero-cost guarantee: a tripped breaker still
performs no embedding while OPEN.

## Design

Two dials per turn:

| | **learned something** (novelty ≥ floor) | **learned nothing** (novelty < floor) |
|---|---|---|
| **confident** (action_sim ≥ ceiling) | **GRIND** — healthy batch job | **LOOP** — classic stall |
| **not confident** | **EXPLORE** — open-ended research | **THRASH** — varied actions, no progress |

Novelty is the trip axis. Similarity only sets the evidence bar. That revision
came from measurement: three genuinely different tools (`read_file`, `grep`,
`list_dir`) read `action_sim` 0.7397 against the same window, so MiniLM has no
low-similarity region for tool-call strings. Thrash is defined on the novelty
axis alone.

## Evaluation and limitations

The full evidence lives in two documents, kept out of this page so it stays
short:

- **[docs/EVALUATION.md](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/EVALUATION.md)** — every benchmark, with its caveats next to
  the numbers: the TRAIL results and their
  [length control](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/EVALUATION.md#length-control), the live agent benchmark, long and
  fixture traces, the novelty-floor sweeps, prior art, and how to reproduce
  each figure. Start with
  [everything wrong with the benchmark](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/EVALUATION.md#everything-wrong-with-this-benchmark-listed)
  and [our worst numbers](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/EVALUATION.md#our-worst-numbers-stated-plainly).
- **[docs/LIMITATIONS.md](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/LIMITATIONS.md)** — what Plateau gets wrong or cannot do, in
  seven items. Read it before turning on `enforce=True`.

## Parameters

| Parameter | Value | Owned by | Status |
|---|---|---|---|
| `NOVELTY_FLOOR` | 0.25 | `novelty_floor_probe` | only grid value inside the measured window; `floor_sweep` puts the usable range at 0.20–0.48 and confirms 0.25 |
| `WINDOW_SIZE` | 16 | `long_trace_sweep` | usable set {12, 16, 24}; provisional pending TRAIL. `floor_sweep` shows the usable floor range narrows as this grows |
| `K_SIGMA` | 1.0 | `long_trace_sweep` | every swept value usable |
| `TRIP_AFTER_LOOP` | 3 | `long_trace_sweep` | every swept value usable; 4 is the stricter operating point (`stall_rule_comparison`) |
| `STALL_K` / `STALL_M` | 10 of 16 | `stall_rule_comparison` | the default stall rule; 9 and 11 of 16 also beat the consecutive rule it replaced. `STALL_M` is `WINDOW_SIZE`, not a fitted value |
| `TRIP_AFTER_STALL` | 6 | `long_trace_sweep` | legacy `stall_rule="consecutive"` only; every swept value usable under that rule |

## Development

```bash
pip install -e '.[dev]'
python -m pytest                          # 359 passed, 2 skipped
python scripts/check_readme.py            # every documented figure traces to a measurement
```

Reproducing the published measurements needs the pinned dependency set, the
encoder snapshot and, for TRAIL, gated data. The full list of commands is in
[Reproducing the numbers](https://github.com/NithishKannanM/plateau-breaker/blob/main/docs/EVALUATION.md#reproducing-the-numbers).

The web console lives in `web/` and has its own checks:

```bash
cd web
npm ci
npm run check                             # parity, contract, ownership, contrast, build, offline
npm run verify                            # the above plus two headless-Chrome visual checks
```

## Contributing

[CONTRIBUTING.md](https://github.com/NithishKannanM/plateau-breaker/blob/main/CONTRIBUTING.md) is the place to start. It states the five
rules this codebase is governed by — they are cited by number throughout the
source and were, until recently, written down nowhere — and describes the
workflow for adding a measurement.

The short version: **the contribution is the script that measures the thing.**
A number cannot enter a document here unless a script in this repository
produced it, and `scripts/check_readme.py` fails the build otherwise.

Findings that make this project look worse are welcome, and there is an issue
template for exactly that. Two sections of the evaluation exist because
someone went looking for the flaw and found it.

- [Code of conduct](https://github.com/NithishKannanM/plateau-breaker/blob/main/CODE_OF_CONDUCT.md)
- [Security policy](https://github.com/NithishKannanM/plateau-breaker/blob/main/SECURITY.md) — and note that Plateau is **not** a safety
  filter; it detects stagnation, not harm
- [Third-party notices](https://github.com/NithishKannanM/plateau-breaker/blob/main/THIRD_PARTY_NOTICES.md)

## Licence

[Apache-2.0](https://github.com/NithishKannanM/plateau-breaker/blob/main/LICENSE). Third-party components and ported code are credited in
[THIRD_PARTY_NOTICES.md](https://github.com/NithishKannanM/plateau-breaker/blob/main/THIRD_PARTY_NOTICES.md); the TRAIL dataset is gated and
is never redistributed here.

## Citing this

See [CITATION.cff](https://github.com/NithishKannanM/plateau-breaker/blob/main/CITATION.cff), or use GitHub's "Cite this repository" button.

## Origins

Plateau began as a team project at the VIT Chennai Frontier AI Hackathon
(July 2026), developed in [AkulRanjan/Plateau-obs](https://github.com/AkulRanjan/Plateau-obs).
This repository continues it; the full history is preserved, so every earlier
commit keeps its original author.
