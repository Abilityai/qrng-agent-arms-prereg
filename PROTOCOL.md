# QRNG-Agent-Arms - Measurement & Experiment Plan

**Status:** FROZEN 2026-07-14 (tag qrng-agent-arms-prereg-v1; pilot gates R1-R4 + A-7 validation all passed; amendments A-1..A-7 logged). Previously: Design APPROVED 2026-07-13 (operator gate): paired 200-question two-arm design; registration act = git tag + OSF deposit; explorer model = claude-sonnet-5 pinned, temperature 0
**Created:** 2026-07-13 by claude-fable-5 (Cornelius 01.25)
**Source idea:** `Brain/00-Inbox/Quantum Consciousness Communication Test - Voice Memo Excerpt.md` (provenance: originated, Eugene 2026-07-12); operationalized in `resources/scientific-articles/qrng-steered-agent-consciousness-field/manuscript.md` Section 4 + Table 3
**Related KB:** [[Bell's Theorem as the physics of cosmic oneness]], [[Information is the non-local binding medium of reality]]
**Infrastructure:** Trinity (`experiment-agent-qrng-arms`)
**Publication target:** empirical follow-up to the protocol article, via `/sci-article-write`

---

## 1. Framing: the instrument, not the artifact

The experiment measures whether an autonomous agent's exploratory cognition differs when steered by live quantum entropy versus pseudorandom entropy, when *everything else is bit-identical*. The claims, in dependency order:

1. **Signal exists (sensitivity proof, offline):** the pipeline can detect a difference when one is planted - a mock entropy backend with a hidden context-correlated bias must produce a detectable effect on the congruence endpoint. If the instrument cannot see a planted signal, a null on the real comparison is uninterpretable.
2. **The instrument is reliable:** the blinded rating panel agrees with itself (ICC gate) and re-rates identical reports consistently; the congruence metric is deterministic by construction (reliability = 1).
3. **The instrument discriminates:** deliberately degraded session reports must score reliably lower than originals (positive control, the Galak-style "forward control" of this design).
4. **The reading is not a probe artifact:** sham sessions (full pipeline, no cognitive consumer) must show no congruence structure; Arm P shares every pipeline component, so any Q-P difference isolates the entropy source and nothing else.

If (2) or (3) fails at pilot, the main phase does not start.

## 2. Research questions and pre-registered hypotheses

| ID | Question | Hypothesis | Decision criterion (pre-registered) |
|----|----------|------------|-------------------------------------|
| RQ1 (primary) | Does entropy source change blinded session quality? | H0: no difference (physics prediction). H1: any reliable difference | Paired default-Bayes t-test (Cauchy r = 0.707) on the composite rating across question pairs. BF10 >= 10 -> anomaly candidate; BF01 >= 10 -> invariance confirmed; else inconclusive (reported as such) |
| RQ2 | Does entropy source change context-congruence (embedding similarity between the declared context and the landed neighborhoods)? | H0: no difference. H1: Q sessions land more (or less) context-congruent neighborhoods | Same paired BF criterion on mean congruence per session. Fully mechanical endpoint - no raters |
| RQ3 | Do Arm Q byte draws deviate from uniform-reference expectation? | H0: no deviation | Pre-registered battery per draw set: mean vs 127.5, Wald-Wolfowitz runs, lag-1 autocorrelation, chi-square over byte values. Family-corrected alpha = 0.001 (Bonferroni over 4 tests) |
| R1 (gate) | Is the rater panel reliable? | - | ICC(2,k) >= 0.5 across the panel on pilot reports; test-retest r >= 0.7 on 10 duplicate reports |
| R2 (gate) | Does the instrument discriminate? | - | Degraded-vs-original paired BF10 >= 10 (expected effect large, d >= 0.8) |
| R3 (gate) | Is the pipeline artifact-free? | - | Sham-session congruence consistent with the matched null distribution (BF01 >= 3) |
| R4 (gate) | Is the session engine deterministic? | - | Same 192 bytes + frozen config -> identical report hash on re-run. If the LLM API is not bit-deterministic at temperature 0, log amendment A-x and switch to k = 3 repeats per session with median composite (pre-freeze) |

Rivals are symmetric by construction: BF01 >= 10 publishes as an invariance demonstration (the protocol article already frames the null as a first-of-kind result); BF10 >= 10 publishes as an anomaly candidate chained to the escalation ladder (artifact audit -> replication -> certified source). No outcome is a failed experiment.

## 3. Design

### 3.1 Factors

| Factor | Levels | Notes |
|--------|--------|-------|
| Entropy source | Q (live ANU QRNG draw, context declared pre-measurement) / P (seeded CSPRNG, protocol-scoped sandbox) | The only intended difference between arms. Production draw log and reserve are never touched by Arm P (channel invariant preserved; sandbox separately logged) |
| Question (pairing unit) | N pre-committed exploration questions | Each question runs once per arm (paired design controls question-difficulty variance). Order within pair counterbalanced by the randomization list |

### 3.2 Controls (additional runs)

| Control | Runs | Purpose |
|---------|-----:|---------|
| Sham sessions (pipeline, no LLM consumer) | 10 pilot + 20 main (both sources) | Artifact detection on byte + congruence endpoints (R3) |
| Degraded-report positive controls | 10 pilot + 20 main | Instrument discrimination (R2): originals with findings section mechanically scrambled/genericized must rate lower |
| Duplicate-report re-ratings | 10 pilot | Test-retest reliability (R1) |
| Reserve-fallback draws | as they occur | NOT confirmatory Arm Q data. Live-draw failure -> session postponed, not swapped; reserve-stamped sessions analyzed exploratory only |
| Mock-backend hidden-signal run | offline, unlimited | Sensitivity proof (claim 1); also the smoke test's dynamics check |

### 3.3 Per-run configuration

- **One session** = one 192-byte draw -> seed pointer (bytes 0 to 63) + bridge pointer (64 to 127) -> k-NN neighborhoods against the FROZEN index -> move (rejection-sampled mod 6) + lens (mod 16) from bytes 128 to 191 -> one exploration LLM call (fixed prompt template: declared context + top-3 seed and top-2 bridge note excerpts + move + lens instructions) -> session report (fixed format).
- **Frozen environment (committed to the agent repo before pilot):** FAISS index snapshot + metadata + PCA basis, lens table, prompt templates, question list, randomization list, explorer and rater model IDs, temperature 0, fixed max tokens. No reindexing for the experiment's duration.
- **Declared context:** each session's context string = fixed template over its assigned question, composed and logged BEFORE the draw (both arms; Arm P logs it identically for symmetry).
- **Question list:** generated at design time from KB thinking-topic seeds and neutral exploration prompts; committed with the randomization list at registration. Nobody selects questions after seeing any data.
- **Pacing:** ANU free tier ~1 request/min -> live draws spaced >= 90 s; sessions chunked (engine `--stop-after`), foreground execution per trinity-patterns.
- **Sample size:** main N = 200 pairs (400 rated sessions). For a paired default-Bayes t-test this exceeds the ~N = 170 needed for BF01 >= 10 to be reachable under H0, and gives BF10 >= 10 sensitivity for d >= ~0.25. Pilot = 15 pairs (30 sessions) + controls; the pilot's design analysis (BF sensitivity simulation with measured rating variance) fixes final N as a pre-freeze amendment if needed.

## 4. What to measure (instrumentation)

### 4.1 Atomic records (one JSONL line each, append-only)

- **session record:** session_id, pair_id, arm, order-in-pair, question_id + question hash, declared context string, draw {source: anu-qrng-live | csprng-sandbox | reserve-cached, ts, full hex, reserve age if any}, pointer results (note_ids + similarities, both neighborhoods), move + lens + consumed byte indexes (incl. rejected bytes), prompt hash, resolved model ID, effective request params, token usage, raw response, report content hash.
- **rating record:** rating_id, session_id (blinded ref), rater ID (model + prompt-variant hash), rubric scores (usefulness, novelty, groundedness, 1 to 7), composite, rationale text, resolved model ID, effective params, token usage.
- **byte-stats record:** per draw - mean, runs statistic, lag-1 autocorrelation, chi-square, computed at write time by the engine (stdlib).

### 4.2 Derived codings

Composite rating = mean of 3 rubric dimensions averaged over the 3-rater panel. Human validation gate: Eugene hand-rates 10 pilot reports; Spearman rho >= 0.5 vs panel composite, else the rubric is revised (pre-freeze, logged).

### 4.3 Per-iteration dynamics

Cumulative BF trajectory (monitoring only - NOT a stopping rule; N is fixed), congruence distributions per arm, byte-stat control charts vs the reference expectation, live-draw failure/fallback rate.

### 4.4 Anchors / drift detection

A fixed anchor question re-run (Arm P, fixed seed bytes) every 25 sessions must reproduce its report hash (or its k-repeat rating within test-retest bounds if R4 fell back to repeats) - detects silent model or index drift. A sanity anchor: one deliberately absurd degraded report inserted per rating batch must always land in the bottom decile.

### 4.5 Reliability gates

R1 to R4 as pre-registered in Section 2; all evaluated at pilot, all numeric, all gate the main phase.

## 5. Analysis plan

### 5.1 Primary endpoint

Blinded composite rating per session; paired difference (Q minus P) per question pair.

### 5.2 Confirmatory analyses (frozen at pre-registration)

- RQ1: paired default-Bayes t-test (Cauchy r = 0.707) on composite rating pairs; posterior estimate + 95% CrI reported alongside BF.
- RQ2: identical machinery on per-session mean congruence (cosine of declared-context embedding vs landed-neighborhood embeddings, frozen embedding model).
- RQ3: the 4-test byte battery on the pooled Arm Q live draws, alpha 0.001 family-corrected.
- Gates R1 to R4 with the thresholds above.

### 5.3 Exploratory

Everything else, labeled: per-dimension rubric effects, move/lens interaction, order effects, reserve-draw sessions, time-of-day, rater-model differences, cumulative-BF shape.

### 5.4 Known biases and controls

| Bias | Control |
|------|---------|
| Rater verbosity/length preference | Report format fixed-length-bounded; length included as covariate in an exploratory check |
| Question difficulty variance | Paired design (each question in both arms) |
| Time/model drift across the run | Interleaved arm order (randomization list), anchor question every 25 sessions, pinned model IDs |
| Live-API outage asymmetry | Postpone-not-swap rule; fallback sessions quarantined as exploratory |
| Designer goal-orientation (the May/Bancel critique) | Questions + randomization pre-committed; contexts logged pre-draw; ledger append-only; the critique is disclosed, not claimed solved - independent replication is the escalation answer |
| LLM temp-0 nondeterminism | R4 gate; k = 3 repeats fallback with median composite |
| Rating-model contamination (rater has seen the article's framing) | Reports stripped of all arm/source/experiment metadata; rubric mentions neither quantum nor randomness |

### 5.5 Provenance rules

SHA-256 on every prompt template, config, question list, and report; every manuscript number born in `analysis/` scripts; raw LLM outputs retained verbatim in runs/; runs append-only, exclusions by annotation.

## 6. Trinity implementation

- **Agent:** `experiment-agent-qrng-arms` (repo `Abilityai/experiment-agent-qrng-arms`, private), scaffolded via `/create-agent:custom` with skills: `smoke-test`, `run-sessions` (chunked pair executor), `run-ratings` (blinded rating batches), `experiment-status`, `export-bundle`.
- **Engine:** single Python engine per `reference/engine-contract.md` - deterministic chunked resume (`--stop-after N`), backends: `anu-live` (rate-limited, live draws), `csprng` (seeded from the randomization list), `mock` (hidden context-correlated bias for smoke/sensitivity), `reserve` (quarantine-tagged). Frozen index + PCA basis shipped in `data/frozen-index/`. Rating pipeline reads reports through a mechanical blinder (strips frontmatter/labels) before any rater call.
- **Data layout = the /sci-article-write bundle:** `runs/*.jsonl` (sessions, ratings, byte stats), `data/*.csv` (flattened), `config/` (hashed), `experiment/PROTOCOL.md` (this file, tracking copy), `analysis/`.
- **Isolation:** the experiment agent never touches Cornelius's production `resources/entropy/` reserve or draw log. Arm Q live draws are its own; the production channel invariant (never substitute PRNG) is preserved because the sandbox is a different channel, clearly labeled in every record.

## 6a. Budget (order-of-magnitude, pilot refines)

- Explorer call: ~10 to 16k tokens in / ~1.5k out, sonnet-class, temp 0 -> ~$0.05 to 0.10 per session.
- Ratings: 3 raters x ~3k tokens, haiku-class -> ~$0.01 to 0.03 per session.
- Pilot (30 sessions + 30 control ratings + shams): **~$5 to 10**.
- Main (400 sessions + controls + ratings; x3 if R4 forces k-repeats): **~$40 to 150**.
- Cap proposal: **$200 total**; levers if over: haiku explorer, k = 1, N = 150 pairs (still BF-sensitive at ~d = 0.3).
- ANU API: free tier, paced. No cost.

## 7. Phases and gates

| Phase | Content | Gate to proceed |
|-------|---------|-----------------|
| 0. Offline | Engine + mock hidden-signal smoke test, local + remote | Smoke PASS (dynamics + resume bit-identity + schema), zero spend |
| 1. Pilot | 15 pairs + 10 shams + 10 degraded + 10 duplicates | R1 to R4 all pass; human-validation rho >= 0.5; measured cost within 2x estimate; operator approves main spend |
| 2. Main | 200 pairs + 20 shams, interleaved, chunked | Freeze first: git tag `qrng-agent-arms-prereg-v1` (+ optional OSF deposit - operator decision); budget tracked, stop at +25% overrun |
| 3. Analysis + write-up | Confirmatory per 5.2, bundle export, `/sci-article-write` | Bundle integrity (row counts, hashes resolve) |

**Pre-registration act:** freeze this file (git tag `qrng-agent-arms-prereg-v1`) before Phase 2. Sections 2 and 5.2 become immutable; later additions are labeled exploratory.

## 7a. Pre-freeze amendments (logged)

**A-1 — 2026-07-13 — temperature parameter omitted for claude-sonnet-5**

The Anthropic Messages API returns HTTP 400 "temperature is deprecated for this model" for `claude-sonnet-5`. The temperature parameter is therefore omitted from API request bodies for claude-sonnet-5 (and claude-opus-5, claude-fable-5 by same family); the API default governs. Haiku-class rater models still receive `temperature=0`. Engine fix: `engine/qrng_arms.py`, set `_NO_TEMP_MODELS`. The R4 gate (report-hash determinism) remains applicable; if repeated identical calls produce differing hashes, escalate to R4 k=3 fallback per protocol. No hypotheses, confirmatory analyses, or arm assignments altered.

**A-2 — 2026-07-13 — paced in-chunk retries for live ANU draws**

The legacy ANU endpoint (qrng.anu.edu.au, mid-migration to AWS) returned HTTP 500 on ~50% of pilot live draws. The live backend now makes up to 3 paced attempts per draw (each after the full 90 s pacing interval) before postponing the session. The rate limit is always respected; the declared context still precedes whichever measurement succeeds; failed attempts are visible in the draw meta (`attempt` field). Postpone-not-swap behavior unchanged. No hypotheses, confirmatory analyses, or arm assignments altered.

**A-3 — 2026-07-13 — anchored rating rubric + control n raised to 15**

Pilot gate evidence: the unanchored rubric floor-compressed ratings (mean composite 1.76/7, 14/30 sessions at floor <= 1.5), and R2 discrimination reached only BF10 ~ 4.2 (< 10 threshold) despite all 10 pairs correctly ordered (d = 0.93). The rater system prompt now carries explicit scale anchors (4 = typical adequate session; full-scale use instructed), and degraded-control n rises from 10 to 15 for evidence strength. The pilot will be RE-RATED under the revised rubric into new append-only files (suffix _v2); the original ratings are retained. Operator approved 2026-07-13.

**A-4 — 2026-07-13 — genuinely diverse rater panel**

Pilot R1 (ICC = 0.995, retest r = 0.997) was inflated by panel homogeneity: three temperature-0 instances of the same model are one rater counted thrice. The panel is now three distinct (model, persona) raters: haiku/PRAGMATIST, sonnet-5/SCHOLAR, haiku/SKEPTIC (config `rater_panel`). Effective params per rating record carry the actual model. Operator approved 2026-07-13.

**A-5 — 2026-07-13 — explorer thinking disabled + empty-output guard + cognitive-step repair**

Root cause of 30 empty pilot reports (caught by the operator): claude-sonnet-5 runs ADAPTIVE THINKING by default when the `thinking` parameter is omitted, `max_tokens` caps thinking+text combined, and `thinking.display` defaults to omitted — at max_tokens=1600 every explorer completion was consumed entirely by invisible thinking, leaving zero text. All v1/v2 rating and R2/R4-llm gate results are therefore INSTRUMENT-INVALID (they rated empty documents) and are retained but superseded. Fixes: (1) explorer requests now send `thinking: {"type": "disabled"}` (accepted on sonnet-5; matches the protocol's deterministic-intent design; recorded per call as `thinking_sent`); (2) engine hard-fails on any empty LLM completion — an empty artifact can never again be silently recorded; (3) repair pass re-runs ONLY the cognitive step for the 30 recorded sessions, reusing recorded draws/pointers/moves verbatim (NO redraws) into `sessions_pilot_repaired.jsonl` (originals retained); controls/ratings/gates recomputed against repaired reports (suffix `_v3`). No hypotheses, confirmatory analyses, arm assignments, or draw data altered.

**A-6 — 2026-07-13 — robust rating parser + R4 k=3 fallback engaged**

(a) The sonnet-5 SCHOLAR rater emits unescaped quotes inside its JSON rationale on ~20% of calls, failing strict json parsing (6 main + 2 duplicate ratings, all variant 1; the three numeric scores are intact in the raw output). Parser now falls back to regex extraction of the three 1-7 integers; the 8 failed records were re-extracted from their RECORDED raw outputs (append-only corrections, no new API calls, originals retained). (b) R4 LLM-redo on real reports returned DIFFERENT — claude-sonnet-5 with thinking disabled is not bit-deterministic across identical calls. Per the PRE-REGISTERED R4 fallback, the MAIN phase runs k = 3 explorer generations per session, each panel-rated; the session composite is the median of the three panel means. Pilot gates are computed on k = 1 (instrument gates only; noted). No hypotheses, analyses, or assignments altered.

**A-7 — 2026-07-14 — human-validation gate replaced by independent strong-model validation**

The operator declined the 10-report hand-rating. Replacement: ten independent claude-fable-5 subagents (a different model family from the haiku/sonnet rating panel, fresh context each, blinded packet text only, no access to panel scores or arm labels) each rate one pilot report on the same 1-7 anchored rubric; gate = Spearman rho >= 0.5 between the independent scores and the panel composites. This is weaker than human validation — LLM-validating-LLM cannot establish that the panel tracks the OWNER's judgment — so the construct-validity limitation is now permanent and must be disclosed in the manuscript's limitations. No hypotheses, analyses, or assignments altered.

## 8. Threats to validity (written NOW, for the paper's limitations section)

- **Trusted, not certified source:** ANU output carries source-side post-processing of contested description; hypotheses are pitched at outcome selection, not waveform structure. A positive result must survive migration toward a certified source before any strong claim.
- **Effect-size ceiling:** the prior literature's residue lives in the fifth decimal place per bit; this design is powered for behavioral-scale differences (d >= ~0.25) only. A null does not address microscopic effects - stated in the paper.
- **Construct validity of "session quality":** LLM-panel ratings are a proxy; the human-validation gate (rho >= 0.5, n = 10) is thin and says so.
- **Single system, single designer, self-run:** the May/Bancel experimenter critique applies with full force and is answerable only by independent replication - the design's contribution is making that replication a `git clone` away.
- **Question-list representativeness:** findings generalize to this KB and question distribution, not to agents at large.
- **LLM nondeterminism residue:** if R4 falls back to k-repeats, arm contrasts inherit rating-sample noise; the design analysis re-runs with measured variance before freeze.
