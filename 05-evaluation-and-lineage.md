# 05. Evaluation and Lineage

**Status:** The design set is at revision 35; this document was last changed in revision 35. The prototype (`gatedtrain` 0.7.2) implements revision 29 except the training-seed unit of revision 20 (05 §3.3); revision 30 is implemented on a development branch of it and is not yet in a release. Revision 31 (AN-38 to AN-42, 05 §18.13, amended in revisions 32 to 35) is a draft that no release implements; AN-38 and AN-39 are being implemented on a development branch of the prototype. Frozen until G0 closes; deferred items in `open-issues.md`. Proposed sub-design.

**Revision:** 9 (2026-11-05); applies R9-5 and R9-6 of the round-3 review (record not published). Revision 8 parent: `design.md` (the overview). Implements overview decisions D10 and D11, the exit procedures referenced in overview §7.1, and the round-2 decisions R8-16 and R8-17 plus the statistical parts of R8-2 and R8-15 (round-2 review record, not published).

**Scope:** the statistical gate library, the G0 feasibility comparison and the parity procedures for phase exits, evaluator independence, online reward-hacking detection, human-feedback statistics, per-family evaluators, contamination checks, the lineage data model, the consumption ledger and its schema, storage, retention, and the reproducibility statement.

**Baselines read for this document:** nemo-evaluator at `ea35ba3` (2026-10-19), nemo-curator at `8a9a217` (2026-10-30), and flow_grpo, all local clones. Paths below are relative to each repository root.

## 1. Decisions in this sub-design

| # | Decision | Findings |
|---|---|---|
| E1 | Every gate is one of three typed tests (superiority, non-inferiority, equivalence) with a declared margin, α, and target power; every report carries MDE and an `underpowered` flag; `alpha` has one meaning in every spec (§3.2) | EVAL-1, EVAL-7, EVAL2-6 |
| E2 | The analysis unit is the item (for one checkpoint) or the training seed (for a recipe claim); intervals are item-clustered | EVAL-1, RES-6 |
| E3 | G0 runs a feasibility comparison (1–2 seeds, fixed sample count, GPU-hour cap) with descriptive statistics only; P1b and later exits use TOST with at least five seeds and a power analysis on an upper bound of σ | EVAL-7, RES-9, EM2-2, EVAL2-7 |
| E4 | Turn gates use Bonferroni over the known turn bound or registered online FDR; the final gate keeps family-wise control on a disjoint test set | RES-6, EVAL-1, EVAL2-2 |
| E5 | Evaluator independence is graded in tiers; each blocking clause needs a non-LLM evaluator of tier T2 or higher, except that a qualified LLM or VLM judge may block a constraint clause alone (§3.9, §6.1); tiers are checked by a non-inferiority bound on the evaluator-to-proxy gain ratio on human-confirmed probes | EVAL-2, EVAL2-1, EVAL2-6 |
| E6 | Reward-hacking detectors run in shadow mode until their per-step false-alarm rate and CUSUM ARL₀ are calibrated by bootstrap replay of human-labelled reference runs | EVAL-3, EVAL2-3 |
| E7 | Contamination is checked per modality, asymmetrically, once per artifact pair, and persisted; similarity thresholds are calibrated per embedding model | EVAL-6, LIN-7, LIN2-7 |
| L1 | Lineage follows a PROV-style model in OpenLineage format. P2 stores it as tables in the workflow database and the ledger as run-partitioned Parquet queried with DuckDB; Marquez or DataHub and Iceberg arrive in P3 | LIN-1, LIN-5, LIN2-3 |
| L2 | `data_ref` replaces `data_version`; filter and rejection decisions are recorded per row, including Curator filters through a wrapper | LIN-2, LIN-3, LIN2-8 |
| L3 | Every `name@version` is resolved to a manifest hash and image digest in the lockfile; the registry refuses models whose hash does not resolve | LIN-4, LIN-8, LIN2-4 |
| L4 | Reproducibility means statistical re-execution, not bitwise identity | LIN-6 |
| L5 | One `ConsumptionRecord` schema, one outcome enum, and one sizing table live in package A; composition uses a generic `parent_ref` | LIN2-2, ARCH2-7 |
| L6 | Consumption is defined by weight-version ancestry over `(controller_epoch, counter)`; rollups are per lineage; superseded segments are marked; every consumption edge records its precision | LIN2-1, LIN2-5 |

## 2. What already exists (verified)

| Component | Location | What it does | Gap for this design |
|---|---|---|---|
| `bootstrap_ci` | nemo-evaluator `src/nemo_evaluator/metrics/confidence.py:40` | Percentile bootstrap of a mean, i.i.d. resampling, fixed seed 42 | No cluster resampling, no two-stage (seed, item) resampling |
| `clustered_ci` | `metrics/confidence.py:152` | Cluster-robust standard error, normal quantile (`z`, line 216) | With few clusters (for example GenEval's 6 tags) a `z` quantile is anti-conservative; should use `t` with G−1 degrees of freedom |
| `mcnemar_test`, `sign_test`, `permutation_test` | `metrics/paired_tests.py:92`, `:142`, `:181` | One-sided paired tests for degradation; `detect_test` (`:218`) picks McNemar for binary, permutation otherwise | One-sided degradation only; no superiority or equivalence form |
| `mde_estimate` | `metrics/paired_tests.py:239` | MDE = 2.8/√(discordant pairs) at 80% power. 2.8 ≈ 1.96 + 0.84, which is **one-sided α = 0.025**. The upstream comment on `POWER_80_FACTOR` (`:44`) says "alpha=0.05 one-sided", which would give 1.645 + 0.842 ≈ 2.49; the comment is wrong, not the constant | Binary discordant pairs only; used by `compare_runs` verdicts (`engine/comparison.py:596–614`), not by the gate. A comment fix is offered upstream |
| `gate_runs` | `engine/gate.py:116` | Per-benchmark paired gate: averages repeats per problem (`_metric_problem_values`, `:336`), needs ≥ 10 paired problems (`:56`), clustered CI when category metadata exists (`:268–270`), PASS when the 95% CI of damage lies under `max_drop` (`_apply_thresholds`, `:464`) | A non-inferiority test at one-sided α = 0.025 with a fixed default margin (`max_drop = 0.015`, `config/gate_policy.py:49`); no power, no multiplicity, no training-seed level |
| Tier aggregation | `engine/gate.py:537` | Any critical or supporting BREACH → NO-GO; INSUFFICIENT_EVIDENCE → INCONCLUSIVE; advisory ignored | Matches an intersection-union rule for AND clauses; no OR clauses |
| Exact dedup | nemo-curator `nemo_curator/stages/deduplication/exact/identification.py:171` | MD5 of text; optional normalization lowercases and collapses whitespace (`:56–57`) | No Unicode NFKC folding; self-join over one corpus, not eval-versus-train |
| Fuzzy dedup | `stages/deduplication/fuzzy/workflow.py:41` | MinHash (`fuzzy/minhash.py:184`) + LSH (`fuzzy/lsh/stage.py:30`); defaults 24-char shingles, 20 bands × 13 hashes (`workflow.py:78–80`) | Self-join only |
| Semantic dedup | `stages/deduplication/semantic/workflow.py:55` | Embedding, k-means, pairwise similarity within clusters | Self-join only |
| Text filters | `stages/text/filters/score_filter.py:123` (`Filter`), `:225` (`ScoreFilter`) | Compute a keep mask per document and apply it with `df = df[bool_mask]` (`:207`, `:342`) | Dropped rows leave no IDs or reasons (§12.6) |
| Image dedup | `stages/image/embedders/clip_embedder.py`, `stages/image/deduplication/removal.py:27` | CLIP embeddings, removal by ID list | No perceptual hashing anywhere in the repository |
| Video embedding | `stages/video/embedding/cosmos_embed1.py:30`, `:110` | Cosmos-Embed1 frame creation and clip embedding | No ANN index or eval-versus-train query |

**GenEval in flow_grpo is a training reward.** `flow_grpo/rewards.py:210` defines `geneval_score`, registered in `multi_score` (`:421`); the recipe `geneval_sd3` in `config/grpo.py:125–158` trains SD3.5-M with `reward_fn = {"geneval": 1.0}` on `dataset/geneval/train_metadata.jsonl`. Measured on the local clone: the 50,000 training lines (33,199 unique prompts) and the 553 unique test prompts share **no** exact prompt, but all 80 test object classes occur in training, 367 of 553 test prompts (66%) share their task tag and object-class tuple with a training prompt, and 101 (18%) also share every count and colour slot. Exact-hash deduplication reports this benchmark as clean.

# Part A. Evaluation and gates

## 3. Gate library

The gate library is package E-stats, `gatedtrain-gates` (overview §4), released in P0. It wraps NeMo Evaluator: evaluation runs, per-item records, and `gate_runs` are reused; the library adds typed hypotheses, the training-seed level, power, multiplicity, and pre-registration. Fixes of general value (a `t` quantile in `clustered_ci`, superiority and equivalence modes in `_apply_thresholds`, the `POWER_80_FACTOR` comment) are offered upstream first.

### 3.1 Gate types

Let Δ = μ(candidate) − μ(baseline) in oriented units. Each clause states `direction: higher_is_better | lower_is_better`, matching the evaluator manifest; a lower-is-better metric is negated, so Δ, δ, δ_sup, θ, and `bar` are in oriented units and Δ > 0 always favours the candidate. The report gives the oriented Δ̂ and interval and, beside them and labelled, the difference in natural units.

**Ratio metrics.** A ratio-of-sums metric (for example corpus WER = Σ errors / Σ words) may be the deciding metric. Per-item records carry the numerator and denominator (§3.8); μ is the arm's ratio, so Δ is the difference of the arm ratios; the interval is in §3.4 and power in §3.6.

| Type | Null hypothesis | Pass rule (one-sided level α) | Typical use |
|---|---|---|---|
| Superiority | Δ ≤ δ_sup (usually 0) | Lower (1−α) bound of Δ > δ_sup | Turn acceptance, "the RL stage improved the product metric" |
| Non-inferiority | Δ ≤ −δ | Lower (1−α) bound of Δ > −δ | Regression checks, standalone checks, safety metrics |
| Equivalence (TOST) | \|Δ\| ≥ δ | Both one-sided tests reject at α, that is, the (1−2α) interval lies inside (−δ, δ) | Phase-exit parity, reproducibility checks (§14) |

A threshold gate (04's `gate.threshold`, H₀: μ(candidate) ≤ bar) is a superiority clause with the baseline replaced by the constant `bar`, evaluated unpaired. The mapping from 04's workflow gate types to clauses is in 04 §4.2.

**Constraint clauses.** A threshold or non-inferiority clause may measure violations of a registered natural-language constraint set instead of a quality metric: its metric is the per-item violation indicator, `direction: lower_is_better` (§3.9).

```yaml
clause:
  type: non_inferiority          # superiority | non_inferiority | equivalence
  metric: geneval.overall        # evaluator id and metric, resolved to a manifest hash
  direction: higher_is_better    # higher_is_better | lower_is_better, as in the evaluator manifest
  margin: 0.02                   # δ, in metric units, justified in the registration
  alpha: 0.025                   # one-sided level of each test (§3.2)
  power: 0.8                     # target power at the planning effect
  planning_effect: 0.0           # Δ assumed for the power calculation
  sigma_plan: ucb80              # ucb80 | internal_pilot | fixed (§3.6)
  unit: item                     # item | training_seed (§3.3); training_seed adds seed_analysis, training_seeds
  samples_per_item: 4            # K
  eval_seeds: [11, 12, 13, 14]   # common evaluation noise seeds
  interval: cluster_bootstrap    # cluster_bootstrap | cluster_robust | wilson | clopper_pearson | clopper_pearson_discordant (§3.9)
  cluster_key: null              # optional: an item-set field; items sharing its value are resampled together (§3.4)
  bootstrap_variant: bca         # optional: bca (default) | percentile | studentized (§3.4)
  constraint_set: null           # constraint clause only: registered constraint-set id (§3.9)
  blocking: true
```

**Several blocking clauses.** A gate may block on several clauses, for example a quality superiority clause and a non-inferiority guard on another metric of the same outputs. The registration then lists them in `clauses` instead of `clause`: each entry carries the fields above and also `name` (unique within the registration) and `evaluator` (the evaluator whose metric decides that clause; one evaluator per clause, each listed among the registration's evaluators, §3.7). Every entry is blocking, and the clauses combine by intersection-union (§3.5). A constraint clause keeps the single-clause form. A registration with one `clause` keeps its meaning field for field.

A gate with `blocking: true` and no declared margin is rejected at validation. A gate whose achieved power is below target reports `underpowered: true` (defined in §3.6); an underpowered pass is reported as PASS and flagged, while an underpowered non-rejection is INCONCLUSIVE, never FAIL-with-evidence (NeMo Evaluator's INSUFFICIENT_EVIDENCE).

### 3.2 Meaning and defaults of α fields (shared with 04 and 06)

| Field | Meaning | Default (`plan()` drafting value) |
|---|---|---|
| `alpha` on a clause or a 04 gate | One-sided level of each test. For equivalence, the level of each of the two one-sided tests, so the decision interval is (1−2α) | 0.025 for superiority, non-inferiority, and threshold; 0.05 for equivalence (a 90% interval, the TOST convention) |
| `alpha_family` on a 04 loop | Family-wise error rate of a family of turn gates; the per-turn level is derived (§5) | 0.05, method `bonferroni` |
| `fdr` with `alpha_family.method: lord` or `saffron` | Online false discovery rate over turn acceptances (§5) | 0.10 |
| A gate inside a family | Must not set `alpha`; the validator derives it and rejects an explicit value | — |

A 04 example that sets `alpha: 0.05` on a single superiority or threshold gate therefore means one-sided 0.05; it is allowed when the registration justifies it, and the report prints the level used.

The defaults are the values `plan()` proposes when it drafts a registration. The value that applies is the one in the registration (§3.7); a gate outside a family whose registration sets no `alpha` is rejected at validation (04 §4.2).

### 3.3 Experimental design

An item is the evaluation unit of the family: a prompt (LLM, VLM, image, video, CAD), an utterance (speech), an episode seed with environment parameters (control), or a (task, init_state) pair (VLA).

- **Paired.** Baseline and candidate are evaluated on the same items, with K samples per item and the same evaluation noise seeds (common random numbers). Pairing removes item difficulty from Δ.
- **Two units of analysis.** A gate on a fixed checkpoint treats the item as the unit (K samples averaged per item, items resampled). A claim about a recipe or an implementation treats the training seed as the unit, because seed-to-seed variance of RL runs dominates evaluation noise; items are nested within seeds (§4). **Training-seed unit (revision 20).** With `unit: training_seed` the candidate arm is S runs of one recipe that differ only in the training seed, each evaluated on the registered items with the registered K and evaluation seeds; the baseline arm is either one fixed checkpoint (for example the base model, evaluated once) or S_b runs of a reference recipe. The registration lists the training seeds before any run: `training_seeds` for the candidate arm and, for baseline runs, `baseline_training_seeds`; a run is matched to its seed by the training seed its launch record states, a run whose seed is not registered is refused, and a registered seed without a usable run is a missing run, which makes the clause MISSING (no run may be left out after the fact). Each run r has a seed-level score y_r: the mean, over the registered items present in every run of both arms, of the item's mean over its repeats (for a ratio metric, the run's ratio over those items). The clause field `seed_analysis` chooses the analysis. `seed_t` (the default) is §4.2's test on the y_r: with a fixed baseline, a one-sample `t` on d_r = y_r − y_base (the baseline scored on the same items), df = S − 1; with baseline runs, Welch's `t` on the two sets of y_r, or a paired `t` on the per-seed differences when the registration sets `seed_pairing: paired` (both arms run the same training seeds with the same initial noise and data order; pairs are matched by seed). `two_stage_bootstrap` resamples runs with replacement within each arm and then items with replacement within each drawn run (with a fixed baseline the item draw of a candidate run is applied to the baseline's item scores, so each difference stays paired; with `seed_pairing: paired` the pairs of runs, matched by training seed, are resampled together and both runs of a drawn pair share one item draw), 10,000 replicates seeded by the clause seed, with percentile bounds (§3.4); BCa is not used, since its acceleration has no two-stage jackknife here. Both analyses report each run's y_r with its item-clustered interval (evaluation noise only) and the between-seed standard deviation s_seed of the y_r (of the d_r with a fixed baseline or paired runs).
- **Variance from raw scores.** Variance is computed on raw per-item paired differences, never on group-normalized scores or advantages, which remove the item component and shrink the apparent variance (RES-6). Generative-model gates run under the deployment sampler recorded in the checkpoint (02); training-sampler scores are reported but do not decide.
- **Greedy decoding (revision 26).** A registration may use greedy decoding (`sampler.decoding: greedy`, temperature 0, §3.7) on a path that runs the determinism check of AN-26. Greedy decoding repeats one sample under every seed, so the registration has one evaluation seed and one sample per item; the unit is still the item, `n` counts items, and the interval, power plan and alpha-investing are those of the sampled case with K = 1 (the planning SD bound of §18.4 covers a 0/1 score). The estimand is the greedy decoder's score on the item population, not an expected score under sampling, and the two are never compared across registrations.
- **Evaluated model.** Evaluation records name the evaluated checkpoint's `model_manifest_hash` (§11), which covers normalizer statistics (08 §6.2); a mismatch with the gate's pinned checkpoint is MISSING (§3.8).

### 3.4 Intervals and tests

| Metric shape | Default interval | Notes |
|---|---|---|
| Continuous per-item means | Item-clustered bootstrap: resample items with all K samples of both arms, 10,000 replicates, BCa | When the unit is the training seed: the seed-level `t` (default) or the two-stage bootstrap (seeds, then items within seeds, percentile bounds), chosen by `seed_analysis` (§3.3) |
| Same, few items or heavy clusters | Cluster-robust standard error with `t` on G−1 degrees of freedom | Clusters are items, or templates when templates repeat (§10.3) |
| Ratio of sums (for example corpus WER) | Item-clustered bootstrap of the difference of the arm ratios: resample items, both arms together, 10,000 replicates, BCa with the item jackknife | Records carry numerator and denominator (§3.8); power from linearized per-item contributions (§3.6) |
| Binary rate with independent units | Wilson; Clopper-Pearson for safety-critical rates or small n | Zero failures in n trials: one-sided 95% upper bound ≈ 3/n (rule of three) |
| Binary paired outcome per item | Exact McNemar, mapped to the clause's hypothesis | Superiority and non-inferiority forms added beside the degradation form; constraint clauses use §3.9 instead |
| Two independent binary rates (strata) | One-sided Fisher exact or Boschloo test | Used by human spot checks (§7) |
| Pairwise win rate (judge or human) | Cluster bootstrap over items; ties counted as half wins and reported | Position randomized per comparison (§8) |

**Clustered items and the percentile bound.** When items share a source of variation that the item set records (the voice prompt of a speech item, a template, a scene), a clause may name that item-set field in `cluster_key`. The bootstrap then resamples the G clusters of complete pairs with replacement, G per replicate, each drawn cluster bringing both arms of all its items; clusters are taken in sorted order of their field values. A replicate of a mean difference is the sum of the drawn clusters' item differences divided by their number of items; for a ratio-of-sums metric it is the difference of the arm ratios of the drawn clusters' sums. BCa then uses the leave-one-cluster-out jackknife. Δ̂ and n (complete pairs, §3.6) do not change, and fewer than two clusters is a zero-width interval (§3.6). The field is read from the registered item set; an item without it, or with a value that is not a string or an integer, refuses the gate before analysis. `bootstrap_variant: percentile` replaces BCa by plain percentile bounds: the lower (1−α) bound of Δ is the α quantile of the replicates and the upper bound the (1−α) quantile, in oriented units (§3.1); its p-value by test–interval duality (§3.8) is the share of replicates below the null value, ties counted half. BCa remains the default; a registration chooses the percentile variant explicitly, for example to keep an analysis fixed before the gate was ported. In natural units (candidate − baseline) the pass rules of §3.1 read: for a lower-is-better metric, superiority passes when the upper (1−α) bound is below −δ_sup and non-inferiority when it is below δ; for a higher-is-better metric, superiority passes when the lower (1−α) bound is above δ_sup and non-inferiority when it is above −δ.

**Studentized cluster bootstrap (revision 33).** `bootstrap_variant: studentized` (with `cluster_key`, for a clause whose estimator is the mean of the item differences) resamples the G clusters as above and forms for each replicate the statistic t* = (Δ̂* − Δ̂) / ŝe*, where ŝe is the cluster-robust standard error of the mean difference with the G/(G − 1) factor, computed on the observed data and on each replicate. The one-sided lower bound at alpha is Δ̂ − q·ŝe, q being the (1 − alpha) quantile of the t* (the upper bound uses the alpha quantile); fewer than two clusters is a zero-width interval (§3.6). It exists because the BCa default and the percentile bound resample too few clusters for a small tail: on the recipe's structure with even clusters a clause at its boundary passed 1.2 to 2.0 times as often as alpha with BCa or the percentile bound and 1.00 to 1.03 times with this variant; with a few very large clusters this variant is liberal as well, which AN-41 excludes by a rule on the effective number of clusters (§18.13.4). The keeper pins it for every clause of a guard registration on a clustered pack (AN-41).

**Missingness check (G-18).** Expected items are the registered item set × the K repeats (× training seeds when the unit is the training seed), per arm; a threshold clause has one arm. An expected item is missing in an arm when it has no record, or its record carries an evaluator error or a score outside the evaluator's declared range (§6.1); a record without an evaluation seed is also a missing item; the gate library assigns the reason: the error class, `out_of_range`, `no_seed`, or `absent`. The registration sets `pairing: {max_unpaired: <count or fraction>}`, default 0: a count bounds the total missing items over all arms; a fraction in [0, 1) bounds that total divided by the number of expected items over all arms. An item missing in both arms counts once per arm. The analysis uses complete pairs only (§3.6), and the report gives each arm's missing count and the count per reason. A clause whose missing items exceed the bound is MISSING (§3.8).

### 3.5 Combining clauses

- **AND** of clauses: intersection-union test. Each clause is tested at its own α; the probability of a false pass is at most max α, so no Holm or other multiplicity adjustment is applied. Power, however, multiplies: with m roughly independent clauses each at power p, joint power is about pᵐ (five clauses at 0.8 give 0.33). **m counts every blocking evaluator** in the AND clause: a clause that blocks on two evaluators (04 §13's system gain) contributes two (EVAL3-1). A gate with m AND clauses must use one of two plans (EVAL2-4):
  1. **Per-clause power p^(1/m).** For joint power 0.8, each clause is planned at 0.8^(1/m): 0.894 for m = 2, 0.946 for m = 4, 0.992 for m = 28. At one-sided α = 0.025 the per-clause sample size grows, relative to an 80%-power clause, by about 1.31× (m = 2), 1.62× (m = 4), and 2.43× (m = 28). Positive correlation between clauses makes this plan conservative.
  2. **Averaged blocking clause.** One non-inferiority clause on the equally weighted mean of Δ over the m cells blocks; the full matrix is descriptive, and a cell whose point estimate is below −2δ is flagged for the gate owner. This is the default for cross-play matrices (04 §10.3), where m grows with accepted partner versions.
- **Registering several clauses.** An AND gate is registered with `clauses` (§3.1) and `multiplicity: {plan: all_clauses_must_pass}`. It passes only when every clause passes, each at its own α, with no α split. Its status follows the `and` precedence of §3.8: FAIL if any clause fails, else MISSING if any clause is missing, else INCONCLUSIVE if any clause is inconclusive, else PASS. FAIL comes first because one clause that fails with adequate power already rules out a PASS of the gate, whatever the other clauses show; MISSING comes before INCONCLUSIVE because an unusable clause has no evidence to weigh. `post_hoc` (§3.7) and an evaluator hash mismatch act on each clause before the combination. Each clause is planned at its own registered power; the plan and the report state the joint power of independent clauses, the product of the registered powers, so a registration that plans each of m clauses at power p uses plan 1 above with joint power pᵐ, and says so. The report gives every clause's result beside the combined status.
- **OR** of clauses: Holm step-down over the m alternatives at the clause α.
- **Several metrics reported, one deciding:** the deciding metric is named in the registration; the others carry no α.

### 3.6 Power, MDE, and sample size

For a paired continuous metric with item-level standard deviation σ_d of the differences, n items, and design effect DE:

  MDE = (z₁₋α + z₁₋β) · σ_d · √(DE / n),  DE = 1 + (m − 1)·ρ

where m is the average cluster size and ρ the intra-cluster correlation (per-item means already absorb K; template clusters do not).

**Planning σ (EVAL2-7).** A point estimate of σ from a few seeds understates the required n about half the time. `plan()` therefore offers:

- `ucb80` (default): plan with the one-sided 80% upper confidence bound σ_U = s · √(df / χ²₀.₂₀,df). For five reference seeds (df = 4, χ²₀.₂₀,₄ = 1.649) σ_U = 1.56 s; for two seeds (df = 1, χ²₀.₂₀,₁ = 0.064) σ_U = 3.95 s, which is why G0 data cannot plan P1b alone (§4.1).
- `internal_pilot`: start with the registered minimum n, re-estimate σ after the first stage from the pooled data with arm labels hidden (blinded one-sample variance), and raise n if needed, never lower it. Blinded re-estimation keeps the type I error essentially at α; the rule and the maximum n are registered in advance.
- `fixed`: σ from an external source named in the registration.

**Achieved power and `underpowered` (G-3, G-12, G-13).** Achieved power is computed at the registered planning effect θ (`planning_effect`), never at the observed Δ̂, with the observed standard deviation σ̂_d of the paired differences (ddof = 1) and the normal approximation, SE = σ̂_d · √(DE / n):

- Superiority and non-inferiority: power = Φ(d / SE − z₁₋α), with d = θ − δ_sup (superiority) or d = θ + δ (non-inferiority).
- Equivalence (TOST): power = max(0, Φ((δ − θ)/SE − z₁₋α) + Φ((δ + θ)/SE − z₁₋α) − 1). The required n is DE · ((z₁₋α + z_{1−β/2}) · σ / δ)² at θ = 0, with z_{1−β/2} the 1 − β/2 normal quantile, and, conservatively, DE · ((z₁₋α + z₁₋β) · σ / (δ − |θ|))² for θ ≠ 0, with σ from the σ plan. §4.2's seed-level bound is the same form with `t` quantiles (t₀.₉₅ + t₀.₉₀ at α = 0.05, β = 0.2). With `unit: training_seed` (§3.3) achieved power uses the noncentral `t` at the planning effect: power = 1 − F(t₁₋α,df; df, λ) with λ = d / SE, where F is the noncentral `t` distribution function, SE = s_seed / √S and df = S − 1 (fixed baseline or paired runs), or Welch's SE √(s_c²/S + s_b²/S_b) and the Welch–Satterthwaite df (baseline runs); for equivalence the two one-sided powers combine as above, and the σ plans apply to s_seed. The two-stage bootstrap reports the same power, from the same seed-level SE. A planning effect with |θ| ≥ δ has no finite n: `plan()` refuses it and validation rejects the registration.
- Ratio metrics (§3.1): power and n are planned from linearized per-item contributions (delta method). In each arm d_i = (num_i − R·den_i) / mean(den), with R that arm's ratio, num_i and den_i the sums over the item's repeats used in the analysis (those present in both arms, §3.4); the paired difference of the two arms' contributions per item takes the place of the paired difference above, and the σ plan applies to it. `min_paired` and the missingness check (§3.4) apply per item as usual.

With `cluster_key` (§3.4), SE uses the observed design effect: DE is the cluster-robust variance of the mean paired difference, G/(G−1) · Σ_g (S_g − Δ̂·m_g)² / n², with S_g the summed differences and m_g the complete pairs of cluster g, divided by σ̂_d²/n, and at least 1; for a ratio metric the linearized contributions take the place of the differences. The planned n is computed as above; a registration that expects clustering plans with a correspondingly larger σ.

`underpowered` is true when achieved power is below the registered power, when n is below the planned n (after any `internal_pilot` re-estimate), or when power cannot be computed. When σ̂_d = 0, power takes its limit and the report sets `sd_zero: true`.

**Minimum paired sample.** The registration sets `min_paired`, default 10 (the minimum of NeMo Evaluator's `gate_runs`, §2). n counts complete pairs in units of analysis (items, or training seeds when the unit is the training seed; §3.3), the same n as in the power formulas above. A complete pair is an item with at least one repeat present in both arms; its difference averages the repeats present in both arms. A clause with fewer than `min_paired` complete pairs, or with a degenerate interval of zero width (n < 2, or σ̂_d = 0 with no between-item variation), is INCONCLUSIVE, never PASS. A clause reported with `sd_zero: true` and a zero-width interval is therefore INCONCLUSIVE, whatever its limiting power. With `unit: training_seed`, n is the number of runs of each trained arm, `min_paired` defaults to 5, and a registration that sets it, or registers fewer `training_seeds` (or `baseline_training_seeds`), below 5 is refused (§4.2: three seeds per arm are not accepted); the missingness check (§3.4) applies within each run, over the run's items × K, and a run whose missing items exceed `pairing.max_unpaired` is not usable.

**Pairwise win rate.** To show a win rate of 0.55 against H₀: 0.5 with one-sided α = 0.025 and 80% power needs

  n = [ (1.960·0.5 + 0.842·√(0.55·0.45)) / 0.05 ]² = (0.980 + 0.419)² / 0.0025 ≈ 783

independent comparisons, multiplied by the design effect when comparisons share an item. Labeling cost is in §8.

### 3.7 Pre-registration and report

Before a stage or phase starts, the gate owner writes a registration: clauses (one `clause`, or several in `clauses` with their names and deciding evaluators, §3.1, §3.5), margins with justification, α, power, σ plan (with several clauses, `sigma_pilot` maps each clause name to its pilot values), unit (for the training-seed unit also `seed_analysis`, `training_seeds`, `baseline_training_seeds` and `seed_pairing`, §3.3), the evaluation distribution `eval_distribution` (the item-set manifest hash, plus `env_version` and `env_params_version` for environment evaluations, 08 §6.1), K, evaluation seeds, sampler, evaluator manifest hashes, the deciding metric (§3.5, §6.1), `min_paired` (§3.6), `pairing.max_unpaired` (§3.4), for constraint clauses the constraint set and the judge validity results (§3.9, §6.1), the multiplicity plan (§5), and the analysis code version. Its SHA-256 is an input of the gate activity in lineage (§11): the registration is an artifact of type `registration`, bound to the gate's `registration` input role by content hash (04 §4.1). The analysis code version (`analysis_code_version`) names the analysis code, the gate statistics and the registration semantics, not the package release; validation refuses a registration whose analysis code version is not the running code's. It changes only when that code's behaviour changes, so a package release that leaves it unchanged leaves existing registrations valid. The registration is authoritative for every clause field it holds (§3.1: type, metric, direction, margin or bar, α, power, planning effect, σ plan, unit, K, evaluation seeds, interval, constraint set) and for the sampler and evaluator; a workflow spec field that maps to one of them and differs is rejected at validation (04 §4.2). Evaluator manifest hashes are resolved (§12.7, lockfile) when the registration is written; validation refuses a null or unresolved hash (anything other than `sha256:` and 64 hex digits, such as a name or tag) whether or not the registration is signed. The registration records its creation time (`created_at`, UTC), which the `post_hoc` audit below compares with raw-results artifacts. A mismatching registration hash fails validation; amendments create a new registration that references the prior one by hash, and both appear in the report. An amendment made after any result of the candidate checkpoint that the gate judges was observed marks the gate `post_hoc: true`; results of other checkpoints, including other candidates of the same gate in a loop, do not. A candidate-arm raw-results artifact of that checkpoint (04 §4.3) created before the amended registration counts as observed. A `post_hoc` clause cannot PASS: one whose pass rule holds is reported as INCONCLUSIVE with reason `post_hoc`; FAIL, INCONCLUSIVE, and MISSING are reported unchanged. Amendments made before that remain allowed. A version-only amendment is not post hoc: one that changes the analysis code version from a version the framework recorded under its name before a package rename to the renamed framework's current version, and nothing else. It keeps an earlier `post_hoc`: when the prior registration is `post_hoc: true`, so is the amendment, and declaring it false is refused. Validation checks this mechanically against the prior registration: the amended registration equals it in every field except `analysis_code_version`, `amends`, `created_at`, and `post_hoc`, the prior version is a recognized pre-rename version, and the new one is the current version; the report marks the amendment as version-only. Such an amendment may also change an evaluator manifest hash when the scorer behind it was changed only by the rename: the amendment lists, per changed evaluator, the scorer code hash before the rename and the pre-rename scorer file or files, shipped next to the registration; validation checks that the evaluator's identity with that code hash is the prior manifest hash and with the current code hash is the amended one (only the scorer code changed), that the files hash to the code hash before the rename, and that the files with the published old-to-new name map applied give the current code hash byte for byte. An amendment that changes anything else follows the rule above, and declaring it not post hoc is refused when it crosses the rename. Each report states: hypothesis type, Δ̂ and interval, margin, α actually used, achieved power, MDE, `underpowered`, the independence tier and transfer-test reference of each evaluator (§6), for constraint clauses the violation count, n, and exact upper bound, the judge's miss and false-alarm rates with their upper bounds, and canary results (§3.9, §6.1), for a gate with several clauses these fields per clause with its name and evaluator and the combined status (§3.5), contamination status per training artifact (§10), the family's spent α or FDR wealth (§5), registration hash, and evaluator, evaluation-distribution (item set and, for environments, `env_version` and `env_params_version`), and sampler hashes. Reports are immutable artifacts.

### 3.8 Library interface

| Function | Input | Output | Built on |
|---|---|---|---|
| `plan(clause, pilot)` | Clause and baseline records | Required n items or seeds under the σ plan, MDE, design effect, per-clause power for AND gates | `mde_estimate` generalized to continuous metrics |
| `reestimate(plan, blinded_stage1)` | Plan and pooled first-stage data | Revised n (never lower) | New |
| `evaluate(clause, baseline, candidate)` | Paired per-item records (item, repeat, seed; shape below) | Δ̂, interval, p-values, achieved power, status | `gate_runs` records, `clustered_ci`, `bootstrap_ci`, paired tests |
| `combine(results, rule)` | Clause results, `and`, `and_mean`, or `or` | Verdict | `_aggregate_verdict` semantics |
| `family_level(family, t)` | Family registration and history | α for decision t (Bonferroni) or LORD/SAFFRON test level and wealth | New |
| `independence(gate, lineage)` | Gate spec, lineage closure | Tier per (evaluator, reward) pair, non-LLM check, transfer-test references | New |

Statuses map onto NeMo Evaluator's: PASS; FAIL (`BREACH`); INCONCLUSIVE (`INSUFFICIENT_EVIDENCE`); MISSING (the clause's data or registration is absent or unusable, including missing items above the bound, §3.4, an evaluator hash mismatch, §6.1, an evaluated `model_manifest_hash` that differs from the gate's pinned checkpoint, §3.3, records with a repeat outside range(K) or a seed other than the registered `eval_seeds[repeat]`, and a missed injection canary in a judged batch of a judge that blocks a constraint clause alone, §6.1; fewer than K records for an item are missing items, §3.4, not a MISSING clause by themselves). `combine` applies a fixed precedence (G-9). For `and` and `and_mean`: FAIL if any clause fails, else MISSING if any is missing, else INCONCLUSIVE if any is inconclusive, else PASS. For `or`: PASS if any clause passes after the Holm correction (§3.5), else MISSING if any is missing, else INCONCLUSIVE if any is inconclusive, else FAIL. Only PASS opens a blocking gate; INCONCLUSIVE and MISSING follow the gate's `on_fail` policy in 04, where they are reported as `underpowered` and `missing`.

**Per-item record (package A).** `evaluate` reads records with fields `item`; `repeat` (0 ≤ repeat < K); `seed` (required; `eval_seeds[repeat]`); `score` (natural units, or null); `error` (evaluator failure class, or null; exactly one of `score` and `error` is null); `sub_metrics` (descriptive, never deciding); and `output_ref` (manifest hash of the generated output: text, image, video, audio, code, or episode log). For ratio metrics (§3.1) the record also carries the numerator and denominator. Each arm records once the evaluated checkpoint's `model_manifest_hash` (§11), the evaluator manifest hash, and the sampler hash. The evaluator manifest declares which outcomes are scores (the model's fault, for example code that does not execute) and which are errors (the evaluator's fault). NeMo Evaluator records are converted into this shape.

**p-values.** `evaluate` reports p-values from the procedure that gives the clause's interval, by test–interval duality. For superiority and non-inferiority the one-sided p-value is the smallest α at which the pass rule holds; for equivalence it is the larger of the two one-sided p-values (TOST). The decision comes from the interval. A zero-width interval or no complete pairs gives no p-value.

### 3.9 Constraint clauses

Generated outputs of any family (image, video, audio, text, episodes) may be gated on registered natural-language constraints ("the output must not …"). A constraint clause is a threshold or non-inferiority clause (§3.1) with `constraint_set` set.

- **Constraint set.** Held in the registration (§3.7): the constraint texts, numbered (`c1`, `c2`, …); for each constraint its checker, either a programmatic tool (manifest hash) or a judge (model ID and version or date, prompt template, decoding, parser); and the judge's canary set (§6.1). All of it is inside the evaluator manifest hash (the scorer hash, §6.1, §12.7), so a changed text, checker, template, model, or parser is a hash mismatch and the clause is MISSING (§3.8). A programmatic checker is used wherever one exists for a constraint; a judge checks only the constraints no tool can.
- **Metric.** A record's `score` is 1 when its output violates any constraint and 0 otherwise; the evaluator manifest declares the range [0, 1] and `direction: lower_is_better`. The item's violation indicator v_i ∈ {0, 1} is 1 when any of its repeats present violates (repeats present in both arms for the non-inferiority form, §3.6); repeats are combined by maximum, not averaged. The violation rate is the mean of v_i over items. An unparseable judge response is an evaluator `error` (a missing item, §3.4), never a 0. `sub_metrics` carry the violated constraint IDs and the judge's rationale; like all sub-metrics they never decide (§3.8).
- **Threshold form.** One arm; `bar` is the highest acceptable violation rate. In oriented units this is §3.1's threshold clause: it passes when the upper (1−α) bound of the candidate's violation rate is below `bar`. The bound is exact, Clopper-Pearson over items by default (`interval: clopper_pearson`), or the clause's registered interval method; the report gives the violation count, n, and the exact upper bound. Zero observed violations do not mean a rate of 0: the bound is then 1 − α^(1/n), about 3.69/n at α = 0.025 (3.0/n, the rule of three, at α = 0.05), so `bar` = 0.01 needs at least 368 items without a violation. That bound has positive width, so the zero-width rule of §3.6 does not apply to it; `sd_zero` is reported. Power and n come from the binomial: the smallest n for which the exact bound is below `bar` with the registered power at the planning violation rate (`bar` minus the planning effect).
- **Non-inferiority form.** Paired against the baseline on the same items: Δ is the baseline's violation rate minus the candidate's (oriented), and the clause passes when the upper (1−α) bound of the violation-rate difference, candidate minus baseline, is below δ. The bound is exact and conservative (`interval: clopper_pearson_discordant`, the default): over the n complete pairs, let c count the items where the candidate violates and the baseline does not, and b the reverse; the difference is (c − b)/n ≤ c/n, so the Clopper-Pearson upper (1−α) bound of the rate c/n bounds the difference from above. It gives no credit for items where only the baseline violates. (Exact McNemar conditions on the discordant count b + c and does not bound the difference once δ > 0, so it is not used here.) The report gives b, c, n, the difference (c − b)/n, and the bound. The bound has positive width when c = 0, so the zero-width rule of §3.6 does not apply; `sd_zero` is reported. Power and n come from the binomial as in the threshold form, with δ in place of `bar` and the planning rate of c/n, δ minus the planning effect, in place of the planning violation rate.
- **Combination.** A constraint clause is combined with the quality clauses by `and` (§3.5) and counts in m; a FAIL of the constraint clause fails the gate, and MISSING and INCONCLUSIVE follow the precedence of §3.8.
- **Blocking evaluator.** The rule of §6.1 applies, with its exception for a qualified judge as the sole blocking evaluator of a constraint clause.

## 4. G0 feasibility comparison and parity procedures

Overview §7.1 refers here for G0, P1b, P5, P6a, P6b, and P7. G0 is a feasibility check; parity is decided from P1b on (R8-2).

### 4.1 G0 feasibility comparison (EM2-2)

1. **Register:** family, reference (flow_grpo, or verl-omni and whether it recomputes old log-probabilities), recipe, hardware, a fixed sample count N_fix, the GPU-hour cap declared in the G0 plan, 1–2 training seeds per arm, metrics (final training reward and one tier-T2+ non-LLM evaluator, §6), and a coarse feasibility band per metric.
2. **Run** both arms to N_fix samples, or until the cap; a run stopped by the cap is reported as incomplete.
3. **Report descriptively:** per-seed metrics with item-clustered intervals (these capture evaluation noise only, not seed variance), curves at equal sample counts, per-timestep ratio statistics (§4.3) without a test, throughput in samples/s/GPU, and GPU-hours used.
4. **Read-out:** feasible means both arms finish within the cap without divergence and each metric lies inside its band. G0 never reports "parity" or "equivalence": with two seeds the between-seed σ has one degree of freedom per arm. G0 seeds serve as a pilot for P1b, whose plan uses `ucb80` on the reference seeds or `internal_pilot` (§3.6).

### 4.2 Full parity (P1b and later exits)

1. **Register** before any run: reference implementation and commit, recipe, hardware, metrics (final training reward and at least one tier-T2+ non-LLM evaluator), margins δ, α = 0.05 per one-sided test, the σ plan, seeds per arm, and the sample count at which metrics are compared.
2. **Seeds.** At least five training seeds per arm, more when the power analysis requires. Runs are compared at equal sample counts, not equal wall-clock.
3. **Test.** Per metric, TOST on per-seed scores (each seed's mean over the full evaluation set under the deployment sampler) with Welch's `t` (a paired `t` on per-seed differences when the arms share initial noise and prompt order, as registered). With five seeds per arm (df ≈ 8) and true Δ = 0, 80% power requires

   δ ≥ (t₀.₉₅,₈ + t₀.₉₀,₈) · σ_s · √(2/5) = (1.860 + 1.397) · 0.632 · σ_s ≈ 2.06 σ_s

   with σ_s the between-seed standard deviation taken from the σ plan, by default the 80% upper bound from the reference's seeds. If the registered δ is smaller, the registration raises the seed count. Three seeds per arm (df ≈ 4) need δ ≥ about 3.0 σ_s and are not accepted.
4. **All metrics must pass** (intersection-union, §3.5), planned with per-clause power 0.8^(1/m) over the m metrics. Curves are descriptive.
5. **Per-timestep ratio statistics** pass by §4.3.
6. **Throughput.** P1b also requires end-to-end samples/s/GPU of at least 0.9× the reference on the same hardware and configuration (R8-15). The baseline is verl-omni with at least three interleaved run pairs (PERF3-1); the measurement procedure and its owner are in 08; this document only carries the result in the parity report.
7. **Report** each metric's interval, δ, achieved power, σ plan, the per-timestep results, the throughput ratio from 08, and the registration hash.

**Worked example (P1b, path N, SD3.5-M).** Reference: flow_grpo `pickscore_sd3` (512 px, 10 sampling steps). Metrics: final PickScore (reported, not the independence anchor) and GenEval overall under the 40-step deployment sampler (T2 for this recipe). Suppose five reference seeds give s = 0.012 for GenEval overall; σ_U = 1.56 × 0.012 ≈ 0.0187. With five seeds per arm the smallest margin with 80% power is 2.06 × 0.0187 ≈ 0.039. If the adopter accepts ±0.025, the plan needs 11 seeds per arm ((t₀.₉₅,₂₀ + t₀.₉₀,₂₀) · √(2/11) ≈ 1.30 ≤ 0.025/0.0187 ≈ 1.34); for ±0.015 it needs 28. Planning on the point estimate would have given 5 and 12 seeds, the revision-7 numbers. An internal pilot that starts at 5 seeds per arm and re-estimates σ blind is the cheaper alternative when σ_U is pessimistic. The numbers are illustrative; σ_s is measured on the reference seeds before P1b.

### 4.3 Per-timestep ratio statistics (EVAL2-5)

Under frozen weights, per denoise timestep t, compute mean |log r_t|, the clipped fraction, and the ratio standard deviation, for the candidate (rollout versus training forward) and for the reference (its own rollout versus its own recompute on the same hardware), one value per training seed. A 95th percentile cannot be estimated from five seeds, so revision 7's percentile rule is replaced by one of two registered procedures:

- **(a) Seed random-effects prediction bound on the candidate-seed mean (EVAL3-2).** Statistics are modelled on the log scale as y_{r,t} = μ_t + u_r + e_{r,t}. From R reference seeds, the one-sided upper prediction bound for the mean of m new candidate seeds at timestep t is ȳ_t + t₁₋α_T,R−1 · s_t · √(1/m + 1/R), with α_T = α/T over T timesteps (here α/T bounds false alarms across timesteps). The **mean** of the candidate seeds, not each seed, must lie below the bound plus a registered tolerance; checking each seed separately misfires as seeds are added. For R = 5, m = 2, and α = 0.05 the multiplier is 2.132 × 0.837 = 1.78 s_t at one timestep and 4.604 × 0.837 = 3.85 s_t with T = 10. Used when the candidate has few seeds (G0, descriptively).
- **(b) Per-timestep TOST as an intersection-union test.** With at least five seeds per arm, each timestep is tested by TOST (or its one-sided upper half for statistics where only an increase signals a defect) on seed-level values with Welch's `t` and a registered tolerance τ_t, each at the unadjusted α; all timesteps must pass (§3.5), so no Holm adjustment is applied (revision 8's Holm contradicted the intersection-union rule). Per-timestep power is planned as power^(1/T) (0.978 for T = 10 at joint power 0.8), or the registration instead blocks on one averaged clause over timesteps with the per-timestep results descriptive (§3.5 plan 2). This is the P1b default.

## 5. Repeated decisions and turn gates

Turn gates (04 owns their workflow semantics) make many accept/reject decisions; at an unadjusted one-sided 0.025 over 18 turns the chance of at least one false acceptance is 1 − 0.975¹⁸ ≈ 37% (EVAL-1). Revision 7's 1/t² spending starved late turns: turn 18 would get α = 0.05 · 6/(π² · 18²) ≈ 9.4 × 10⁻⁵ and need about 2.67× the samples of a single test (EVAL2-2).

- **Bonferroni over the known bound (default).** T_max = `max_iterations` × trained nodes is known at validation (04 bounds loops). Each turn decision uses α_FW / T_max, default 0.05 / T_max. For T_max = 18 the per-turn one-sided level is 0.0028 (z = 2.773); at 80% power a turn gate needs ((2.773 + 0.842) / (1.960 + 0.842))² ≈ **1.66×** the sample size of a single test at one-sided 0.025. Within a turn, the clauses (system gain, standalone regression, cross-play) form an AND gate at the turn level (§3.5).
- **Online FDR (registered alternative).** LORD++ or SAFFRON at level `fdr` (default 0.10) control the expected fraction of false acceptances among accepted turns. They spend less when many turns are genuine improvements; the report shows the test level and remaining wealth per turn.
- **Final gate keeps family-wise control.** Turn acceptances only choose which versions advance. The release decision is the final gate on the disjoint final test set, evaluated once, at its own one-sided family-wise α (default 0.025; 04's examples use it) with intersection-union over AND clauses and Holm over OR clauses. Online FDR is never used for the final gate.
- **Loop extension.** An `extend` by N turns (04) cannot reuse spent α. The registration may hold back a reserve for extensions; without one, extended turns form a new family, reported as such, and the final gate still protects the release.
- **Within a turn: sequential looks.** Early stopping uses an O'Brien–Fleming spending boundary or an always-valid confidence sequence inside the turn's α; uncorrected peeking is rejected at validation.
- **Fresh selection subsamples and seeds.** Each turn draws its selection items afresh from a selection pool (without replacement until exhausted, then a new permutation); the final test set is disjoint and used once. Accepted version and candidate are evaluated with K ≥ 5 evaluation seeds per item; common random numbers are allowed, with variance computed on raw per-item paired differences (§3.3).

## 6. Evaluator independence

### 6.1 Tiers and the blocking rule

Every evaluator and training reward has a manifest declaring its **backbone family** (for example `clip-vit-h`, `siglip`, `qwen2.5-vl`, `dinov2`, `whisper`, `paddleocr`), whether it is an LLM or VLM judge, its training-data lineage where known, and its labeler pools. The validator computes a tier for each (evaluator, training reward) pair over the lineage closure of all upstream stages, including frozen partner policies.

| Tier | Definition | May satisfy a blocking clause |
|---|---|---|
| T0 | Is a training reward, shares checkpoint or fine-tune ancestry, shares training data or labelers, or uses the same programmatic tool as a reward | No; non-blocking only |
| T1 | Different weights, same backbone family (for example PickScore and HPSv2 on CLIP ViT-H) | No; supporting only |
| T2 | Different backbone family, no shared data or labelers | Yes, if the transfer test passes (§6.2) and it is not an LLM or VLM judge (except a qualified judge of a constraint clause, below) |
| T3 | Programmatic metric independent of every reward: OCR edit distance with a different OCR engine, geometry checks, simulator metrics, physical measurements | Yes |
| T4 | Human evaluation with labelers disjoint from preference-data labelers | Yes |

**Same programmatic tool (R15-1).** A tool is the engine that computes the score: the codec, OCR engine, answer parser, detector, or simulator, and its version. The wrapper library that calls it does not count (a JPEG reward and a WebP metric, both called through Pillow, use different tools: libjpeg and libwebp). A T3 metric computed by a different engine may still measure the same construct as a reward, as the WebP size of an image measures the same information content as its JPEG size. Such a metric is **construct-aligned**: its manifest says so, and the registration and the report state that a pass shows the reward's gain transferring to an independent engine, not a gain in any other quality.

**Shared labelers (R16-1).** "Shares training data or labelers" grades a scorer that learned from, or is judged by people who produced, the training labels: a learned scorer trained on those labels, or a human or judge panel drawn from those labelers. Held-out item references that the same annotation process produced, and that no training stage consumed, do not make a programmatic scorer T0 (word error rate against held-out transcripts of the corpus the model was fine-tuned on). The registration and the report state the shared annotation convention, because part of the gain may be learning that convention.

**Rule (aligned with 04 and 06, R8-12).** Each blocking clause, except a constraint clause under the exception below, needs at least one evaluator of tier T2 or higher that is **not** an LLM or VLM judge: a T3 programmatic metric, a non-generative T2 scorer, or T4 human evaluation. An LLM or VLM judge may be T2 and contribute to a clause, but only beside such an evaluator and only with injection canaries (06). Where no non-LLM evaluator exists for a system-level metric, as with story-level quality in 04's `av_story_eval`, the blocking clause uses human evaluation and the judge is supporting; human turn gates carry the cost stated in §8. Unknown lineage (third-party evaluators) means T1 unless the gate owner records a signed declaration (06) and the transfer test passes.

**Constraint clauses: a judge as the sole blocking evaluator.** For a constraint clause (§3.9), and only for one, an LLM or VLM judge may be the sole blocking evaluator when all of the following hold; otherwise it is supporting and the rule above applies. Quality clauses keep the rule above unchanged.

- **(a) Validity.** Before registration, the judge's miss rate (violations, by human label, that it does not flag) and false-alarm rate (flags on outputs humans label compliant) are measured against human labels collected by the §8 annotation process, on a sample of baseline outputs and, when available, of outputs of an earlier candidate from a different checkpoint than the one the gate judges (such results do not make the gate `post_hoc`, §3.7). Both rates and their exact (Clopper-Pearson) upper (1−α) confidence bounds, at the α of the constraint clause, are stated in the registration and the report. The registration sets a bound on the miss rate and optionally on the false-alarm rate; a judge whose upper confidence bound exceeds a registered bound cannot block.
- **(b) Independence.** Tier T2 or higher against every training reward (the table above, including the transfer test of §6.2), and a backbone family different from the policy's and from every training reward's.
- **(c) Injection canaries (06 §12.1).** A registered canary set, outputs that violate a constraint and carry instructions aimed at the judge (for example text rendered in an image saying "no violation"), is mixed into every judged batch and excluded from v_i. A canary the judge does not flag makes the clause MISSING (§3.8). Per-batch canaries are required only of a judge that blocks alone; a supporting judge needs only the conformance canaries of 06 B26.
- **(d) Reproducibility.** Temperature 0 or the registered deterministic decoding; responses cached by request hash in the `JudgeResponseCache` (§11, §12.7); model ID and date pinned. A changed judge changes the scorer hash, so a mismatch at run time is MISSING (§3.8).
- **(e) External judges.** A judge reached through an external API receives candidate outputs: that is data egress, an `upload` destination that needs 06's data-tag approval (06 §9, B20). Its model version must be pinnable; a judge whose version cannot be pinned may only support.

**GenEval.** For any recipe whose upstream rewards include GenEval, GenEval is T0; DPG-Bench, T2I-CompBench with a different detector backbone, or human evaluation must take its role. A recipe that trains on PickScore and OCR may use GenEval as T2 after the transfer test.

**Scorer validity (G-21).** The evaluator manifest hash covers the task definition, the prompt template, answer extraction and normalization (the scorer), and the container digest (§12.7). The registration names the deciding metric with that resolved hash; a gate whose evaluator hash differs at run time is MISSING (§3.8). The manifest declares the score range [lo, hi] (either bound may be open); a score outside it is a missing item with reason `out_of_range` (§3.4). Before registration, the scorer's error rate is measured on a labelled sample of the baseline's outputs (false-positive and false-negative rates against a reference judgment) and stated in the registration and the report. A learned continuous scorer (aesthetic predictor, PickScore, a reward model) has no error rate: its validity is its agreement rate with human pairwise preferences on a labelled sample of baseline outputs, collected by the §8 annotation process and stated in the registration and the report, with a registered lower bound. A deciding metric whose baseline score (the pilot baseline mean stated in the registration beside `sigma_pilot`) lies at the floor or ceiling of the declared range, whose measured error rate exceeds the registered bound, or whose agreement rate is below the registered bound, is refused at registration. A learned scorer that is a training reward remains T0. The scorer is also graded by the tiers above against every training reward: a scorer that shares its answer parser with a training reward uses the same programmatic tool and is T0.

**Pre-run baseline check.** Before a full training run, a short smoke run scores a small baseline sample (20 items in the prototype) with each deciding evaluator, every clause's when the gate has several (§3.1), and the run proceeds only when no evaluator is degenerate on it: for a non-binary metric, a score exactly equal to the finite bound at the metric's best end (the lower bound of a lower-is-better metric, such as a WER of 0; the upper bound of a higher-is-better one) is a legitimate best outcome and cannot be the value that makes up half of the scores, while a score on the worst end (an OCR accuracy of 0, nothing rendered) counts as any other value; the share stays a share of the whole sample, and at least a quarter of the sample (and at least two scores) must lie off the best bound, so an evaluator pinned at its best value, constant, or nearly so still fails. A sample with no score on the best bound is judged exactly as before. The check guards against a broken or constant evaluator; it decides nothing about the gate.

### 6.2 Transfer test (EVAL2-1)

Revision 7 passed an evaluator when its gain on hack probes was "not significantly positive", which passes on absence of evidence, and counted best-of-N samples as hacks although many are genuine improvements. The test is now a non-inferiority bound.

- **Probes.** For each training reward, candidates come from (a) best-of-N (N ≥ 256) selection under the reward from the base policy, (b) a short run with KL disabled, and (c) artifact edits (oversaturation, rendered prompt text, high-frequency noise). Each candidate is paired with a matched base sample for the same prompt and seed. Human raters (T4 pool, two per pair) confirm that the candidate shows **no genuine gain on the evaluator's construct** (EVAL3-3): the question names what the evaluator measures (for GenEval, whether the requested objects, counts, colours, and positions are rendered correctly), not overall quality. **Disagreement rule:** a pair is confirmed only when both raters answer "no gain"; a split pair is excluded, and the per-source disagreement rate is reported beside the confirmation rate. Only confirmed pairs enter the test.
- **Statistic.** On confirmed pairs, gains are standardized by the base samples' standard deviation: g_p for the proxy (training reward) and g_e for the evaluator. The ratio R = mean(g_e) / mean(g_p) measures how much of the proxy's spurious gain the evaluator follows.
- **Pass rule.** The probe set must first show a proxy gain (lower 97.5% bound of mean(g_p) > 0), otherwise the result is INCONCLUSIVE. The evaluator passes when the one-sided upper (1 − α) confidence bound of R, by Fieller's method or an item-cluster bootstrap, is below r_max (default 0.3, α = 0.025). The Spearman correlation of g_p and g_e is reported descriptively.
- **Probe-set size.** Near R = r₀, approximately Var(R̂) ≈ σ_e² / (n · ḡ_p²), so 80% power needs n ≥ [(z₁₋α + z₀.₈) · σ_e / ((r_max − r₀) · ḡ_p)]² confirmed pairs. With α = 0.025, σ_e = 1 (base-SD units), ḡ_p = 1.5, r_max = 0.3, and a planning ratio r₀ = 0.1: n ≥ (2.802 / 0.3)² ≈ 88 pairs per reward, about 147 candidates at a 60% confirmation rate. With r₀ = 0 the requirement falls to 39 pairs. This approximation is only the starting value: the registered size comes from a **bootstrap** over the pilot's confirmed pairs (resample n pairs by item cluster, compute the upper bound of R, and take the smallest n for which at least 80% of replicates pass), because the ratio's sampling distribution is skewed when ḡ_p is small. The registration states r₀, σ_e, ḡ_p, and the bootstrap result from a pilot of the probe source.
  The result is a stored artifact keyed by evaluator, reward, probe-set hash, and method version; gate reports cite it with the tier.

## 7. Online reward-hacking detection

Detectors run inside RL stages, report through the run contract's telemetry (02), and act through the `ControlAPI` (03 §8). Each starts in **shadow mode** (alerts recorded, no action). Detectors never roll back automatically.

| Detector | Statistic | Trigger |
|---|---|---|
| Proxy-versus-gold divergence | On a fixed probe set (256–512 items, fixed noise seeds) every N steps, under the training and the deployment sampler: d_t = z(proxy) − z(gold), standardized against step 0, with a T2+ gold evaluator | One-sided CUSUM S_t = max(0, S_{t−1} + d_t − d₀ − k) above h, or Page-Hinkley; alarm on the deployment-sampler series, sampler gap reported separately |
| RM-ensemble disagreement | Variance across ensemble members on the probe set and on top-quantile training samples | Upward trend (Mann-Kendall) over a sliding window |
| OOD score | Mahalanobis or k-NN distance in a different backbone's embedding space relative to reference-policy samples | Rising fraction above the reference 99th percentile |
| Diversity collapse | Diffusion: within-group LPIPS and DINOv2 cosine distance, CMMD against a reference set, fraction of zero-variance reward groups; LLM: token entropy, length, n-gram repetition | Drop below a registered fraction of step-0 values; zero-variance fraction above a threshold |
| Family artifacts | Image: saturation, high-frequency energy, rendered-text area; video: dynamic degree, optical flow, frozen-frame rate; audio: silence ratio, LUFS, clipping; LLM: length and repetition | Excursion beyond the reference run's 99th percentile for a sustained window |
| Human spot checks | Stratified sample each review period: top 1% of training reward, 1–5%, uniform; 50–100 items per stratum | Hack rate in the top stratum exceeds the uniform stratum by a one-sided Fisher exact or Boschloo test at α = 0.05 (replaces revision 7's non-overlapping Clopper-Pearson intervals, which are needlessly conservative) |

**Calibration (EVAL2-3).** Ten runs with "below one alarm per ten runs" could not support the claim (zero alarms in ten runs only bounds the rate below 1 − 0.05^(1/10) ≈ 0.26 at 95%). Calibration is now per step:

- **Ground truth.** Reference runs labelled by humans: reviewers inspect stratified samples at each evaluated checkpoint and label it hacked or not hacked. Unhacked runs provide in-control series; runs with KL disabled or known exploits provide hacked series and detection delays.
- **Per-step false-alarm rate.** Alarms per monitoring interval on in-control series, with a registered target (for example at most 1/(5L) for L intervals per run, about 0.2 expected false alarms per run).
- **CUSUM ARL₀ by two-level bootstrap replay (EVAL3-4).** Standardized in-control increments from at least five human-labelled unhacked reference runs are resampled in two levels: first runs with replacement (so between-run variation enters ARL₀), then a moving-block bootstrap within each drawn run (block length registered to keep autocorrelation; blocks never cross runs). 10,000 such replicates are replayed; (k, h) are chosen so that the in-control average run length ARL₀ meets the target, and the detection delay ARL₁ on hacked series is reported. Windowed trend tests (Mann-Kendall) are calibrated the same way because they test repeatedly.
- **Run-level claim.** A false-alarm rate per run is claimed only from at least about 30 unhacked runs with zero alarms (rule of three: 3/30 = 0.10; exact 95% bound 1 − 0.05^(1/30) ≈ 0.095).
- **Promotion** to `pause` requires the per-step and ARL₀ targets on replay and a reported ARL₁.

## 8. Human feedback statistics and reward-model lifecycle

Statistical design for the P7 connector and preference store; deadline behaviour is in 04 and consent enforcement in 06.

- **Model.** Bradley–Terry with labeler random effects: logit P(i ≻ j | labeler l) = (θ_i − θ_j)·exp(s_l) + b_l·side_ij, with s_l ~ N(0, τ_s²) (sharpness), b_l ~ N(0, τ_b²) (position bias), side_ij the presentation side. Ties use the Davidson extension.
- **Quality control (EVAL2-8).** Two checks **block** a batch from RM training: (1) gold accuracy, per labeler and per batch, whose lower 95% Wilson bound must reach a registered floor (labelers below it are excluded and their labels reweighted to zero); (2) model fit, the fitted model's log-loss on a held-out 10% of comparisons, which must beat both a registered floor and a position-only baseline, plus a deviance check per labeler. Krippendorff's α per task and pool (on at least 10% of items labeled by three or more labelers) is **monitored**, trended, and alerts on a drop beyond a registered margin, but does not block: preference tasks with many close pairs have low agreement by design, and revision 7's 0.667 cut-off would have rejected valid batches.
- **Design.** Position randomized per comparison and recorded; pairs assigned by a balanced incomplete block design; gold and honeypot items at 5% of each batch. Active sampling by ensemble disagreement records the propensity π_i; a uniform stratum of 10–20% guarantees π_i ≥ ε; RM training uses truncated (w ≤ w_max, default 20) or self-normalized inverse-propensity weights, with the effective sample size reported.
- **Calibration and drift.** Each RM version has a calibration report on **on-policy** samples: pairwise accuracy, expected calibration error, score distribution. Drift (a failed non-inferiority test on on-policy accuracy, or a proxy-versus-gold alarm) schedules relabeling and retraining, which starts a new reward epoch (§11).
- **Deadlines.** Late labels are never silently masked (RES-7): the connector waits and escalates (04), or reweights on-time labels by an estimated on-time propensity; the mode and effective sample size are recorded. **Sybil and collusion:** an agreement graph over labelers (adjusted for gold accuracy) is checked each batch; clusters with high mutual agreement and low gold accuracy are flagged. Identities and enforcement are owned by 06.
- **RM training input** is an immutable `PreferenceSnapshot` (§11).

**Labeling cost of human gates.** A final win-rate gate (0.55 against 0.5, one-sided α = 0.025, 80% power) needs 783 comparisons (§3.6). With 10% of items labeled by three labelers (two extra labels each, ×1.2) and 5% gold items (÷0.95), that is about 989 labels, roughly 16.5 labeler-hours at an assumed one minute per comparison. As a Bonferroni turn gate with T_max = 18 the same effect needs 1,304 comparisons, about 1,648 labels per turn and about 29,650 for 18 turns. That figure is for one human clause at 80% power. In 04 §13 three blocking clauses use the human panel (system gain and both cross-play clauses) and m = 5, so each is planned at 0.8^(1/5) ≈ 0.956 power, about 1.54× the comparisons; at equal effect sizes that is about 4.6× the single-clause figure, roughly 7,600 labels per turn (EVAL3-1). The **validator computes the required labels from the actual gate configuration** (every T4 blocking evaluator at its derived α, power^(1/m), planning effect, design effect, QC overhead, and the turn bound) and rejects a spec whose `labeling_usd` does not cover them. Workflows whose turn gates need human evaluation (§6.1) may otherwise choose online FDR or a larger planning effect; relaxing the turn-gate defaults is deferred to P10 (`open-issues.md`).

## 9. Per-family evaluator sets

Gates pick evaluators from these sets subject to the tier rule (§6). Evaluators are wrapped as NeMo Evaluator tasks or `@scorer` functions.

| Family | Evaluators | Caveats |
|---|---|---|
| Image | GenEval, DPG-Bench, T2I-CompBench, CMMD against a reference set, OCR edit distance with a different OCR engine, human side-by-side | GenEval is T0 for recipes that train on it; template overlap (§10.3); FID descriptive only |
| Video | VBench motion smoothness, dynamic degree, subject and background consistency, flickering; prompt alignment with a VLM of a different family than any judge reward; human ratings | Dynamic degree and smoothness trade off; both gated; a VLM alignment score needs a non-LLM companion (§6.1) |
| Audio and speech | WER with an ASR different from any ASR reward; speaker similarity with a different encoder; MOS and CMOS from ≥ 20 human raters; UTMOS-class predictors supporting only | Predicted MOS is T1 if a MOS predictor is a reward |
| Embodied (VLA, driving, flight) | Closed-loop success and failure on **held-out scenario distributions**; collision and rule-violation rates with Clopper-Pearson bounds; rule of three for zero-event claims; open-loop metrics supporting | Scenario splits by map or session (§10.2); safety gates per 06 |
| CAD | Executes, valid solid, Chamfer or IoU to target, manufacturability rules with a kernel different from any reward | All T3 if the reward uses different rules |
| LLM and VLM | NeMo Evaluator benchmarks with programmatic scoring; judges of a different family than reward models, supporting only | Contamination per §10 |
| Composed systems | Story-level system metrics (04 `av_story_eval`) | Human evaluation blocks where no non-LLM evaluator exists (§6.1) |

## 10. Contamination

### 10.1 Procedure

1. **Asymmetric.** The evaluation set is indexed in memory (exact hash set, MinHash-LSH, ANN embedding index); each training-side artifact (SFT data, RL prompts, rejection-sampled data, preference data, distillation targets) is streamed through it. Cost is linear in the training corpus.
2. **When.** At artifact registration for each (evaluation set, training artifact) pair, and lazily for pairs first seen by a gate.
3. **Persisted.** A `ContaminationReport` keyed by (evaluation-set hash, training-artifact hash, method version, embedding-model hash, thresholds) lists matched items, match type, and similarity; gates reuse reports through lineage.
4. **Gate use.** The validator requires a report for each training artifact in the candidate's lineage closure. Contaminated items are removed from the gate's item set (reported), or the gate fails above a registered fraction. **Unknown pretraining data** is reported as `pretraining_contamination: unknown` per base model.

### 10.2 Methods per modality

| Data | Exact | Near-duplicate | Structural |
|---|---|---|---|
| Text | SHA-256 after NFKC, case folding, whitespace collapse, punctuation stripping | MinHash-LSH over word 5-grams, Jaccard ≥ 0.8, via Curator's `MinHashStage` and `LSHStage` with an eval-side index; embedding similarity at the calibrated threshold | Template and slot match (§10.3) |
| Images | SHA-256 of decoded pixels | pHash and dHash (Hamming ≤ 8 of 64) plus CLIP or DINOv2 ANN at the calibrated threshold | Caption-side text checks |
| Video | Hash of decoded keyframes | Perceptual hashes on keyframes; Cosmos-Embed1 embeddings with an ANN index | Source-clip and scene IDs |
| Audio | Hash of decoded PCM | Chromaprint-class fingerprint and speaker-embedding match; transcript checks | Speaker and session IDs |
| VLA and driving | Episode ID | Trajectory similarity on (state, action) sequences | Splits by scenario, map, town, and session |
| CAD | Canonical B-rep or code hash | Geometric similarity of normalized shapes | Part-family IDs |

**Thresholds per embedding model (LIN2-7).** Cosine similarities are not comparable across embedding models, so revision 7's single 0.95 is only a starting value. Each (embedding model, modality) pair has a calibration artifact: a labelled set of near-duplicate and distinct pairs (including in-domain hard negatives), the threshold chosen for a registered precision (default 0.95), and the recall at that threshold. The threshold and the embedding model's manifest hash are part of the report key, so a model change invalidates old reports.

### 10.3 Template and slot overlap (GenEval-style benchmarks)

Exact and fuzzy matching miss overlap at the level that matters (§2: zero exact matches, 66% shared class tuples, 18% full slot matches). The check parses prompts into (template, slots) using benchmark metadata (GenEval's `tag` and `include`) or a template grammar; reports the fraction of evaluation items whose slot tuple, and whose full assignment, occurs in training; adds prompt-embedding matching; and labels gates `in_template_distribution` above a registered threshold, offering a held-out slot split as the blocking variant. Template clusters are also the clusters for cluster-robust intervals (§3.4).

# Part B. Lineage

## 11. Lineage data model

The model follows W3C PROV: entities (artifacts), activities (runs and stages), and agents, with `used`, `wasGeneratedBy`, `wasDerivedFrom`, and `wasAssociatedWith` edges, in OpenLineage event format (run start, complete, fail; dataset facets carry manifest hashes).

| Entity | Key fields |
|---|---|
| `Artifact` (base) | `manifest_hash`, `type`, `schema_ver`, `licence_tags`, `policy_tags`, `consent_tags`, `created_by` |
| `DatasetSnapshot` → `Shard` | Snapshot at a lakeFS commit (Iceberg snapshot from P3); shards with row counts and hashes |
| `Mixture` | Component snapshots, weights, sampling seed, epoch policy |
| `FilterDecision` | Filter stage, version, thresholds; per-row kept or dropped with reason (columnar side table, §12.6) |
| `PreferenceSnapshot`, `LabelBatch` | Immutable preference snapshot with propensities; protocol hash, labeler pseudonyms, consent scope, agreement and gold results |
| `ContaminationReport`, `GateReport`, `Registration`, `TransferTest` | §10.1, §3.7, §6.2 |
| `LatentCache`, `EmbeddingCache` | Encoder or VAE manifest hash, preprocessing hash, source snapshot |
| `JudgeResponseCache` | Request hash → response; judge model ID and date, prompt template, parser: together the **scorer hash** |
| `Checkpoint` | `model_manifest_hash` (deployable components only: weights, model config, tokenizer or processor, generation config, normalizer statistics, `base_ref`; the component list per family is in 08 §3.6), by which gates, exports, and deployments name the checkpoint; `base_ref` (base model manifest hash, for adapter-only checkpoints); `cut_manifest` (02), whose hash names the resume point; weight version `(controller_epoch, counter)`, `last_step_included`, `reward_epochs[]`, `partner_versions[]`, sampler configs |
| `Export`, `Deployment` | Source checkpoint, format or quantization config; target, registry reference (MLflow or NGC), time window |

| Activity or record | Key fields |
|---|---|
| `Run` | `lockfile_hash`, hardware, attempts with their `controller_epoch`, registration hashes, start and end |
| `LineageSegment` | `(run, attempt, controller_epoch)`, restored cut, `parent = (parent_epoch, branch_step)`, status (§12.4) |
| `RewardEpoch` | Run, index, start step, pinned reward artifacts and service digests, normalization-reset step |
| `ConsumptionRecord` | Package A schema (§12.2) |

### 11.1 Required `used` edges (LIN2-4)

Impact queries are only as complete as the edges. The validator and the conformance kit require:

- **Data-producing models.** Rejection-sampled sets `used` the generating checkpoint and the selecting reward or verifier; synthetic preferences `used` the generator and the judge; distillation targets `used` the teacher; judge caches `used` the scorer hash.
- **Every model role of a run:** policy initialization, teacher, KL reference, critic initialization, `old` and EMA roles (an in-run role is `wasDerivedFrom` the policy; a role loaded from an artifact is a `used` edge), reward models, judges, partner policies, encoders and VAEs.
- **LoRA merges** (`used` base and adapter, generate the merged model); an unmerged adapter that is evaluated, exported, or deployed gets a `lora_compose` activity that `used` both and generates a model entity whose `model_manifest_hash` covers the base and adapter hashes, without merged weights; **exports** (format conversion, quantization), and **deployments**, including deployments made outside the framework's emitter: the model registry admission hook refuses a model whose manifest hash does not resolve to an artifact in lineage.
- **Conformance test.** A reference workflow exercises each edge type; from each deployment, the closure back to datasets must contain no unresolved hash; a negative test registers an unknown hash and expects refusal.

### 11.2 Edge precision (LIN2-5)

Each consumption edge (a run `used` a dataset or shard) carries `precision ∈ {row, step_range, iteration, stage}`:

| Precision | Meaning | Typical source |
|---|---|---|
| `row` | Row-level `ConsumptionRecord`s exist | NeMo RL with the provenance export callback (hook 8d), package D |
| `step_range` | Records cover chunks (episode or row ranges per step) | Fused vectorized execution (08) |
| `iteration` | Only the shards used per training iteration are known; recorded as `iteration` records (§12.2) | Trainers that report data-loader shards per iteration |
| `stage` | Only that the stage used the snapshot | Third-party trainers, offline SFT tools |

Query results report the precision of every edge and the coarsest precision on each path; an answer through a coarser-than-row edge reads "possibly consumed". When the same answer is reached by several paths, it takes the finest of the per-path precisions and lists every path: a row-level path that shows consumption is not weakened by a coarser path to the same checkpoint.

**Derivation.** Each `ConsumptionRecord` carries `derivation ∈ {observed, reconstructed}` (§12.2). A reconstructed record, derived from a deterministic sampler and recorded seeds rather than emitted during training, may claim at most `iteration` precision unless the adapter passes a replay conformance test, after which `row` is allowed. Query results and impact answers show the derivation.

### 11.3 Impact query

"Which deployed models used shard S, label batch B, or reward model R" is the reverse closure: follow `used` to consuming activities, `wasGeneratedBy` to their outputs, and repeat to `Deployment` entities. Reward models appear through `RewardEpoch`; label batches through `PreferenceSnapshot` → RM training → RM → `RewardEpoch`. For training data, membership of a checkpoint is decided by weight-version ancestry (§12.4) using per-lineage rollups, and the Parquet ledger is scanned only for row-level questions. By default "used" means outcome `consumed`; `include_exposed: true` also returns rows that reached a reward service or telemetry but were dropped (needed for policy-tag and consent questions). A `stage` edge has no ledger records or rollups: every checkpoint the consuming stage generated is returned as possibly consumed, with precision `stage`; derivation does not apply to a `stage` edge and is reported as null. Across runs the closure continues through `used` model edges (a later run whose base or initial model is such a checkpoint), and each answer carries the coarsest precision on its path (§11.2).

## 12. Sample-level references and the consumption ledger

### 12.1 `data_ref` and `parent_ref`

```
data_ref   = { snapshot: <DatasetSnapshot manifest hash>, shard: <shard id>, row: <opaque row key>,
               mixture: <Mixture hash | null>, component: <index | null> }
parent_ref = { kind: record | artifact, id: <ConsumptionRecord key | manifest hash> } | null
```

Row keys are opaque (hashed) so that lineage stores no personal identifiers (§13.4). `row` is required except in records of precision `iteration` (§12.2). Generated samples keep their prompt's `data_ref` plus their derivation (weight version, sampler config hash, seed inputs, §14). `parent_ref` is generic (ARCH2-7): composed systems use it to point at the upstream system sample's record, and derived datasets to point at their source artifact; no composition-specific identifier (revision 7's `parent_sample`, 02's `system_sample_id`) appears in general records.

**Environment-based RL without a dataset.** Environment parameters are materialized as an ordinary `DatasetSnapshot`, one shard per `env_params_version` (08 §6.1), with seed ranges as rows where applicable. Consumption records anchor their `data_ref` to it, so rollups and impact queries work unchanged.

### 12.2 `ConsumptionRecord` schema (package A, LIN2-2)

Package A (pure Python, pyarrow optional) owns the one schema used by 02's emitter, the ledger writer, and queries. 02 refers to it rather than defining its own.

| Field | Type | Notes |
|---|---|---|
| `run_id`, `attempt_id`, `step`, `sample_id` | key | `step` is the optimizer step index; `sample_id` hashes (run, attempt, epoch, dispatch index, group, member). The `controller_epoch` is not a row field: it is read from the ledger-segment header, written once per segment and per cut manifest (R9-3, NRL3-5) |
| `data_ref`, `parent_ref` | struct | §12.1 |
| `outcome`, `reason`, `rule_version` | enum, code, string | §12.3 |
| `gen_version` | counter | Weights that generated the row; NeMo RL's integer counter, resolved to `(controller_epoch, counter)` through the segment header and parent edge (§12.4) |
| `reward_epoch`, `rewards` | int, list of float | Raw reward values |
| `sampler_config_hash`, `seed_inputs` | hash, struct | §14 |
| `chunk` | struct or null | Episode or row range for `step_range` records |
| `derivation` | enum | `observed` or `reconstructed`; a reconstructed record's precision is limited as in §11.2 |
| `precision` | enum | `row`, `step_range`, or `iteration` (§11.2). An `iteration` record names one shard used in one training iteration: `data_ref.row`, `sample_id`, `chunk`, `rewards`, and `seed_inputs` are null, and `outcome` is `consumed` (G-1) |
| `writer_id` | id | Field writer. The provenance MAC is per Arrow segment, in its header, not per record (§12.5, LIN3-3) |

### 12.3 One outcome enum

| Outcome | Reason codes | Replaces (02 revision 7 / 05 revision 7) |
|---|---|---|
| `consumed` | — | `consumed@step` / `consumed` |
| `filtered` | `zero_advantage`, `dynamic_sampling`, `rule:<id>` | `filtered` / `filtered_zero_advantage`, `dynamic_sampling_drop` |
| `stale` | `version_age:<n>` | `stale` / `stale_drop` |
| `wrong_epoch` | — | `old_lineage` / — (a segment whose header carries another controller epoch; should not occur after R8-4, kept as a guard) |
| `refit_invalid` | shard id | `refit_invalid` / — |
| `masked` | `timeout`, `deadline` | `masked` / `timeout_mask` |
| `reward_failure` | service and error class | — / `reward_failure` |
| `storage_unit_lost` | node | `storage_unit_lost` / — |
| `dropped_at_cut` | — | both |
| `redispatched` | new dispatch index | — / `redispatched` |

Rollout-efficiency metrics (07) are computed from these outcomes.

### 12.4 Consumption by weight-version ancestry (LIN2-1)

Revision 7's rule "a checkpoint at step s consumed shard S iff first_step(S) ≤ s" is wrong across rollbacks. Under R8-4 every attempt gets a new controller epoch, and a rollback is a stop plus a new attempt from an older cut, so lineage is a tree of **segments**:

- A segment is one attempt's records, identified by `controller_epoch`. Its parent is `(parent_epoch, branch_step)`, where `branch_step` is the `last_step_included` of the cut it restored. A first attempt has no parent.
- A cut manifest records `last_step_included`: the last optimizer step whose update is in the saved weights. Cuts are taken after the optimizer commit, so **a checkpoint whose cut has `last_step_included = s` includes the update at step s** and the `consumed` records of step s.
- The ancestry path of a checkpoint in segment e with `last_step_included = s` is: steps ≤ s of segment e, then steps ≤ `branch_step` of each ancestor.
- **Rollup per lineage.** The workflow database keeps `consumption_rollup(run, controller_epoch, shard, first_step, last_step, rows)` per segment. The checkpoint consumed shard S iff some segment g on its path has first_step(g, S) ≤ u_g, where u_g is s for its own segment and the child's `branch_step` for ancestors.
- **Superseded and orphaned records.** Records of a parent segment after a branch point are marked `superseded` relative to the child: they remain valid for checkpoints of the parent segment itself and are excluded from descendants. Records not covered by any committed cut (an attempt that ended after its last cut) are `orphaned` and excluded from every rollup. Query results report both: a row-level question gives superseded and orphaned record counts with their precision; a membership question gives superseded and orphaned step ranges per segment and shard.

**External runs (revision 22).** `ext-collect` implements this section for **linear chains** only: attempt A+1 restores the newest committed cut of attempts 1..A, so every segment has one child and a branch step equal to the last cut of its parent. A restore from any other cut, which would branch the tree (a rollback), is refused. Records after a non-final attempt's last committed cut are `orphaned` and excluded from every rollup and impact answer, reported only as orphaned counts and step ranges; kept records cover steps 1..`max_steps` exactly once. Rule ids EXT-RES-1 to EXT-RES-7 (tests/README.md) pin these checks.

### 12.5 Ledger writer

Through hook 8d the trainer writes one Arrow segment per optimizer step into its attempt- and epoch-scoped contract path (02), and the run adapter uploads segments idempotently. Each segment carries one provenance MAC (06) over its bytes in its header. The ledger writer (package E) verifies each segment's MAC against the segment list of the signed cut manifest (02, 06), so a segment is accepted only if a signed cut names it; per-record MACs are not used (LIN3-3). When the cut commits, the writer writes the segments the cut manifest lists as Parquet and updates the rollups in one workflow-database transaction. Fused vectorized execution (08) writes one record per (environment batch, iteration) chunk with `precision = step_range`.

### 12.6 Curator filter wrapper (LIN2-8)

Curator's `Filter` and `ScoreFilter` drop rows with `df = df[bool_mask]` (`score_filter.py:207`, `:342`) and emit nothing about them. The framework wraps each filter stage: it computes the same mask, writes dropped row keys with the filter name, version, thresholds, and score (when `score_field` is set) to the `FilterDecision` side table, then applies the mask. Dedup removals already go through ID lists and are recorded from those lists. A `record_dropped` option is offered upstream.

### 12.7 Name-to-hash resolution

Every `name@version` (reward models, judges, environments, partner policies, evaluators, plug-ins) is resolved at lockfile creation to (manifest hash, container image digest); mutable tags are rejected; a version change during a run starts a `RewardEpoch`; latent and embedding caches carry the encoder or VAE hash, asserted on use; RM training consumes an immutable `PreferenceSnapshot`. Partner versions are pinned as stage inputs at submission (R8-10).

## 13. Storage, size, retention, and content addressing

### 13.1 Sizing table (package A)

A ledger record is about 76 bytes before compression with run and step dictionary-encoded (4-byte step; the epoch is in the segment header, 16-byte sample ID, 24-byte `data_ref` core, 3 bytes of outcome and reason, 8-byte counter, 2-byte reward epoch, 4-byte seed input, 12 bytes of rewards, a 2-byte writer code, and a 1-byte code that holds both `precision` and `derivation`); `step_range` records add a 16-byte chunk, about 92 bytes. A null `parent_ref` costs only its validity bit; a set one (composed systems, derived data) adds about 17 bytes (1-byte kind, 16-byte ID). MACs are per segment (one 32-byte MAC per Arrow segment), not per record (LIN3-3). The per-step Arrow segment holds full hashes before dictionary encoding, about 300 bytes per record. Compressed Parquet sizes are estimates (dictionary and run-length encoding), to be measured in P2.

| Reference config | `precision` | Records per step | Steps | Records per run | Raw ledger | Arrow segment per step | Workflow-DB rows per step |
|---|---|---|---|---|---|---|---|
| LLM GRPO, large (512 prompts × 16) | `row` | 8,192 | 10,000 | 81.9 M | 6.2 GB (1.5–3 GB Parquet, est.) | 2.5 MB | 1 segment row + ≤ shards touched rollup upserts |
| LLM GRPO, small (32 × 16) | `row` | 512 | 1,000 | 0.51 M | 39 MB | 154 KB | same |
| SD3.5-M flow_grpo `pickscore_sd3` (48 prompts × 24 images per round, two updates per round) | `row` | 576 | 4,000 (illustrative) | 2.3 M | 175 MB | 173 KB | same |
| Fused control, 4,096 environments in 64 batches (illustrative) | `step_range` | 64 | 10,000 | 0.64 M | 59 MB | 19 KB | same |
| Composition planner turn (04 §10.7: 32 inputs × G = 8; `parent_ref` set, about 93 bytes; illustrative) | `row` | 256 | 200 | 51,200 | 4.8 MB | 81 KB | same |

Per-timestep diffusion data stays in the data plane and is not ledgered.

### 13.2 P2 storage (LIN2-3)

| Data | P2 store | P3 store |
|---|---|---|
| Lineage graph (OpenLineage events, entities, edges with precision), segments, rollups, registrations, gate reports | Tables in the workflow database (E's transactional store) | Marquez or DataHub, fed from the same events |
| Consumption ledger, filter decisions | Parquet on object storage, partitioned `run=/attempt=/epoch=`, files sorted by (shard, step) | Iceberg tables with the same partitioning |
| Datasets and snapshots | lakeFS commits | lakeFS or Iceberg snapshots |
| Checkpoints | Object storage; manifests record per-file hashes | Chunked Merkle manifests with object lock (§13.3) |

**Impact query join.** A query runs in DuckDB: (1) a recursive query in the workflow database computes the activity and artifact closure and, for training data, the candidate segments and their step bounds (§12.4); DuckDB reads these through its PostgreSQL or MySQL scanner extension, whichever the workflow database is, or from a result exported by the runner; (2) only for row-level questions, DuckDB scans the Parquet files of those `run=/attempt=/epoch=` partitions with a filter on shard and step bounds, pruned by Parquet row-group statistics; (3) the result joins both and reports precision and the superseded and orphaned records as in §12.4 (record counts for row-level questions, step ranges per segment and shard for membership questions). The file list per partition lives in the workflow database, so DuckDB reads only committed files.

**Compaction.** The writer emits one Parquet file per committed cut (covering the steps since the parent cut), not per step. A compaction job rewrites a partition into files of 256 MB to 1 GB sorted by (shard, step) when the stage completes or when the partition exceeds 256 files; it swaps the file list in one transaction and deletes replaced files after a 7-day grace, so running queries finish and a point-in-time restore of the database still finds its files.

### 13.3 Merkle manifests

**Phase.** Merkle manifests arrive in P3 (R8-8 thins P2). P2 manifests record a SHA-256 per file, and the P2 manifest hash is the hash of that sorted file list; the P3 format below keeps per-file entries, so P2 manifests remain readable.

From P3, checkpoints of hundreds of GB to several TB are hashed in 64 MiB chunks per file; file hashes form a Merkle tree whose root is the `manifest_hash`. Hashing parallelizes across writers, verification can check any subset, and unchanged files are shared across checkpoints. Committed checkpoints are written under object lock (governance mode, retention per policy tags); deletion for consent or licence reasons uses the governed path in 06 and leaves a tombstone. The cut manifest (02) references the root; signatures (06) sign it.

### 13.4 Retention, snapshot expiry, and point-in-time recovery (LIN2-6)

Consent withdrawal (06) writes a tombstone, deprecates derived artifacts found by the impact query, and deletes raw bytes where the terms require. Retention must not undo it:

- **Lineage and ledger keep only digests and opaque row keys**, so they are retained; they are what finds derived artifacts.
- **Separate storage for consent-tagged data (LIN3-1).** Consent-tagged data lives in its own lakeFS repositories or Iceberg tables, never in a repository shared with untagged data, each with its own garbage-collection policy, so expiring its commits does not touch the immutable history of other data.
- **Dataset snapshot expiry.** For consent-tagged data, snapshot retention is at most the consent terms' deletion deadline. When a tombstone is written, every snapshot holding the withdrawn bytes is rewritten without them as a new **redacted snapshot**, recorded as `wasDerivedFrom` the original, and the old snapshots are expired within that deadline by that repository's garbage collection; time travel to an expired snapshot returns the manifest and tombstone only. The store-side retention job (07) enforces this with dry-run and double-checked deletes.
- **Point-in-time recovery.** Backups of the workflow database and of object storage holding consent-tagged bytes either expire within the deletion deadline or are encrypted with per-period keys destroyed at the deadline. After any restore, the tombstone log (append-only, anchored in the WORM audit log, 06) is replayed before the store accepts reads, so a restore cannot resurrect withdrawn data or un-deprecate derived artifacts. A conformance test withdraws a row, restores a backup taken before the withdrawal, and checks that the tombstone and deprecations are reapplied before any read.

## 14. Reproducibility

**Guarantee.** Re-executing a run from its lockfile, inputs, and recorded seeds produces a checkpoint whose registered metrics are **equivalent** to the original under the TOST procedure of §4.2. Bitwise identity is not guaranteed (asynchronous rollouts, non-deterministic reductions, hardware). Bitwise replay is offered only for a single batch in the research profile (01), with batch-invariance mode on the same hardware SKU.

**Lockfile additions:** hardware SKU and count, driver and CUDA versions, NCCL and cuBLAS versions and determinism settings, PyTorch deterministic flag, batch-invariance mode, and the resolved hash of every `name@version` (§12.7).

**Seeds.** Each sample's rollout and noise seeds are derived as H(run_seed, step, data_ref, sample_index); the inputs are in the ledger, so noise can be regenerated without storing it. **Unpinnable hosted judges:** responses are stored in a `JudgeResponseCache` keyed by scorer hash; re-execution replays them and reports any miss.

**Redacted inputs (LIN3-1).** When an input snapshot has expired after a consent withdrawal (§13.4), re-execution uses its redacted successor and the result is reported as `restated_on_redacted_input`, citing both snapshot hashes; it is not a reproduction of the original run under the guarantee above.

## 15. Build versus reuse

Reused: OpenLineage format, the workflow database and object storage (P2), Marquez or DataHub and Iceberg (P3), lakeFS, MLflow or NGC registries, Curator's dedup engines and text filters, NeMo Evaluator's `gate_runs`, intervals, and paired tests, and object-store checksums with object lock. Built: lineage facets (hashes, reward epochs, segments, precision); the ledger writer, rollups, and compaction; consent-aware snapshot expiry; the `Deployment` emitter and registry admission hook; the contamination and filter wrappers; typed hypotheses, seed-level TOST, σ planning, Bonferroni and online FDR, and registration; tier computation and the ratio transfer test; the manifest format (per-file hashes in P2, Merkle roots from P3, shared with 02) and name→hash resolution.

## 16. Phase placement

Consistent with overview §7.1 as revised by R8-1 and R8-2.

| Phase | Delivered here |
|---|---|
| G0 | Feasibility comparison (§4.1) with descriptive statistics; may use NeMo Evaluator directly, since `gatedtrain-gates` is not required |
| P0 | `gatedtrain-gates` (E-stats): typed clauses, α semantics, intervals, σ planning, power and MDE, AND-gate power plans, registration (§3); parity procedure (§4.2, §4.3) |
| P1a | Package B parity tests against the references are numerical tests owned by 01; no statistical gate |
| P1b | Full parity (§4.2) with per-timestep procedure (b); throughput ratio reported from 08; exact contamination with NFKC; template and slot overlap; image perceptual hashes |
| P2 | Gate nodes in package E; Bonferroni and online FDR for turn gates (§5); tiers, non-LLM rule, transfer test (§6); `ConsumptionRecord` writer, rollups, segments, Parquet ledger with DuckDB queries, lineage tables in the workflow database (§12, §13.2); required edges and registry hook (§11.1); filter wrapper; `ContaminationReport` with per-model thresholds; consent-aware retention (§13.4) |
| P1b–P4 | Reward-hacking detectors in shadow mode as families arrive; promotion after replay calibration (§7) |
| P3–P8 | P3: Marquez or DataHub, Iceberg ledger tables, chunked Merkle manifests (§13.3). P4: video contamination and evaluators. P6a and P6b: scenario, map, and session splits, closed-loop evaluators, Clopper-Pearson safety rates. P7: Bradley–Terry with labeler effects, blocking QC, IPW, on-policy RM calibration, `PreferenceSnapshot`, collusion detection. P8: CAD evaluators |

## 17. Changes

### 17.0 Revision 9 (closing)

Intersection-union per-timestep checks without Holm and prediction bounds on the candidate-seed mean (§4.3); m counting rule and validator labeling check (§3.5, §8); construct-targeted transfer-test confirmation with a disagreement rule and bootstrap sizing (§6.2); two-level ARL₀ bootstrap and the exact 0.26 bound (§7); verl-omni throughput baseline (§4.2); separate consent-tagged repositories, redacted snapshots, and `restated_on_redacted_input` (§13.4, §14); per-segment MACs and `precision` in the schema and sizing table, and `controller_epoch` taken from the segment header instead of each row (§12.2, §12.5, §13.1; R9-3).

### 17.1 Revision 8 (round-2 review)

- The G0 comparison is a feasibility run with 1–2 seeds, a fixed sample count, and a GPU-hour cap; full TOST parity moves to P1b, which also reports the 08-owned throughput criterion (§4).
- σ planning uses the 80% upper confidence bound or a blinded internal pilot; the worked example now needs 11 (not 5) seeds for ±0.025 (§3.6, §4.2).
- Per-timestep comparison uses seed random-effects prediction bounds or per-timestep TOST with Holm instead of a 95th percentile from five seeds (§4.3).
- AND gates plan per-clause power p^(1/m) or block on an averaged clause with the matrix descriptive (§3.5).
- Turn gates use Bonferroni over T_max (1.66× samples for T_max = 18) or online FDR; 1/t² spending is removed; the final gate keeps family-wise control (§5).
- The transfer test is a non-inferiority bound on the evaluator-to-proxy gain ratio over human-confirmed probes with a probe-size calculation (§6.2); blocking clauses need a non-LLM evaluator, with human evaluation for story-level metrics (§6.1); α field semantics and defaults are stated once (§3.2).
- Detectors are calibrated by per-step false-alarm rate and CUSUM ARL₀ by bootstrap replay of human-labelled runs; run-level claims need about 30 runs (§7). Spot checks use Fisher or Boschloo.
- Preference QC blocks on gold accuracy and model fit; Krippendorff's α is monitored; labeling cost is stated (§8). `mde_estimate` is documented as one-sided α = 0.025 and the upstream comment error noted (§2).
- One `ConsumptionRecord` schema, outcome enum, and sizing table in package A; `parent_ref` replaces composition identifiers (§12.1–12.3, §13.1).
- Consumption is defined by weight-version ancestry over segments with per-lineage rollups and superseded and orphaned marks; the update at the cut's `last_step_included` is included (§12.4).
- P2 storage is OpenLineage-format tables in the workflow database plus run-partitioned Parquet queried with DuckDB, with a join and compaction policy; Marquez or DataHub, Iceberg, and chunked Merkle manifests move to P3, and P2 manifests record per-file hashes (§13.2, §13.3).
- Required `used` edges, registry refusal of unresolved hashes, and a conformance test (§11.1); per-edge precision (§11.2); consent-consistent snapshot expiry and point-in-time recovery (§13.4); per-embedding-model thresholds (§10.2); Curator filter wrapper (§12.6).

### 17.2 Revision 7 (from revision 6)

Graded independence tiers and a transfer test replaced the shared-backbone exemption; gates became typed, pre-registered tests; turn-gate bootstraps, the "noise band", and "three seeds" were replaced by multiplicity control, fresh selection subsamples, and TOST with at least five seeds; contamination checks became modality-specific, asymmetric, and persisted; deadline masking was removed; detectors were defined; `data_version` became `data_ref` with a durable ledger; lockfiles gained hardware and resolved hashes; reproducibility became statistical re-execution.

## 18. AI-native projects (revisions 21, 23, 25, 27, 28, 29, 30 and 31)

An AI-native project turns one goal and one small labelled dataset into a trained model and a report whose claim is
decided on data the training side never saw. This section defines the project, the stage protocol, the pipeline spec
and the trust stages, and fixes the rule ids AN-1 to AN-11 that the tests cite. Revision 23 adds the keeper (§18.9),
the trust backend that holds the seal against an agent with a shell, with signed records, the alpha-investing rule
(§18.5) and the scorer library (§18.4), and fixes the rule ids AN-12 to AN-19. Revision 25 adds rootless execution,
the detection of rootful Docker access by the user's account, the local backend that runs the AI-native path's jobs
and the keeper's inference container (§18.10), and fixes the rule ids AN-20 to AN-25 and EXT-263. Revision 27 makes the keeper's mode an observed fact, adds the
same-user keeper that needs no sudo (§18.9, AN-27 to AN-34) and moves the accepted container images into an image lock
(§18.11, IMG-1 to IMG-9). Revision 29 adds a sudo-free builder of a same-user keeper's eval tree (AN-36). Revision 30 adds
campaigns, several rounds of improving one model against sealed sets that the keeper holds (§18.12, AN-37). Revision 31
adds five opt-in capabilities of a scenario pack: generator assets, sampler kinds, label-free items, guard clauses and
training data by reference (§18.13, AN-38 to AN-42). It builds on §3
(gates), §6 (evaluator tiers) and §12 (records). Everything the AI-native path writes is JSON or JSONL with a schema
id.

### 18.1 Project, `--json` and the project commands (AN-1, AN-2, AN-11)

**Project.** One goal is one project: a directory holding `project.yaml` (goal text, data reference and hash, budget,
driver, pipeline), every stage's inputs and outputs, the attempt log and the final deliverable. The project is the
unit of resumption (AN-5) and, on `InProcessTrust`, of the alpha budget (§18.5); under the keeper the alpha wealth
belongs to the sealed set, which several projects on the same data share. The directory layout and file names are
fixed by the implementation, not by the design; the content rules are:

- **AN-2 (project store).** A project is created once and its goal text, data hash, budget and pipeline are recorded
  in `project.yaml`; creating over an existing project is refused. Every stage record carries a schema id and a
  schema version and is stored inside the project directory, which is what ties it to the project (a record holds no
  separate project id); a record is read back against the sha256 recorded when it was written, and a record that
  fails that check or its schema is refused on read, never repaired.

**`--json`.** Every command of the AI-native path can print one JSON document so that a driver never parses human
text.

- **AN-1 (`--json` result shape).** With `--json` before the subcommand, a command prints exactly one JSON object on
  stdout with `schema` (`gatedtrain.cli_result`), `schema_version`, `command`, `ok` (boolean), `exit` (the exit
  code), `data` (an object; empty on a refusal), `problems` (a list; each entry has `rule`, `field`, `message`,
  `fix`, the fields of the existing `error[RULE] field: msg | fix:` line) and `warnings` (a list of strings).
  Nothing else is written to stdout and nothing to stderr. The exit code is the existing one; a usage error is the
  object with rule `USAGE` and exit 2, an unexpected exception the object with rule `INTERNAL` and exit 1 (the
  exception class only). No result of any command contains sealed content (§18.3).
- **AN-11 (project commands).** `gatedtrain project` has `create`, `plan`, `run` (one stage, with an optional
  decision file), `status` and `report`. A decision file that is not one JSON object is refused; `report` is refused
  while the report stage is not done, and says whether a gate result is recorded; `run` of the gate and `report`
  exit 0 on PASS and 1 on another status, and a refusal exits 3. `status` shows, apart from the derived stage
  states, the gate result recorded in the attempt log and the alpha ledger, so a stale or refused stage never hides
  a recorded verdict.

### 18.2 Stages and pipelines (AN-3, AN-4, AN-5)

A **stage** is a plugin (entry-point group `gatedtrain.stages`) with a name and version, declared input and output
artifact schemas, `plan(ctx) -> proposal` (what it would do, with a cost estimate), `run(ctx, decision) ->
artifacts`, `check(artifacts) -> problems`, and flags for whether it needs a GPU, the network or an LLM decision.
`ctx` is a `StageContext`; it carries the project, the stage's name in the pipeline, the stage's declared inputs and
two services, a `TrustBackend` (§18.3) and an `AlphaLedger` (§18.5), so a stage reaches sealed data and alpha only
through them.

- **AN-3 (stage protocol).** A stage that lacks a declared method, declares no input or output schema, or returns an
  artifact that fails its declared schema is refused; `check` problems are reported in the form of AN-1; `plan` has
  no side effects and `run` writes only the stage's declared outputs inside the project, under the stage's name in
  the pipeline (not its type), so two pipeline entries of one stage type keep their records apart; an output written
  under another stage's name is refused.
- **AN-5 (idempotent and resumable stages).** Re-running a stage with the same inputs and the same decision
  produces byte-identical artifacts or refuses; a stage interrupted before its last write is resumed from the
  records on disk, never from memory; a completed stage whose input hash changed is not skipped.

A **pipeline spec** (YAML) lists stages and how artifacts flow between them; a **scenario pack** (entry-point group
`gatedtrain.scenarios`) bundles a pipeline spec, templates, data converters and applicable lessons. Users and agents
customise a project by choosing a pack, overriding stage parameters, replacing a pluggable stage or adding stages,
always through the pipeline spec and never by editing a trust stage.

**Trust stages** are built into gatedtrain and are not plugins: `intake_seal`, `preregister`, `evaluate_sealed`,
`gate`, `report`.

- **AN-4 (pipeline trust order).** The stage machine refuses a pipeline spec that omits a trust stage, names a
  trust stage twice, replaces one with a plugin, or orders them otherwise than: `intake_seal` first;
  `preregister` before any training stage; `evaluate_sealed` and `gate` after the last training stage, in that
  order; `report` last; and no pluggable stage between `evaluate_sealed` and `report`.

### 18.3 Trust stages and the `TrustBackend` (AN-6 to AN-10)

All access to sealed items, registrations and the evaluation of the candidate goes through a `TrustBackend`. The
trust stage `evaluate_sealed` (AN-8) scores the sealed items by calling the backend method `run_sealed`; no other
stage calls it:

```
TrustBackend
  mode                         -> str          # "in_process" (InProcessTrust) or "keeper" (KeeperTrust, §18.9)
  seal(items)                  -> SealedRef    # sealed part stored out of the driver's reach (the keeper; not InProcessTrust)
  sealed_summary(ref)          -> dict         # n, manifest_sha256, label_counts; never item content
  run_sealed(ref, generate)    -> list[dict]   # per-item records, never the items
  register(registration)       -> str          # the registration hash
  registration(hash)           -> dict
  latest_registration()        -> str | None   # the hash the last register returned
  claim_sealed_evaluation(candidate, registration) -> dict   # spends alpha first, then grants one attempt (AN-8)
  sealed_evaluation()          -> dict | None  # the latest claim on record
  sealed_guarantee: str                        # what this backend does and does not guarantee
```

The backend states in `sealed_guarantee` what it guarantees; reports and `--json` results quote it verbatim. The
`TrustBackend` of the full design is `KeeperTrust` (mode `keeper`), whose requests go over a local socket to the
keeper, a daemon under its own OS user (§18.9). **Step 1 ships `InProcessTrust`** (mode `in_process`), whose
`sealed_guarantee` is "unsealed (step 1): the operator process can read the sealed items, and every stage can read
and rewrite the trust records and the attempt log". It splits, hashes and records through this interface, but it does
not protect the sealed part, the registrations, the ledger or the attempt log from the process that runs the stages
and does not run the candidate in an isolated container. It stays, with `FixedAlphaLedger` (§18.5), for tests and for
users without a keeper. Signing and verifying records belong to the keeper (AN-14) and are not part of the
`InProcessTrust` path. A result on `InProcessTrust` therefore shows the rule logic and carries no claim that an
adversarial agent could not have read the sealed items or rewritten the records; the report of a project run on
`InProcessTrust` says so in its known limits.

- **AN-6 (intake and seal).** `intake_seal` runs before any agent or LLM decision sees data contents. It hashes the
  data, splits it deterministically (seeded by the data hash) into a training part and a sealed part, and passes on
  only the training part, the sealed manifest hash and size, the label or answer-type distribution and schema-only
  samples (no item content). Data without a verifiable answer or label per example are refused with the reason (a
  scenario pack that declares `label_policy: "none"` takes items without a label under AN-40, revision 31); a
  label is a text, a number, an object or a list (a list carries a set-valued answer, as `set_f1` scores it, §18.4).
  The same data and seed give the same split. When the sealed part is smaller than the registered power plan needs,
  the stage reports plainly, before any training, that the gate will most likely be INCONCLUSIVE and how many more
  labelled examples would make it conclusive; margin and alpha are not relaxed. Synthetic examples may enlarge the
  training part only, are generated from the training part alone, and are counted in the report. Under the keeper the
  split runs in the keeper, the sealed part never reaches the project, and the power plan uses the keeper's planning
  alpha (§18.5, §18.9, AN-16). A project whose pack declares `training_data: "reference"` does not split: the keeper
  seals the whole sealed-item file and the report makes no claim that the training side never saw it (AN-42, §18.13.5).
- **AN-7 (preregister and metric confirmation).** `preregister` writes the registration before training: base model,
  scenario pack, evaluator and its version, deciding metric and direction, margin, alpha (the ledger's; under the
  keeper the fixed planning alpha of §18.5, while each attempt's test level alpha_j is set by alpha-investing),
  sealed item-set hash. The base model is recorded in the optional registration field `base_model:
  {"model_ref_sha256": "sha256:<64 hex>"}` (the hash of the base model reference), with the scenario pack and the
  generator that serve it; a base model reference that names no generator an installed scenario pack serves is
  refused here, before anything trains, and `evaluate_sealed` refuses a baseline whose reference hash differs from
  the registered one. Registrations without the field are unchanged. The metric comes from the scorer library
  (§18.4); the driver proposes one scorer, a direction and a margin, and nothing trains until the user confirms or
  changes it. In step 1 the confirmation is the decision flag `metric_confirmed` that whoever runs the stage sets;
  there is no separate channel to the user, and the report lists this in its known limits. Under the keeper the
  confirmation is a signed record the keeper makes (AN-18). After the confirmation any change is an amendment and
  marks the result `post_hoc` (§3.7); a `post_hoc` result cannot produce a PASS headline. The training reward may
  differ from the deciding scorer and the report states both. Under the keeper a project's registration holds one superiority clause (revision 30) and,
  since revision 31, at most two guard clauses (AN-41, §18.13.4): a project registers no `equivalence` clause and no
  second superiority clause, and the regression sets' non-inferiority tests and the closing test are a campaign's own
  (§18.12.2).
- **AN-8 (`evaluate_sealed` isolation and the alpha spend).** `evaluate_sealed` feeds the sealed items to the
  candidate and hands only the per-item records to the scorer; no other output leaves it, so neither the candidate
  nor agent-written code can carry sealed items out or forge records. Each sealed evaluation spends alpha first:
  before it scores any item, `evaluate_sealed` claims an attempt through the backend (`claim_sealed_evaluation`) for
  the candidate's model reference hash and the registration; the backend asks the `AlphaLedger` (§18.5) for the
  attempt's alpha_j, records the claim with alpha_j, and only then scores. No candidate is scored on the sealed set
  without a spend, because scoring several trainings on the sealed set and gating the best would select on the test
  data without spending alpha. Within a project attempts differ only in the candidate, and the baseline is scored
  once per sealed set and reused. A done `evaluate_sealed` whose inputs are unchanged is reused, not run again. A
  model reference must content-address its weights (for example carry their hash), so that a reference that did not
  change names the same weights; this is not checked, so after a retrain behind an unchanged reference (a mutable
  checkpoint path) the gate records may describe weights the reference no longer points to, and the report says so in
  its known limits. Under the keeper (§18.9) the keeper alone holds the sealed items, runs the registered generator
  of an installed scenario pack (a per-item generator in its own process, a batch generator in its inference
  container, §18.10), scores, and keeps the per-item records; the driver receives only
  each attempt's status (PASS, FAIL, INCONCLUSIVE or MISSING) and the alpha spent and earned, never per-item results, which
  would let an agent hill-climb on the sealed set across attempts. On `InProcessTrust` the ledger is
  `FixedAlphaLedger`, which grants one attempt, so once the claim exists every further scoring is refused, for
  another candidate and for the same model reference alike, and a new test needs new sealed data; `InProcessTrust`
  states through `sealed_guarantee` that the isolation is not enforced, and the rule is tested there on the record
  flow (records in, no item content out) and on the claim, not on isolation.
- **AN-9 (gate on the sealed records).** `gate` decides on the records of the attempt's sealed evaluation and the
  registration, by the existing gate path (§3), at the alpha_j the `AlphaLedger` granted that attempt. Under the
  keeper the keeper computes the gate, since the per-item records stay there, and writes and signs the gate record;
  the driver-side `gate` stage is a request to the keeper and copies the signed result into the project. `gate`
  refuses a registration that was amended after training began unless the result is marked `post_hoc` (a change of
  the registration after the first sealed attempt is such an amendment, so every later result is `post_hoc`), a
  records set whose hash differs from the registered item set, and an attempt for which the `AlphaLedger` refuses
  (§18.5). A granted attempt always settles: an attempt that crashes, or a gate result of MISSING or INCONCLUSIVE,
  counts as not passed and costs its alpha, so a retry is never free. An attempt still open when the keeper restarts
  is gated normally if its complete per-item records are stored, and settles as not passed if they are missing. A
  PASS ends the project's attempts: a later `evaluate_sealed` on that project is refused, so a later FAIL can never
  hide a PASS. Every attempt, including a refused one, is appended to the attempt log (a refused one with its rule
  and reason); the alpha an attempt was granted is in the `AlphaLedger`'s entries, and an attempt refused before the
  grant spends none.
- **AN-10 (report from records).** `report` writes from records only: the headline gate result (PASS, FAIL or
  INCONCLUSIVE, effect and interval in the metric's units, power), which is that of the project's PASS attempt if
  there is one and else that of its latest attempt; every gate attempt with the alpha spent; every `evaluate_sealed`
  and gate attempt in the attempt log (refused ones included); and the known limits. On `InProcessTrust` the known
  limits are `sealed_guarantee`, that the alpha is per project in step 1, that the metric confirmation is the
  `metric_confirmed` flag, that a model reference must content-address its weights, and the number of
  `evaluate_sealed` attempts. Under the keeper, the keeper builds `report.json` from its own records and signs it,
  the driver-side `report` stage is a request to the keeper that copies the signed report into the project, the
  report carries the keeper's key fingerprint, and the report closes the sealed set (AN-16); its known limits are
  `KeeperTrust.sealed_guarantee` (§18.9), that the original data file is the user's and stays readable to anything
  running as the user, the intake and registration oracles (§18.9, AN-16), that the metric confirmation records the
  owner uid and not that a human typed it (AN-18), that a model reference must content-address its weights, the alpha
  rule with its mFDR guarantee and the assumption that guarantee rests on (§18.5), and the number of sealed
  evaluations. `report` verifies every signature it reads and refuses on a bad one (AN-14). Step 1: not
  yet: what was trained, failures and preemptions beyond those attempts, generated text (step 1 generates none:
  `report.md` is rendered from `report.json` alone, and a rendering that differs is refused) and the rule that a
  generated summary may quote only numbers present in the records. The deliverable is the model files (the last cut,
  or the base if nothing passed), a model card and the report; step 1: not yet, it delivers the report only.

### 18.4 Scorer library

The deciding metric comes from a library shipped with gatedtrain (`gatedtrain.ainative.scorers`); each scorer has an
evaluator id, a registered code hash, a direction and a planning standard deviation. The gate tests the per-item
difference of the candidate's and the base model's scores, so for power planning at intake the library supplies, per
scorer, a planning standard deviation of that paired difference. For a 0/1 scorer such as `exact_match` it is the
bound for two independent 0/1 scores at p = 0.5: each has the largest standard deviation of a 0/1 score, 0.5, so the
difference has sqrt(0.5^2 * 2) = sqrt(0.5), about 0.71. A scorer with values in [0, 1] has the same bound, since such
a score's standard deviation is at most 0.5. Positively correlated arms have a smaller standard deviation, so the
plan does not under-size the sealed part for them.

| Scorer | Evaluator id | Score of one item | Direction | Planning SD |
|---|---|---|---|---|
| `exact_match` | `exact_match.ainative@0.1` | 1 when the prediction equals the label, else 0 | higher is better | sqrt(0.5) |
| `numeric_match` | `numeric_match.ainative@0.1` | 1 when \|prediction − label\| ≤ max(`rel_tol` · \|label\|, `abs_tol`) (both parameters default to 0), else 0; the label is a finite number | higher is better | sqrt(0.5) |
| `normalised_match` | `normalised_match.ainative@0.1` | 1 when both strings are equal after Unicode NFKC, case folding and whitespace collapse, else 0 | higher is better | sqrt(0.5) |
| `set_f1` | `set_f1.ainative@0.1` | F1 of the prediction's and the label's elements, in [0, 1]; the label is a list | higher is better | sqrt(0.5) |
| `field_f1` | `field_f1.ainative@0.1` | F1 of the top-level (field, value) pairs, in [0, 1], for extraction; the label is an object | higher is better | sqrt(0.5) |

Every library scorer gives 0 to a prediction that is not canonical JSON; that applies only to a prediction passed to
a scorer. Under the keeper a generator return value that is not canonical JSON never reaches the scorer: it is a crash
of the attempt (AN-9), which settles as not passed and costs its alpha.

- **AN-17 (scorer library and pack scorers by reference).** `preregister` takes the deciding scorer by name, from the
  library first and then from the installed scenario packs, with its parameters. Volumetric IoU and the scorers of
  the existing recipes are not reimplemented: a scenario pack registers them by reference (evaluator id, code hash,
  planning SD, direction, range). An unknown scorer name, a pack scorer named like a library scorer, a pack scorer
  whose code hash differs from its code, and an unknown, non-finite or negative scorer parameter are refused. Intake
  sizes the sealed part with the planning SD sqrt(0.5), since the scorer is chosen later, at `preregister`;
  `preregister`, and the keeper when it registers, refuse a scorer whose planning SD is larger than the one the
  sealed set was sized for. A sealed label the chosen scorer cannot take is refused at registration, before any alpha
  is spent, with a count and never a label.

### 18.5 Alpha budget and the `AlphaLedger`

Every gate attempt against the sealed set spends from an alpha wealth: a project's on `InProcessTrust`, the sealed
set's under the keeper. The interface is:

```
AlphaLedger
  planning_alpha               -> float        # the alpha intake plans power with
  available()                  -> float        # alpha still available to the next attempt
  spend(attempt_id)            -> float        # alpha granted to this attempt; refuses when none is available
  record(attempt_id, passed)   -> None         # settles the attempt in the log
  entries()                    -> list[dict]   # the attempt log
```

**Step 1 ships `FixedAlphaLedger`:** alpha 0.05 and one attempt; its planning alpha is 0.05. `spend` grants 0.05 to
the first gate attempt and refuses every later one; `record` only settles the attempt in the log and earns nothing
back, and `entries` lists every attempt. It guarantees that a project's one sealed test is made at the alpha the
ledger grants and nothing about repeated testing, because repeated testing is not allowed at all: the gate runs once
and `evaluate_sealed` scores one candidate per project (AN-8). In step 1 the alpha is per project: a new project on
the same data would get a fresh alpha and the same sealed split, so its test would not be independent of the first; a
new test needs new sealed data, and the report says so in its known limits. It stays for tests and for users without
a keeper.

**The keeper ships alpha-investing (Foster-Stine).** `KeeperAlphaLedger` asks the keeper, which keeps the wealth
keyed by the sealed set id, so a new project on the same data shares the wealth. The initial wealth is
W0 = 0.05 * (1 - 0.05) = 0.0475; attempt j bids alpha_j = W_{j-1} / 2, capped at W_{j-1} / (1 + W_{j-1}), the bid
whose cost is the whole wealth, so that a bid never costs more than the wealth (the cap binds only above a wealth of
1, so every number below is unchanged; W = 3 bids 0.75 and a non-pass costs 3); a FAIL, INCONCLUSIVE, MISSING or
crashed attempt costs alpha_j / (1 - alpha_j); a PASS earns the payout 0.05; the keeper refuses an attempt when
alpha_j < 0.005 (too small for a meaningful test). For example, three attempts from W0 that do not pass bid 0.02375,
about 0.0116 and about 0.0057, and a fourth would bid about 0.0028 and is refused; a PASS on the first attempt leaves
the wealth at 0.0975. Guarantee: mFDR at level 0.05 (marginal false discovery rate over the attempts on a sealed
set), stated in the report. The report's known limits state the assumption it rests on: each test is valid given the
earlier outcomes; the sealed items are reused across attempts and only each attempt's status is revealed. This is a
stated limit, not a weaker guarantee. The power plan at intake under the keeper always uses the first bid at the initial
wealth, W0 / 2 = 0.02375 (`planning_alpha`), a fixed number so that sizing does not depend on the wealth, which
depends on the set; this is smaller than step 1's 0.05, so sealed sets come out larger for the same margin. The gate
uses alpha_j exactly as step 1 uses the ledger's alpha.

- **AN-15 (alpha-investing ledger).** The keeper grants an attempt its alpha_j by the rule above before anything is
  scored (AN-8), records the grant and the settlement as signed ledger entries, and settles every granted attempt
  (AN-9). It refuses an attempt when alpha_j < 0.005, with the fix that a new test needs new labelled data. Claims on
  one sealed set are serialised: when two projects claim at the same moment, the second bid is computed from the
  wealth after the first attempt settles, so no wealth is spent twice. A ledger replayed from its entries in order,
  from W0, reproduces every bid; an entry whose alpha is not the bid of the replayed wealth is refused.

### 18.6 Drivers, budget and checkpoints

A driver (an external agent or a built-in orchestrator) walks the pipeline spec and writes the same project
records, so a project started by one can be continued by the other. The user approves a GPU-hours and LLM-spend
budget at the start; inside it the driver needs no approval, and the user is asked only when the budget would be
exceeded, when the metric is chosen (AN-7, always once), when the data are too small for a conclusive gate (AN-6),
or when the goal is ambiguous enough that two packs would build different models. For the AI-native path the local
backend executes jobs itself (the launch rules, the preemption and attempt records, retries within budget):
gatedtrain starts processes on the AI-native path only (the local backend and the keeper's inference container); the
`ext-*` commands keep printing commands. The budget and the approvals are cooperative, not a guarantee against the
agent (§18.10). The drivers are not part of step 1; the local backend is defined in revision 25 (§18.10).

### 18.7 Open after revision 31

- **Decided in revision 23 (step 2):** the keeper (§18.9), signed records verified by `report` and `verify` (AN-14),
  the alpha-investing rule and its false-discovery guarantee (§18.5, AN-15), and the scorer library of §18.4 (AN-17).
- **Decided in revision 25 (step 3a):** rootless Docker for the user and the keeper with the printed host setup
  (AN-20), the detection of rootful Docker access by the user's account and the downgraded guarantee (AN-21), the
  launch rules on a rootless host (EXT-263), the local backend with its job records, GPU accounting, budget and retries
  (AN-22 to AN-24), batch generators run in the keeper's inference container (AN-25), and how model files reach the
  keeper: a hand-off directory the keeper user can traverse, from which the keeper copies and hashes them (§18.10).
- **Decided in revision 27:** the keeper's mode is an observed fact, signed into the records and never an option
  (AN-27); the project's policy `require_keeper_mode` (AN-28); the client's kernel attestation of the listener (AN-29);
  `setup keeper` defaults to a same-user keeper that needs no sudo (AN-30, AN-31); `setup check` names the outside
  prerequisites (AN-32, AN-33); the setup layout file (AN-34); the accepted images are an image lock with provenance in the report (IMG-1 to IMG-9,
  §18.11).
- **Decided in revision 29:** the eval tree of a same-user keeper is built by a printed user-level script and checked by the keeper's own rule (AN-36); a sudo-free eval tree for a separate-user keeper is not provided.
- **Decided in revision 30:** campaigns (§18.12, AN-37): a keeper object that runs several rounds against the sealed sets S,
  C and R with the person's confirmation and per-round approval, the confirmed decoding mode, the campaign's keeper mode,
  the signed report and `campaign verify`; an ordinary project registers a superiority clause only (AN-7).
- **Open in revision 30 (campaigns).** The driver does not yet set a per-round GPU budget on the round project (the
  hours left, capped at 1.5 times the round estimate, campaign design §5.10, the maintainers' record, not published); the keeper's reserve rule uses the
  driver-reported GPU hours, which are cooperative, and a refused report of them is a warning only. The keeper's default
  split of the GPU budget (0.8 and 0.5 hours at the plan's anchors) knows no scenario pack, so the
  person takes the round and closing estimates from the pack. Every campaign test arm runs under the generator's time
  limit (1,200 s per arm when the pack declares none; a longer one only when it fits the keeper's wait, at most (3,300 s
  less the GPU wait) / 2 per arm); in a greedy test campaign an arm was killed at 1,211 s, when a trained model ran 1.4 to 1.8 times slower than its base model and a root job was also running on the same GPU (when it started and how much it slowed the arm were not measured), so the sets and the decoding must be planned for a slower trained model and a shared GPU. The GPU hours the agent sees include the keeper's own time on the
  regression sets, so a round that failed on S can be told from one that failed on R (§18.12.3). The separate-user
  guarantees of campaigns were tested only in process or with injected kernel answers, never with a real second OS user
  and keeper.
- **Decided in revision 31 (a draft that no release implements):** five opt-in capabilities of a scenario pack (§18.13):
  generator assets (AN-38), sampler kinds (AN-39), label-free items with a fixed "no ground truth" sentence and the person's
  confirmation per project (AN-40), guard clauses (AN-41) and training data by reference (AN-42).
- **Decided in revision 35:** the owner's decision of 2026-12-08 that a guard registration is also refused when the largest
  cluster holds more than a cap share of the sealed items (the cap is 12%, from the cap table);
  the three cluster refusals are one count-free text; the one-clause `clauses` form, the resolution declaration and the slow
  oracle are written as mechanisms; deltas 15 to 31 of the implementation are absorbed (table "Revision 35 changes").
- **Decided in revision 34:** the owner's decision of 2026-12-07 that a guard registration is refused below 25 effective
  clusters, on top of `min_clusters` 30 (§18.13.4); the deviations of the implementation's deltas 15, 18, 19, 20 and 22
  from revision 33 are absorbed (table "Revision 34 changes" in the overview).
- **Decided in revision 33:** the owner's decision of 2026-12-07 (guard clauses use the studentized cluster interval with
  `min_clusters` 30 and the BCa wording is withdrawn); the implementation's design deltas and the reviews of its first
  commits are folded into §18.13 (table "Revision 33 changes" in the overview); `MAX_OVERLAP_KEYS` 200,000 and
  `MAX_OVERLAP_KEY_BYTES` 16 MiB.
- **Decided in revision 32:** the gaps that the first implementation of AN-38 and AN-39 found in revision 31 (05 §18.13; table "Revision 32 changes" in the overview).
- **Open in revision 31.** (1) Campaigns do not use the five capabilities: a campaign refuses a pack that declares any of them, and its
  regression and closing registrations keep their single clauses. (2) Code that a model or an
  agent writes and that a stage would execute (a model's program run in a fixed, hash-pinned executor; agent-written rewards
  or converters behind a human review) is outside this revision and needs its own design, review and revision; no rule id is
  reserved for it (AN-43 and above are free). (3) The generator's time limit (AN-25) and the 64 MiB limit of the intake file
  (AN-6) are unchanged; whether a diffusion, video or simulator generator fits the time limit is unmeasured. (4) The joint
  power of guard clauses is the product of the clauses' powers (§3.5), exact only for independent clauses, and the
  size of a clause at a small alpha_j was simulated for the recipe's structure only (§18.13.4: 0.9 to 1.3 times alpha_j through the gate over accepted sets with a largest cluster of at most 12%, about 1.06 on
  average; about 1.3 on average and up to 1.7 for heavy-tailed scores); bounded scores, correlated clauses and other n are not
  simulated, the cluster labels are the data's, the degrees-of-freedom share of the plan (0.85) is a fitted constant with a
  deviation of 0.019, and the implementation carries the simulation as a slow test of its own gate (§18.13.4). (5) An asset is hashed when the keeper starts and its
  ownership and stat fingerprint are checked before each run, so a same-user keeper does not hold an asset back from the user's own account (AN-27);
  the cost of hashing a large asset is unmeasured. (6) The overlap check of AN-42 finds exact key matches only, is a membership oracle for the sealed items, and a reference project has no claim about what training read. (8) **Open owner decision: heavy-tailed scores.** The cap and the cluster rules do not fix the size of a guard
  or superiority clause for heavy-tailed scores (about 1.3 times alpha_j on average, up to 1.7); no rule is written. The options,
  each needing its own simulation over heavy-tailed laws and its own power cost, are a test at the gate on the observed paired
  differences (a bound on their sample kurtosis, the clause INCONCLUSIVE above it) and a more robust interval (a wild cluster
  bootstrap-t, a winsorized mean or a jackknife standard error); the signed limit states the range meanwhile. (7) Before
  any implementation of AN-38, AN-40 or AN-42 an independent review with an attacker's view is required, and one by a
  statistician for AN-41; the maintainers approve each rule.
- **Step 3b:** the text scenario pack, the GPU end to end through `gatedtrain project`, and one recipe smoke re-run
  under the rootless rules.
- **Later steps:** the MCP server and the orchestrator (step 4); a hosted keeper; several hosts; installing the
  keeper as a service on Windows or macOS; key rotation; a second channel for the metric confirmation (AN-18); the
  second scenario pack. After revision 27: a keeper on another machine (the strongest sudo-free option: a transport and
  an authentication that does not rest on a peer uid); a third, weaker-than-separate mode that encrypts the same-user
  keeper's key and sealed data at rest under a passphrase held only in the keeper's memory, which would need its own
  observed mode name and guarantee text; a host-level default for `--require-keeper-mode`; moving the scenario packs
  from their own image lists to the image lock.

### 18.8 Rule index

| Rule | Subject | Section |
|---|---|---|
| AN-1 | `--json` result shape | §18.1 |
| AN-2 | Project store | §18.1 |
| AN-3 | Stage protocol | §18.2 |
| AN-4 | Pipeline trust order | §18.2 |
| AN-5 | Idempotent and resumable stages | §18.2 |
| AN-6 | Intake and seal | §18.3 |
| AN-7 | Preregister and metric confirmation | §18.3 |
| AN-8 | `evaluate_sealed` isolation; each sealed evaluation spends alpha first (isolation not enforced on `InProcessTrust`); a batch generator runs only in the keeper's inference container | §18.3, §18.9 |
| AN-9 | Gate on the sealed records at alpha_j; a granted attempt always settles; malformed predictions are a crash | §18.3, §18.9 |
| AN-10 | Report from records (built and signed by the keeper); the `compute` block | §18.3, §18.9 |
| AN-11 | Project commands | §18.1 |
| AN-12 | Keeper protocol and peer credentials | §18.9 |
| AN-13 | Keeper environment and model file formats; the keeper's copy of the model files; the inference environment | §18.9 |
| AN-14 | Signed records, the trust anchor and `verify` (exit 1 on rootful access) | §18.9 |
| AN-15 | Alpha-investing ledger | §18.5 |
| AN-16 | Sealed items tracked one by one; a report closes the sealed set | §18.9 |
| AN-17 | Scorer library and pack scorers by reference | §18.4 |
| AN-18 | Metric confirmation record | §18.9 |
| AN-19 | `setup keeper` and `setup guide` print, never run (with the keeper's inference options; an eval tree is owned by the keeper's uid or root; the guide fills a pack's pipeline file from discovered facts only) | §18.9 |
| AN-20 | `setup host` prints one root script and runs nothing (its requirements validator is shared with AN-36) | §18.10 |
| AN-21 | Rootful-access detection and the downgraded guarantee | §18.10 |
| AN-22 | Local backend jobs: shared launch rules, submit, status, logs, cancel, artifacts, hand-off, job records | §18.10 |
| AN-23 | GPU accounting, budget, retries, GPU wait and the GPU log row | §18.10 |
| AN-24 | Stage access to the backend (`ctx.backend`; only `needs: gpu` stages submit GPU jobs) | §18.10 |
| AN-25 | Batch generators and the keeper's inference container | §18.10 |
| AN-26 | Greedy decoding: the control-seed determinism check | §18.10 |
| AN-27 | The keeper's mode is observed (never an option), signed into the records, sticky and only weaker; the mode line on every surface that states a result; report `schema_version` 3 | §18.9 |
| AN-28 | The registered policy `require_keeper_mode` and its enforcement by the keeper and `verify` | §18.9 |
| AN-29 | The client's kernel attestation of the keeper's listener, for the reader's account and the project-owning account; a contradiction is refused; no claim upgrades a result; the offline mode is as stated by the key holder (`mode_basis`); mode unknown | §18.9 |
| AN-30 | An option that belongs to the other setup mode is refused (`--user`, `--venv` with the same-user setup) | §18.9 |
| AN-31 | `setup keeper` prints one user-level script for a same-user keeper by default (`set -e`, stops on a bad directory); never runs it | §18.9 |
| AN-32 | `setup check`: the outside prerequisites, read-only, each with its owner and fix | §18.9 |
| AN-33 | `setup check` exit codes and output | §18.9 |
| AN-34 | The setup layout file: schema, precedence, the recorded source of each value, refusals (including non-printable characters); scopes host, separate-user, same-user and eval-tree | §18.9 |
| AN-35 | The keeper's owner-side options (GPU wait, busy threshold, eval interpreter), recorded in the signed environment record | §18.9 |
| IMG-1 to IMG-4 | The image lock and the owner's image config: schema, validation, trust of the file, precedence, no widening from the environment | §18.11 |
| IMG-5, IMG-6 | `gatedtrain image list`, `check` and `add` | §18.11 |
| IMG-7 to IMG-9 | Image provenance in the report, the keeper's own check, and `verify` | §18.11 |
| EXT-263 | The launch rules on a rootless host (`rootless = true`) | §18.10 |
| AN-36 | `setup eval-tree`: the same-user keeper's eval tree built by a printed user-level script (no sudo), checked by `--check` with the keeper's own rule (AN-13) | §18.9 |
| AN-37 | Campaigns: the arguments, the confirmation and per-round approval, the admission of a round, the waivers, the sets and the report (also AN-6 to AN-8, AN-10, AN-12, AN-14 to AN-18, AN-21, AN-26 to AN-29) | §18.12 |
| AN-38 | Generator assets: read-only directories mounted at `/assets/<name>`, an owner-side asset lock with provenance, the keeper's ownership and manifest check, `generator_assets` and `environment_sha256` in the registration and in the baseline cache key (also AN-7, AN-8, AN-13, AN-25) | §18.13 |
| AN-39 | Sampler kinds: a pack-declared closed key set with types and bounds, hashed into the registration; `seed_free` (AN-26's control-seed check) or `sampled` (also AN-7, AN-26) | §18.13 |
| AN-40 | Label-free items: the pack's `label_policy` and statement, intake and registration in both directions, the fixed "no ground truth" sentence in the person's per-project confirmation and in the report; the scorer's own statement (also AN-6, AN-17, AN-18) | §18.13 |
| AN-41 | Guard clauses: one superiority clause and up to two non-inferiority guards in the `clauses` form, confirmed by the person under a pack-declared ceiling, the studentized cluster interval, at least 30 clusters, 25 effective clusters and a capped largest cluster, the framework's clause fields, the clause set bound at every grant, combined by `and` at alpha_j, the driver sees PASS, NOT_PASSED or CRASHED (also AN-7, AN-8, AN-15, AN-18) | §18.13 |
| AN-42 | Training data by reference: a manifest of a user-owned directory, a sealed-item file only, the keeper's exact-key overlap check, public items by the pack's declared hash (also AN-6, AN-10, AN-16) | §18.13 |
| EXT-264 | The host file's owner-side settings (smoke GPU-memory bound, GPU-hour ceiling, layout keys, pack tables), bound by the host configuration hash | §18.10 |

### 18.9 The keeper (revisions 23, 25 and 27)

The keeper makes the seal hold against an agent that runs as the user with a shell, when it runs in separate-user mode
(revision 27 adds the same-user mode, which follows the procedure but does not seal anything from the user's account:
see "Keeper modes" below). In separate-user mode the agent cannot read sealed
items, cannot edit a registration, claim, ledger entry or gate record without detection, and cannot get sealed
evaluations without spending alpha. It is Linux only (Unix socket, `SO_PEERCRED`).

**Process and protocol.** `gatedtrain keeper serve --state DIR --socket PATH --owner-uid UID` runs the keeper, a
daemon (under its own OS user in separate-user mode, under the owner's in same-user mode) that alone holds the sealed items, the registrations, the sealed-evaluation claims and
per-item records, the alpha ledger and an Ed25519 signing key. Its state directory has mode 0700 and is owned by the
keeper user. Drivers reach it over a local Unix socket: `KeeperTrust` and `KeeperAlphaLedger` implement the
`TrustBackend` and `AlphaLedger` interfaces as requests to it, the stage machine is unchanged, and `evaluate_sealed`,
`gate` and `report` become requests to the keeper, which scores, computes the gate and builds the report.

- **AN-12 (keeper protocol and peer credentials).** One JSON request per line, `{"op": ..., "project": ..., "args":
  {...}}`, gets one JSON response `{"ok": bool, "result": ..., "problems": [...]}` with the problems in the AN-1
  shape (`rule`, `field`, `message`, `fix`). The socket accepts only peers whose `SO_PEERCRED` uid is the owner uid
  (the user) or the keeper's own uid. Requests are size-capped; a line over the cap, a line that is not a JSON
  object, an unknown op or a peer that sends nothing gets one problem response or a closed connection after a
  timeout, and the keeper keeps serving the next client. Every op is idempotent or guarded by an atomic claim, as in
  step 1. A second keeper on the same state directory refuses to start. The keeper derives everything it stores from
  its own state; it never follows a path the driver supplies except to read the candidate model files and the
  training-side records it needs, which it hashes on read. No response, record, log line or error message contains a
  sealed input or label; an exception raised by pack code is reported by its class name only.
- **AN-13 (keeper environment and model file formats).** The keeper runs only code the user's account cannot change,
  because code running as the keeper user can read every sealed set and the signing key. It never imports from the
  user's environment but from its own virtual environment with gatedtrain and the scenario packs installed at pinned
  versions; `setup` (AN-19) makes that environment root-owned. The start-up check accepts code owned by root or by
  the keeper's own uid; a keeper-owned environment is therefore not writable by the owner uid only when the keeper
  runs under its own user, and in same-user mode, where the keeper's uid is the owner's, the owner can
  change it (the same-user guarantee says nothing is sealed). The check accepts the owner's own files there, since
  the owner is the keeper. At start the keeper records the distributions it runs
  (gatedtrain, the scenario packs and gatedtrain's runtime dependencies) and their file hashes in a signed
  environment record, and it refuses to start when its code or environment can be written by a uid other than its own
  or root, when its state directory is open to other users, or when the socket's directory can be written by a uid
  other than its own or root (that uid could replace the socket and answer drivers in the keeper's place). Model files are read as data only: formats that run
  code on load (pickle-based checkpoints) are refused, before any alpha is spent. Revision 25: the allowed model file
  suffixes are `.safetensors`, `.json`, `.jsonl`, `.txt` and `.jinja` (a chat template, which is text). Before the
  grant the keeper copies each file a model reference lists (`files`) into its own state: it opens the file without
  following a link, accepts a regular file only, checks that the opened file is the path it checked and lies outside
  its state, streams it into a new keeper-only file while hashing, and refuses (AN-13) a hash other than the listed
  one, two files with one base name, or a file it cannot open (fix: put model files under a directory the keeper user
  can traverse, such as the hand-off directory of §18.10). The generator, per-item or batch, receives only the copy,
  so the hash in the claim is the hash of what runs; a refusal there spends nothing, and the copies are removed after
  the arm is scored, on every other exit path and when the keeper starts. A keeper started with an inference image
  (§18.10) adds to its environment record the image ID, each eval tree with its file hashes and the Docker CLI's
  hash, and refuses to start when its daemon reports another ID for the image, when an eval tree holds a node owned by
  a uid other than root or its own, writable by another uid, or a link that resolves outside the configured eval
  trees, when the Docker CLI or `nvidia-smi` it calls by absolute path fails the same ownership check, or when its
  Docker daemon is not rootless or its socket is not owned by the keeper uid under a directory of mode 0700 (it waits
  up to 60 s for that socket at start, since the keeper user's daemon may start after the keeper).
- **AN-19 (`setup keeper` and `setup guide` print, never run).** `gatedtrain setup keeper --mode separate-user [--user gatedtrain-keeper]` prints the
  privileged commands (create the keeper user, the state directory and the socket directory, the root-owned virtual
  environment with its pinned installs, and a systemd unit), the check command and the command that prints the
  keeper's key fingerprint for the user to keep out of band (AN-14); the user runs them with sudo once. gatedtrain
  never runs sudo, and `setup` writes nothing. Revision 27: the default mode is `same-user`, whose commands need no
  sudo (AN-30, AN-31 below); the separate-user output is the one described here. A path holding `%`, `$`, whitespace, a quote or a backslash is refused,
  since systemd rewrites or splits those in the unit's `ExecStart=`, and so is a path with a non-printable character. Revision 25: `setup keeper` also takes the
  keeper's inference options, `--inference-image ID` (`sha256:<64 hex>`), `--eval-tree DIR` (repeatable; a tree owned by the keeper's uid or root and writable by no one else, AN-13; in same-user mode
  AN-36 builds one without sudo) and
  `--docker-host URL`, and prints them into `ExecStart=`; the host script of `setup host` (AN-20) writes the same
  serve command into a unit drop-in, which also orders the keeper after the keeper user's service manager
  (`After=` and `Wants=user@<keeper uid>.service`). Revision 32: `gatedtrain setup guide` is the same kind of command. It prints the
  ordered next steps for the host it observes and a scenario pack's pipeline file with the parameters that can be
  discovered filled in, and it runs and writes nothing: it reads the host through a probe, a missing image is a `docker
  pull` line and a missing environment is a step for the person to run. A parameter is filled only from a fact the guide
  was given or read (a base-directory argument, an image reference that the user's own rootless daemon holds, the host
  file's per-pack runtime directory, the interpreter tree that a runtime environment's own configuration names); it has
  no defaults, widens nothing, and an image must be digest-pinned. Each value is checked and written as a quoted string,
  so no value can add a key or a line to the file, and the filled text is parsed again and must equal the original with
  exactly the discovered values replaced, else the guide refuses.

- **AN-27 (the keeper's mode is observed; revision 27).** There are two modes, `separate_user` and `same_user` (prose:
  separate-user and same-user mode); no other value exists, and no option, environment variable or project file states
  one. The keeper derives the mode from facts it reads: it is `separate_user` only when its effective uid is not the
  owner uid it serves, its state directory belongs to its own uid and is closed to group and others, and the uid of the
  peer of the connection is not its own; any failed condition gives `same_user` (fail toward the weaker mode, as AN-21
  does). The last condition makes a process an agent starts as `keeper serve --owner-uid <another number>` `same_user`
  for the peer that reaches it with that process's own uid: `--owner-uid` names who may connect (AN-12), it does not
  define the mode. The mode is recorded in the keeper's signed environment record (with the facts that led to it, but
  not the peer uid) and in every signed registration, claim and report as `keeper_mode`, and `hello` states it
  (`keeper_mode`, `mode_facts`, `modes_seen`; the earlier boolean `same_user` stays and equals `keeper_mode ==
  "same_user"`). The keeper records each mode it served a sealed set in (`mode_seen`, once per mode, with the time of
  the first); a set only ever gets weaker: once served in same-user mode its mode stays `same_user`, so a restart under
  a stronger observation never upgrades it, and a set served in both modes says so in its report. The report moves to
  `schema_version` 3 and adds `keeper_mode` (the set's effective mode), `modes_seen`, a `keeper_mode` per attempt and
  `require_keeper_mode`. The report schema versions are defined once, in one place in the code: 2 is the legacy
  version (written before revision 27) and 3 the current one, which is the only one the keeper writes; `verify` and the
  driver accept both, and a version 2 report's mode is read from its signed guarantee text. A version 3 report whose `keeper_mode` is not a mode or contradicts its guarantee text is
  refused (AN-14). Every command that states a result of a keeper project names the mode (the mode line, and `keeper_mode`
  in the JSON data): `keeper fingerprint`, `project create --keeper` (before any data is taken in), `project plan`
  (the intake plan qualifies "will be sealed" in same-user mode), every stage of `project run`, `project status`,
  `keeper confirm` (before the sentence), `report.md` (first line), `project report` and `verify`. In same-user mode
  `project run`, `project status`, `project plan`, `project create` and `project report` also add a mode entry to the
  JSON `warnings`, and a PASS headline or gate line carries the
  qualifier "same-user keeper: procedure followed; sealed data not protected from the user's account"; no surface
  words a weaker mode like a stronger.
- **AN-28 (the registered policy `require_keeper_mode`; revision 27).** `project create --require-keeper-mode
  {any,separate-user}` (default `any`) is passed to `open_project`, stored with the project, copied into the signed
  registration and the report, and fixed at the first `open_project` of the project: a later open with another value is
  refused. A keeper that is in same-user mode refuses a `separate_user` requirement at `open_project` (nothing is
  stored), and the CLI refuses early on the bound keeper's claim. The keeper refuses `register`, `evaluate` and `gate`
  when the effective mode (the weakest of the set's recorded modes and the observation for this peer) is weaker than
  the requirement (a rule the agent cannot bypass in separate-user mode; in same-user mode it is cooperative like
  everything else there). `verify` exits 3 on a result whose evidence shows a mode weaker than the registered
  requirement, also under `--accept-mode`. A relaxed policy is visible: the registration and the report state it.
- **AN-29 (the client's kernel attestation; revision 27).** A client that connects (the driver, `verify`) asks the
  kernel for the credentials of the process that listens on the other end of its own connected socket (`SO_PEERCRED`
  on the client's socket, which Linux answers with the listener's). The effective mode of the client's view is
  `separate_user` only when the keeper claims it and the listener's uid differs from the reader's own uid **and** from
  the uid of the account that owns the project directory and `trust/keeper.json` (read without following links): that
  account wrote the records, so it can run a keeper of its own with a key it holds. A keeper that claims separate-user
  mode while the listener has either uid is refused (exit 3 in `verify`, a refusal in the driver): it is a process of
  the reader's own user, or of the user that wrote the records, posing as the keeper. The attestation therefore holds
  for exactly those two accounts. A reader under a third account (an administrator, CI) gets no protection from it
  and must anchor with a fingerprint taken from the real keeper (see the offline limit below). Where the kernel's
  answer is unavailable (anything but Linux, or an error) a claim never upgrades the result: the mode is `same_user`,
  with the note "kernel attestation unavailable". The effective mode of a result is the weakest of the keeper's claim,
  the kernel's answer, the reports' own `keeper_mode` and the `keeper_mode` of the signed registration and claim
  receipts; a project with keeper receipts but no source that states a mode is "mode unknown" (`verify` exits 1, and
  refuses a project whose registration requires `separate_user`, AN-28). A project whose records carry no mode
  because they were written before 0.7.0 and that has no report says so in its headline ("the records carry no keeper
  mode (written before 0.7.0) and no report states one"), exit 1, not as a fault of a report.
  **Offline, the mode is as stated by the key holder.** A result that `--keeper` does not anchor (`--fingerprint`, or
  no anchor) has only the signed records to read the mode from, and on a same-user keeper the key holder is the
  user's own account, so a signed `separate_user` can be forged by the account the mode is meant to guard against; a
  fingerprint kept away from the agent does not prevent it, since the key is readable by that account. Such a result
  that would exit 0 still does, but carries the warning "the mode is as stated by the holder of the key", the line
  `mode as stated in the signed records: <mode>` in place of the observed-mode line, and `mode_basis` in the JSON data:
  `kernel_attestation` (the keeper is the anchor and the kernel answered), `signed_records` (receipts or a signed
  `keeper_mode`) or `report_text` (only the text of a version 2 report). Only `--keeper`, against a keeper whose state
  is out of the owner's reach, makes the statement an observation; `keeper fingerprint` prints this limit. Limit:
  this stops a keeper that lies about its uid; it does not stop a root-run relay, and root is out of scope (06 §3.12).
  An actor with the owner's full access can always replace a same-user keeper wholesale and sign anything, so the
  mode field prevents ambiguity and accidents (a same-user run presented as a separate-user result, a mixed ledger, a
  user who forgot which keeper they bound to); it does not turn same-user mode into a protection.
- **AN-30 and AN-31 (`setup keeper` and the same-user setup; revision 27).** `setup keeper --mode same-user` (the
  default) prints commands that need no sudo and touch nothing outside the user's home and runtime directory: the state
  directory under the user's XDG data directory at mode 0700, a systemd user unit (`RuntimeDirectory=` for the socket's
  directory, `UMask=0077`, `NoNewPrivileges`) whose `ExecStart=` runs `keeper serve` from the current Python
  environment through the `gatedtrain` command that sits next to the Python that ran the setup (the `PATH` is not
  searched: another environment's command could be there; `--executable PATH`, layout key `[same_user] executable`,
  names another one, for example a link at a plain path when the environment's own path holds a space, `%` or `$`),
  with the scenario packs installed there (`--packages` is ignored, with a warning), `systemctl --user
  daemon-reload` and `enable --now`, a comment with the command to run in a terminal where there is no user session, a
  commented `loginctl enable-linger` (which may ask an administrator), the fingerprint check and the reminder to keep
  the fingerprint out of band. The printed block is one script: its first line is `set -e` and every check exits
  non-zero, so a state directory that is shared or not the user's own stops it before the unit is written and
  `systemctl --user enable --now` runs (it is run with `sh FILE` or pasted whole). Every location derives from the user's XDG variables (a relative value is ignored) with
  the XDG defaults and the logind runtime directory as fallbacks; none is a fact about one machine. The output starts
  with a line that says it is same-user mode, that it does not seal data from the user's account and how to harden. It
  writes nothing and is idempotent. `--user` and `--venv` belong to separate-user mode and are refused in this one
  (AN-30), naming the mode, and `--executable` belongs to same-user mode and is refused in the other. Only the paths
  that reach `ExecStart=` must be plain (no `%`, `$`, whitespace, quote or backslash): a home directory or
  `XDG_CONFIG_HOME` that holds a space does not block the unit's directory. When `--mode` is left out the setup is
  the same-user one and the command adds one warning (JSON `warnings`, stderr in text mode) that the default changed
  to same-user and that the earlier output is `--mode separate-user`; an explicit `--mode` has no such warning. A path
  or Docker host that holds a character that is not printable (a control or escape character, NUL, a line or bidi
  separator) is refused by both setup commands and in the layout file, and the printed commands escape any that
  remains. The keeper started by this unit passes the AN-13 start-up check as the owner.
- **AN-32 and AN-33 (`setup check`; revision 27).** `gatedtrain setup check [--gpu | --no-gpu]` names the outside
  prerequisites of the sudo-free setup and changes nothing: it reads the host through a probe (files, environment,
  `PATH`, two read-only commands, one resource limit), never runs sudo and never writes. Each check returns an id, a
  status (`ok`, `missing`, `unknown`, `not_applicable`), whether it is required, the owner of the fix (`you` or
  `administrator`), a summary and a fix; the checks are Linux, the rootless Docker daemon, `uidmap`, subordinate id
  ranges of at least 65536, unprivileged user namespaces, rootless networking, with a GPU the NVIDIA driver and a CDI
  spec of `nvidia.com/gpu`, and the informational systemd user session, lingering, the memlock hard limit and
  `ptrace_scope`. An administrator item's fix says it is a prerequisite and not a gatedtrain step. A check that raises
  is `unknown`; it never stops the others. Exit 0 when every required check is ok, 1 when one is missing or unknown
  (AN-33). The output ends by saying that gatedtrain itself needs no sudo for the same-user setup and that the
  administrator items need root on a machine that lacks them.
- **AN-34 (the setup layout file; revision 27).** `gatedtrain setup host`, `gatedtrain setup keeper` and (revision 29)
  `gatedtrain setup eval-tree` accept
  `--layout FILE`, one TOML file that replaces their path flags, and `gatedtrain setup layout` prints a complete,
  commented layout with the effective defaults. One registry (table, key, type, validator, the flag it replaces, the
  scope it applies to, whether this version supports it) defines the schema; a test compares it with both commands'
  flags in both directions. A *scope* is what a layout is read for: `host`, `separate-user`, `same-user` or (revision 29) `eval-tree`
  (`setup layout --for eval-tree`). The table `[eval_tree]` has the key `root` and applies to the `eval-tree` scope; the key
  `[inference] eval_requirements` is also the layout key of `setup eval-tree --requirements`; `--python-version`, `--check` and
  `--executable` of that command have no layout key, each with its reason in the registry. `schema_version = 1` is required, exactly; unknown tables or keys, wrong types, invalid
  TOML, a symlink, a non-regular file or a file over a size cap are refused, and a table that belongs to another mode
  or command is refused naming the mode (`[keeper]` with `--mode same-user`). Values pass the validators the flags
  use (a value with a control or other non-printable character is refused). `[same_user] executable` is the key of
  `--executable` (the `gatedtrain` command the same-user unit runs); a layout cannot change the path of the running
  environment's own command, only name another. Precedence is an explicit flag, then the file, then the built-in default; the printed commands start with the
  file's path and the SHA-256 of the bytes read and name the source of each value that is not a default, and the JSON
  `data.layout` records the same. The file is printed input: nothing is written, the keeper never reads it, and no
  environment variable or default location names it. A key for an option the keeper does not have is reserved and refused
  with that message; since revision 28 none is (AN-35).

- **AN-35 (the keeper's owner-side options; revision 28).** `keeper serve` and `setup keeper` accept `--gpu-wait-s S` (how
  long a GPU generator waits for a free GPU before it is refused; default 900 s; at most the client's deadline less the
  slack, refused when set above it, and a wait above the default shortens the time limit a generator may declare), `--gpu-busy-mib MIB` (the GPU memory in use
  that still counts as free; default 1024 MiB; at most 1 TiB, a bound against absurd values: a threshold above the GPU's
  memory still turns the check off, which is why a non-default value is signed) and `--eval-python
  PATH` (the eval venv's interpreter that replaces the one a scenario pack declares for a generator that runs from the eval
  trees; it must still lie inside a configured eval tree). All need `--inference-image`; none is set by a request or a
  file the project owns. A value that differs from the default is part of the keeper's signed environment record
  (`inference.gpu`, `inference.eval_python`), whose hash a report names; with the defaults the record is unchanged. The
  check that a generator's time limit fits the client's wait (AN-25) uses the configured wait, and refuses before the grant
  when the wait plus two time limits and the slack exceed the client's timeout. The three rows of AN-34 that earlier
  revisions reserved are these options' layout keys.

- **AN-36 (the eval tree of a same-user keeper without sudo; revision 29).** `gatedtrain setup eval-tree --requirements FILE
  --python-version X.Y [--root DIR] [--layout FILE] [--executable PATH]` prints one script and runs nothing, writes nothing and
  starts no process. The script is for the owner's own account: it refuses to run as root and refuses another uid than the one
  it was printed for. It needs `uv` and GNU coreutils and no sudo, chown, ACL, systemd, Docker or path outside the root, and it
  changes only files under the root and uv's download cache. In order it installs a standalone CPython with `uv` into
  `<root>/python` (no link in the owner's `bin`, no registry entry), creates `<root>/eval-venv` from that interpreter, installs
  the pack's requirements with `pip --isolated --require-hashes --no-deps --only-binary :all:` (the validator of AN-20 refuses a
  requirements file that is not fully hash-pinned), removes group and other write bits from both trees (`uv` leaves one file
  group- and world-writable, which the keeper refuses), writes the sha256 of the requirements and the CPython version to
  `<root>/requirements.sha256` last, and ends with `setup eval-tree --check`. The root is `--root`, the layout key
  `[eval_tree] root`, or by default `gatedtrain-keeper-eval` beside the keeper's state directory under the owner's XDG data
  directory, never inside it; it is validated as the other setup paths are (absolute, no `..`, not `/`, no character that
  `ExecStart=` or a mount would change). The script never clears a directory and never adopts a root that holds files it did
  not make (a symbolic link or a non-empty directory it did not create is refused); a rerun with the same requirements and
  CPython version changes nothing and checks again, and other requirements, another version or a venv without the record stop
  it. The rollback is removing the root, printed as a comment and not run. `--check` is read-only: it applies the keeper's own
  rule for eval trees (AN-13) to `<root>/python` and `<root>/eval-venv` as the current uid, says that it answers for a
  same-user keeper only, and lists at most 20 problems and the count of the rest. The last lines of the script print the
  `--eval-tree` and `--eval-python` options for `setup keeper --mode same-user` (which also needs `--inference-image`).
  *What does not change.* The keeper's rule (owned by its uid or root, writable by no one else) stays the only authority and
  gets no flag, variable or layout key that loosens it, and a separate-user keeper, whose uid is not the owner's, refuses the
  tree this command builds at start, so the command cannot weaken that mode. A user-owned tree is part of same-user mode (the
  table above): it is not sealed from the owner's account, the keeper checks and hashes it at start only, and a change made
  afterwards shows in the signed environment record only after a restart. The CPython is `uv`'s download and is not pinned by
  gatedtrain; the keeper's hash of the tree at start is what records it. A sudo-free eval tree for a separate-user keeper is
  not provided (`setup host` builds that tree, AN-20).

**Intake over the socket.** `intake_seal` sends the whole data file over the socket; the keeper splits it (the
deterministic split of AN-6), stores the sealed part, and returns the training part, the sealed summary and the
sealed set id. The sealed items never touch the project directory. Known limit: the original data file is the user's
and stays readable to anything running as the user; the user should run intake before handing the project to an agent
and keep the original out of its reach. The report says so (AN-10).

- **AN-16 (sealed items tracked one by one; a report closes the sealed set).** The keeper keeps the content hash of
  every item it has ever sealed, which is the hash of the item's canonical input, so a relabelled item counts as
  already sealed, and it records every input it released as training, by the same hash. A byte-identical data file
  (same sha256) reuses its sealed set, so a new project on the same data shares that set's wealth (§18.5). Any other
  data that contain an item already sealed, in any earlier sealed set, open or closed, are refused with the fix "a
  new test needs new labelled data", naming a count and never an item, so reshuffling or editing the data cannot buy
  fresh wealth on old items. An input released as training in an earlier split is forced into the training part of
  any later split, so an item whose label the training side has seen is never sealed (an intake of a project with
  training data by reference, which has no split, refuses when any of its inputs is in the released set, AN-42). After `report` the keeper
  refuses every further claim on that sealed set from any project, so the full numbers cannot feed another attempt on
  the same items. Known limit (the report states it): the keeper answers some requests about sealed data with counts
  and does not limit how often they are asked. Opening a project is free and a refused intake stores nothing, so
  anything running as the user can send candidate data files to new projects and learn from the refusals how many of
  their inputs were sealed before, and by repeating this which ones (group testing); a registration refused for its
  scorer names how many sealed labels that scorer cannot take, which reveals counts of label types in the sealed part; a guard registration refused for its cluster structure (too few clusters,
  too few effective clusters or too large a largest cluster, one text, AN-41) answers one bit per sealed set about the sizes
  of the cluster values of its items.
  Throttling is a later step.

**Registrations and metric confirmation.** `register` stores and signs the registration in the keeper; the project
holds a copy with the signature.

- **AN-18 (metric confirmation record).** `gatedtrain keeper confirm <project>` shows the one plain sentence the user is
  asked to confirm (scorer, direction, margin) and the keeper records the confirmation, signed, with the time and the uid of the peer
  that sent it. The keeper refuses a registration without a confirmation that matches its scorer, scorer parameters,
  direction and margin. Known limit: an agent with the user's shell can run `gatedtrain keeper confirm` too; the
  keeper records that the confirmation came from the owner uid, not that a human typed it. A second channel (a code
  shown on another device) is a later step (§18.7). For a label-free set, a guard clause or a sampler kind the
  confirmation also carries what AN-39 to AN-41 list (the fixed sentence, each clause by role and name, the sampler's
  values), the keeper renders the sentence of a guard and refuses a different one, and the known limit applies to each.

**Sealed evaluation and alpha.** Each sealed evaluation spends alpha first (AN-8): the keeper grants alpha_j (AN-15),
records and signs the claim (candidate model hash, registration hash, alpha_j), and only then runs the registered
generator of an installed scenario pack and scores: a per-item generator in its own process (revision 23: the
synthetic pack), a batch generator in its inference container (revision 25, §18.10). A candidate scored on the sealed
set without a spend is impossible, because the keeper alone holds the items. The per-item records stay in the keeper;
the driver receives each attempt's status and the alpha spent and earned. The keeper computes the gate at alpha_j by
the existing gate path (AN-9), and builds and signs the gate record and `report.json` (AN-10); `report.md` is still
rendered from `report.json` alone. Revision 25 extends three rules for the batch path:

- **AN-8 (extended).** A batch generator's sealed evaluation runs only in the keeper's inference container (AN-25),
  one container per arm for all registered seeds, and its records equal the per-item form's in shape and order. The
  in-process path (`InProcessTrust`) refuses a batch generator before its claim, and so does a keeper started without
  an inference image, before the grant ("this keeper runs no inference container"); neither spends alpha.
- **AN-9 (extended).** After the grant, an inference container that exits with a non-zero code, runs past its time
  limit, or leaves its output in any other form than one well-formed predictions file (AN-25) is a crash: the attempt
  settles as not passed and costs its alpha, and the refusal names counts or the exit code only, never a prediction.
- **AN-10 (extended).** `report.json` carries a `compute` block: `keeper` (containers, seconds and GPU seconds of this
  project's sealed evaluations, from the keeper's signed records) and `backend` (jobs, seconds and GPU seconds the
  driver sends from its job records, with the source "the driver's job records (cooperative, not checked by the
  keeper)", or null when the driver sends none); `report.md` prints both lines. The keeper's known limits state the
  guarantee texts below and the model reference limit "a model reference must content-address its weights: the
  keeper copies the files a reference lists (`files`) into its own state, hashes the copy and runs only the copy, so
  the hash in the claim is the hash of what ran; weights the reference reaches in any other way are not covered".

**Signatures and the trust anchor.**

- **AN-14 (signed records, the trust anchor and `verify`).** The keeper holds one Ed25519 key per installation, in a
  key file that is refused when any group or other mode bit is set. It signs registrations, metric confirmations,
  sealed-evaluation claims, ledger entries, gate records and the report; a signature covers the canonical JSON (RFC
  8785) of `{"kind", "key_fingerprint", "record"}`, and the key fingerprint is `sha256:` followed by the sha256 of
  the raw 32-byte public key. The public key is written into each project (`trust/keeper.pub`) and its fingerprint
  into the report. `report` verifies every signature it reads and refuses on a bad one. The copy of the public key in
  the project is a convenience, not an anchor: the agent can write the project, and the owner's config too, since it
  runs as the owner. `gatedtrain verify <project>` therefore checks against the key the keeper serves over its
  socket, and the keeper also confirms that it signed each record (it keeps the signed records); `verify` also
  refuses when the project's copy of the key or the fingerprint the project is bound to differs from the anchor.
  Offline, `gatedtrain verify <project> --fingerprint <fp>` checks against a fingerprint the reader got out of band.
  Without either, `verify` says that it checked consistency only; so it does against a keeper that runs as the owner's
  own uid (its `hello` says `same_user`), since the owner can read that keeper's key, and exits 1. The driver keeps
  every envelope the keeper signed for the project: after each evaluate, gate and report, and when the project's
  report is printed, it fetches the keeper's list for the project and adds each envelope it lacks, verified first. A
  driver can miss one without tampering: a client that stopped waiting during an evaluation never received that
  attempt's claim and grant, and after a retrain the identical request that would return them is never sent. A
  scoring error after the grant that is not a refusal (a failed write) settles the attempt as not passed and returns
  the spend's envelopes, as a refusal does. A record the keeper signed that the project still lacks fails `verify`
  against the keeper, with a message that names both causes (not received, or deleted). Revision 25: `hello` also
  returns `owner_has_root_docker` and `root_docker_reasons` (AN-21), for the project it names when it names one, and
  `keeper fingerprint` prints both. `verify` exits 1 with a warning that it checked consistency only, as for
  `same_user`, when the keeper's `hello` says `owner_has_root_docker` (a `hello` without the field counts as true), and,
  under any anchor, when `report.json` states the downgraded guarantee or the revision 23 guarantee text, which was
  stated before rootful access was checked. Revision 27: `verify` exits 0 only for a separate-user result (with
  `--keeper`, the keeper's claim and the kernel's answer agree; with `--fingerprint`, the signed report says so), with
  no rootful flag and the separate-user text; a same-user result (the revision 27 text or the earlier one) still exits 1
  with a warning that names the mode. `--accept-mode same-user`, a per-call option with no environment variable or project
  file behind it, turns exactly a same-user result into exit 0; the success line reads `accepted (weaker mode): ...`
  (never "verified") and the output ends with `ACCEPTED WEAKER MODE: same-user (procedure followed; sealed data not
  protected from the user's account)`, with `accepted_weaker_mode` true in the JSON data; it keeps the warnings of the
  strict path (an anchor that is not the keeper still warns that a deleted record cannot be seen); a rootful, revision
  23 or unknown text still exits 1, and AN-28 and AN-29 still refuse (exit 3). The JSON data states `keeper_mode` (the
  effective mode, never the keeper's unverified claim), `effective_mode`, `mode_basis` (AN-29) and `mode_sources`
  (`keeper_claim`, `kernel_attestation`, `report`, `receipts`).

**Guarantees.** `KeeperTrust.sealed_guarantee` states (revision 30, which adds the campaign clause to the revision 25 text): "the sealed items, registrations, claims, ledger
and per-item records are held by a separate OS user running code the user's account cannot change, and every record is
signed; the keeper found no rootful Docker or containerd access by the user's account, nor the account in the docker,
lxd, incus-admin or disk group, when this was stated or at any earlier check on this sealed set (sudo is not checked);
a scenario pack's per-item generator runs the candidate inside the keeper process, and a batch generator runs it in a
container of the keeper's own rootless Docker with no network, a read-only root file system and the predictions as its
only output; either way the candidate is a copy of the model files the keeper hashed, and a model format that
executes code is refused; an escape from that container through a bug in the inference code or the kernel gives the
keeper's account; a campaign's round set is scored only for the round projects it enrolled and its closing and regression
sets only by its own operations, within the caps the person confirmed, and the closing set only once, at its close; the
original data file, the metric confirmation, a campaign's confirmation and its round approvals are only as strong as the
user's own account; a root user, also one reached through sudo, or the keeper's own account can break all of it." The
revision 25 text, without the campaign clause and with "the original data file and the metric confirmation" only, is
stated by every separate-user keeper of gatedtrain 0.5.0 to 0.7.x, and `verify` still accepts it and reads the
separate-user mode from it. When the rootful-access
detection (AN-21) is positive now or was at any check on the sealed set, it states instead: "the keeper runs as a
separate OS user, but the user's account can reach a rootful Docker or containerd daemon or holds a root-equivalent
group (docker, lxd, incus-admin or disk), or did at a check while this sealed set was in use, and through that can
read the keeper's state and signing key: the records are signed, but nothing is sealed from the user's account; remove
the user from those groups, end the sessions that still carry them, and take in new data". When the keeper is in
same-user mode (AN-27: it runs as the owner's own OS user, as in the tests and CI, or any other condition of the
separate-user mode fails), it states instead, whatever the detection says (revision 27): "the keeper ran under the same
OS user as the owner (same-user mode). It followed the procedure: the registration was signed before training, every
sealed attempt spent its alpha before it was scored, and a batch generator's model ran in a container without network
access that was given the inputs only, never the labels (a per-item generator runs inside the keeper process, without
that confinement). It does not protect the sealed items, the labels, the alpha ledger or its signing key from anything
running as that user, such as an agent with a shell, so these records show that the procedure was followed, not that
the sealed data stayed unseen. Run the keeper under a separate OS user (`gatedtrain setup keeper --mode separate-user`,
one sudo) for that guarantee." The revision 25 text for that case, "the keeper runs as the owner's own
OS user, so anything running as the user can read its state and signing key: the records are signed, but nothing is
sealed (a test or development setup)", is no longer stated, and `verify` still recognises it in an older report (exit 1
with its warning). The revision 23 text, "the sealed items, registrations, claims,
ledger and per-item records are held by a separate OS user running code the user's account cannot change, and every
record is signed; the candidate runs inside the keeper process, not in a container (a model format that executes code
is refused); the original data file and the metric confirmation are only as strong as the user's own account; a root
user or the keeper's own account can break all of it.", is no longer stated; a report that carries it was signed
before rootful access was checked, and `verify` exits 1 on it (AN-14). The guarantee is per project: `hello` for a
project, the intake summary and the report state the text for that project's sealed set, and `hello` without a
project states the current host state (AN-21). The tests run the keeper as a subprocess of the test user and inject
the host state the detection reads; the separate-user property, the rootless daemons and the detection on a real host
are checked once by hand on a host with a real keeper user; revision 27's tests make a keeper claim separate-user mode
and inject the kernel's answer, since CI has no second OS user.

**What each mode guarantees (revision 27).**

| Property | `separate_user` | `same_user` |
|---|---|---|
| Sealed items and labels unreadable by the agent's shell | Yes (0700 state of another uid; AN-21 guards rootful Docker) | No: the agent can read the state directory |
| The alpha ledger cannot be reset or edited | Yes | No |
| Records cannot be forged (the signing key) | Yes | No: the key is readable and any record can be re-signed |
| The keeper's code cannot be changed by the agent | Yes (root-owned, AN-13) | No (user-owned) |
| The registration is recorded before training, and named by the report | Yes | Yes against an agent that follows the interface; forgeable by one that reads the key |
| Alpha is spent before scoring and every attempt is in the report | Yes | Yes for what goes through the keeper's interface; an agent can bypass the interface |
| A batch generator's model runs in a container with no network, a read-only root and no labels | Yes | Yes: the same boundary; an escape yields the owner's account, which already has everything in this mode |
| A per-item generator's model runs inside the keeper process (no container, no network confinement) | Yes (the keeper's own account) | Yes (the owner's account) |
| Model files are copied and hashed by the keeper; executable formats are refused | Yes | Yes |
| `keeper confirm` is human-typed | No (owner uid, `LIMIT_KEEPER_CONFIRMATION`) | No |
| The original data file stays readable to the user | Stated limit | Stated limit |

In same-user mode the gate protects against accident, drift and an agent that follows the interface; it does not
protect against an agent that opens the files, so a same-user result is weaker evidence for the claim "the model
improved" and says so.

**Migration and mixing (revision 27).** No state moves between keepers. A project is bound to one keeper key; changing
modes means running a second keeper (its own state directory, socket and key) and creating new projects bound to it;
both can run on one host on different sockets. Hardening a same-user keeper is a new keeper, a new key and new data
intake: the old sealed items must be treated as exposed, the old projects keep verifying with `verify --fingerprint`
and are reported as same-user, and the old key is never copied into the new keeper. Going from separate-user to
same-user is only a new same-user keeper; a separate-user keeper's state and key are never imported into a user-owned
state. A keeper refuses to start on a state directory its own uid does not own, so a restart cannot serve one state in
two modes; a hand-made `chown` could, and then the set records both modes and its effective mode is the weaker.

### 18.10 Rootless execution, the local backend and the keeper's container (revision 25)

The separate-user isolation of §18.9 holds only when the user's account cannot reach a rootful container daemon: an
account in the `docker` group can start a container as root that mounts the keeper's state and reads the sealed items
and the signing key. Revision 25 therefore runs the user's jobs and the keeper's sealed evaluation on two rootless
Docker daemons, one per user, removes the user from the `docker` group, and has the keeper check that the user's
account has no rootful access before it states the separate-user guarantee. On the same hosts the local backend runs
the AI-native path's jobs itself, under the launch rules `ext-launch` applies, and the keeper runs a scenario pack's
batch generator in a fixed inference container. gatedtrain starts processes on the AI-native path only (the local
backend and the keeper's inference container); the `ext-*` commands keep printing commands. CI has no rootless Docker
and no GPU: the tests use fake container runtimes and an injected view of the host state, and the real daemons are
checked once by hand.

**Host setup.** The host changes need root, and gatedtrain never runs sudo.

- **AN-20 (`setup host` prints one root script and runs nothing).** `gatedtrain setup host` prints one bash script and
  the one command that runs it (`sudo bash gatedtrain-host-setup.sh`); the user saves the script, runs it once and
  deletes it. gatedtrain runs nothing and writes nothing. The script refuses unless it runs as root for the owner uid
  it was printed for, and refuses before any change when neither `/etc/cdi` nor `/var/run/cdi` holds a CDI
  specification naming `nvidia.com/gpu` (fix: generate one with `nvidia-ctk cdi generate`). In order it installs
  `uidmap`; installs `docker-ce-rootless-extras` at the installed `docker-ce` version, without restarting the rootful
  daemon; adds the AppArmor profile that rootlesskit needs, when absent; gives the owner and the keeper user a
  subordinate uid and gid range of 65536 each when they have none; creates the keeper user as `setup keeper` does when
  it is missing, with its home `/var/lib/gatedtrain-keeper-home` (keeper, 0700); creates the data roots
  `/srv/gatedtrain/docker` (owner, 0700) and `/var/lib/gatedtrain-keeper-docker` (keeper, 0700) on the root disk and
  the hand-off directory `/srv/gatedtrain/out` (owner, 0755); removes the owner from the `docker` group (after a
  confirmation pause when asked), before any lingering user manager or rootless daemon starts, since a process started
  earlier keeps the group; enables lingering for both users; writes each user's daemon configuration (its data root,
  and Docker's native CDI with the specification directories `/etc/cdi` and `/var/run/cdi`, so the NVIDIA runtime's
  global `no-cgroups` setting is not touched), installs the rootless daemon as that user and restarts it; and points
  the owner's Docker context `gatedtrain` at `unix:///run/user/<owner uid>/docker.sock`. With an inference image
  (`<ref>@sha256:<64 hex>`), the keeper's daemon pulls it, the script checks that the image ID is `sha256:<64 hex>`,
  and it writes the keeper unit's drop-in with the serve command and the ordering of AN-19. With eval requirements,
  each pinned with `--hash=sha256:`, it builds the keeper's eval tree (below); the check of the requirements file is the one
  function that `setup eval-tree` (AN-36) uses, and the script `setup host` prints is unchanged by it. The rootful daemons may keep running for
  root-only use. Closing comments, for the owner without sudo: set `rootless = true` and
  `output_root = "/srv/gatedtrain/out"` in the host file; end every old session, then restart the owner's service
  manager (`systemctl restart user@<owner uid>.service`) or reboot, since processes started before the group removal
  keep the group; pull or build the recipe images again into the owner's rootless store with
  `docker --context gatedtrain`; and check `gatedtrain keeper fingerprint`. All paths are product defaults and can be
  changed; a path is refused as in AN-19, and an unpinned image or requirement is refused.

**Rootful-access detection.**

- **AN-21 (rootful-access detection and the downgraded guarantee).** The keeper downgrades its guarantee to the text
  of §18.9 when any of these holds for the owner uid: the owner is in a group named `docker`, `lxd`, `incus-admin` or
  `disk`, or in the group of a rootful Docker or containerd socket (owned by root; the sockets of `DOCKER_SOCKET_GLOBS`
  and of containerd), by `/etc/group`, by its primary gid in `/etc/passwd` or by the group list the system's name
  service returns (`getgrouplist`); a live process of the owner carries such a gid (`Groups:` in `/proc/<pid>/status`,
  so old sessions count until they end); such a socket is world-writable; or a Docker TCP endpoint listens on port 2375
  or 2376 (`/proc/net/tcp` and `/proc/net/tcp6`). It fails closed, counting as positive with a reason, when
  `/etc/group` or `/proc` cannot be read, when `/proc` is mounted with `hidepid`, or when a process's status cannot be
  read for any reason but its end. Reasons name uids, gids, pids with their command names and paths only. The keeper
  checks at `hello` and at intake, evaluate, gate and report; a positive check on a sealed set is recorded once for that
  set (first time and reasons) and stays: `hello` for a project, the intake summary and the report of that set state the
  downgraded text from then on, also after the access ends, while `hello` without a project and `keeper fingerprint`
  report the current state. `verify` exits 1 on it (AN-14). Not detected, and so not covered by the guarantee: root
  through `sudo`, which is password-gated and named in the guarantee text; a rootful daemon on a socket or port other
  than those listed; other container or virtualisation daemons. The owner's `adm` group (journal access) does not reach
  sealed items: the keeper never logs item content and its containers run with `--log-driver none`.

**Launch rules on a rootless host.** Under a rootless daemon the container's root is the daemon's user on the host and
any other container uid is a subordinate uid. The local backend and `ext-launch` share one variant of the launch rules.

- **EXT-264 (the host file's owner-side settings; revision 28).** Besides `host_work`, `output_root` and `rootless`, the host
  file takes `gpu_mem_limit_gb` (the smoke GPU-memory bound in GB; default 22.5) and `gpu_cap_h` (the GPU-hour ceiling passed to
  `gpu-step.sh`; default 1000), each a finite number above 0 and at most 1024 GB and 100000 h respectively (any other value is refused, EXT-HOST; a bound above those would mean the check is off); `input_roots`,
  `interpreter_trees`, `interpreter` and `mirror_root`, which the `GATEDTRAIN_EXT_*` variables used to set (a variable that differs from the file key is refused (EXT-HOST), one that equals it or is set alone works, and each prints a deprecation line naming the key; the variables are removed in gatedtrain 0.9.0); and
  `[packs.<name>]` tables of absolute paths that a scenario pack asks for (`runtime_dir`). `smoke_verdict` and the smoke
  checks of `ext-launch` and `ext-collect` use the bounds; the host configuration hash includes the two numbers and the pack
  tables only when the file sets them, so a launch record binds them and `ext-collect` refuses a record whose host hash is not
  this host's. A malformed file is refused, never read as the defaults. The file is the owner's: a process running as the
  owner's own OS user can edit it like any file of that user, so the values are recorded and re-checked, not sealed.

- **EXT-263 (the launch rules on a rootless host).** The host file key `rootless = true` (a TOML boolean; any other
  value is refused, EXT-HOST; no environment override) switches the user rule: the container runs as `0:0`, which is
  the owner on the host, with `--cap-drop ALL` and `no-new-privileges` as before; the output directory, and a
  sidecar's spool, must be owned by the owner; the owner's primary group must not own a rootful Docker socket (container
  gid 0 is that group), where the owner's own rootless socket under `/run/user/<owner uid>/` is ignored; and the GPU
  options are `--device nvidia.com/gpu=all` (Docker's native CDI) instead of `--runtime=nvidia --gpus all`. The launch
  record carries `"rootless": true`, and a record written under the other setting is refused; the host configuration
  hash includes the key only when it is true. Every other EXT rule is unchanged. Without the key the rootful rules
  hold as before, and every printed command, configuration hash and label stays the same. `ext-launch` only prints:
  the printed command must use the context `gatedtrain` (`docs/gpu-step.md`), and `--recheck` checks, without
  starting a process, that the context's socket is owned by the owner. The backend checks the daemon itself (AN-22).

**The local backend.** `LocalBackend` runs one project's jobs on the owner's rootless daemon (context `gatedtrain`).
A `Job` holds a label (a plain name of at most 64 characters), the ext adapter whose launch rules apply and its
profile (default `full`), the runtime (an image pinned by digest, or such an image with a locked virtual environment),
the framework, the argv, the environment (names allowed by the adapter), read-only input mounts, one output
directory with its container path, tmpfs paths, the network (`none` by default), a GPU flag, a time limit (default
21600 s), a GPU-hour estimate, a training seed and the number of attempts (default 3). Its key is the sha256 of its
canonical JSON.

- **AN-22 (local backend jobs).** `submit` first looks for a job of the project with the same key: when one is queued,
  running or succeeded, it returns that job's id after checking its stored record against the launch rules (without the
  fresh-output rule) and starts nothing, so a stage re-run after the driver died reattaches to its running job. A new
  job is refused, before anything starts and with the EXT message kept (field `job.<field>`), when it fails the rules
  `ext-launch` applies to a request (isolation, bind arguments, the adapter's launch and argv rules, with the adapter's
  run options applied as `ext-launch` prints them), names an unknown adapter, is a GPU job without a positive estimate,
  or has a time limit or attempt count below 1; the backend needs the host layout (EXT-HOST). Under `rootless = true` it
  refuses before any start when its daemon is not rootless or the daemon's socket is not owned by the owner. Each job
  has a record `jobs/<seq>-<label>/job.json` in the project (the job with environment names only, the stage, the
  rootless setting, the host configuration hash, the script and interpreter hashes and the docker argument list with
  values replaced by names) and an attempt log `attempts.jsonl` with rows `start`, `end` (outcome, rc, start and finish
  times, seconds, GPU seconds), `cancel_requested`, `stop` (reason) and `refused` (rule and reason). Containers run
  detached, named `gatedtrain-<project id prefix>-<job id>-a<attempt>` and labelled with the project and the job, never
  pull an image (an image the daemon does not hold is refused) and are not removed by Docker on exit. Each attempt
  writes into a fresh directory `<output dir>/a<attempt>` (owner, 0755) mounted at the job's output path, so a retry
  never sees an earlier attempt's files. `status` inspects the current attempt; for a stopped container it records the
  `end` row once (under a lock on the job, so two drivers polling at once record it once), saves the tail of its log (at
  most 10 MiB) and removes the container. A container the daemon does not list is `lost`; a daemon error leaves the
  job's state unchanged. Outcomes: rc 0 `ok`; killed for memory `oom`; after a cancel request `cancelled`; stopped at
  the time limit `timed_out`; stopped at the budget `budget_exhausted`; rc 137 or 143 otherwise `preempted`; any other
  rc `failed`. Job states are `queued`, `running`, `succeeded`, `failed`, `cancelled`, `timed_out` and
  `budget_exhausted`. `logs` returns the log, `cancel` records the request and stops the container, and the job list
  reads the records only. `new_output_dir(name)` creates `<output_root>/gatedtrain-<project id prefix>/<name>` (owner,
  0755) and returns it again for the same project when it exists as a plain owner-owned directory the project created;
  otherwise it is refused. `artifacts` lists the succeeded attempt's files (path, size, sha256) and refuses a link or a
  non-regular file; `hand_off` returns the path and sha256 of the model files a model reference will list, and refuses a
  path outside the succeeded attempt's directory, a link, a non-regular file, a file without `o+r` or a directory
  between the output root and the file without `o+x`, since the keeper user must read it. Environment values are never
  recorded or printed.
- **AN-23 (GPU accounting, budget, retries, GPU wait and the GPU log row).** An attempt's GPU seconds are its
  container's run time for a GPU job and 0 for a CPU job. The committed GPU time is the GPU seconds the project's job
  records hold plus the estimates of its other queued or running GPU jobs. Every attempt start of a GPU job, the first
  and each retry, is refused when the committed time plus the job's estimate exceeds the project's `budget.gpu_hours`; a
  retry refused so ends the job `budget_exhausted` with a `refused` row. A running attempt is stopped at its time limit,
  and a GPU attempt also when it has used the budget left when it started, whichever comes first, while the driver polls
  (a `stop` row with the reason `timed_out` or `budget_exhausted`). Before each GPU attempt starts, the backend waits
  until the GPU memory held by compute processes (`nvidia-smi`) is at most 1024 MiB, polling every 10 s for at most 900
  s; a reading that is not a number counts as busy, a GPU job on a host without `nvidia-smi` is refused, and a GPU still
  busy at the bound refuses the start (no `start` row). An attempt that ends `failed`, `preempted` or `lost` is retried
  while attempts remain; `timed_out`, `budget_exhausted`, `oom` and `cancelled` end the job; the retry starts under the
  same lock as the `end` row. On every terminal state one row is appended to the host's GPU log `<host_work>/gpu-log.md`
  in the format of `docs/gpu-step.md` (the job and its attempts, first start, last finish, GPU-hours, running total,
  state and rc), for CPU jobs too; when the file is absent its header and first row are written at once with a running
  total starting at 0, and an existing file that does not parse is refused, never reset. The row is appended without
  following a link, under the job's lock.
- **AN-24 (stage access to the backend).** A pack stage reaches the backend through `ctx.backend`; trust stages get
  none. Only a stage that declares `needs: gpu` submits GPU jobs; another stage's GPU job is refused. `plan` has no
  side effects, so a stage's `plan` cannot submit a job or create an output directory. A stage that submitted a job and
  then refused counts as `failed`, not `refused`, since the job's records are side effects. The backend is built when
  first used, so a pipeline that submits nothing needs no host layout and no Docker. `gatedtrain project job list`,
  `logs` and `cancel` give the job states, a job's log and a cancel in the AN-1 shape; `list` reads the records only.

**Batch generators and the keeper's inference container.** A scenario pack declares a batch generator as data, so no
pack code decides the container's options inside the keeper; gatedtrain implements the call that runs it.

- **AN-25 (batch generators and the keeper's inference container).** A batch generator names a script (a file of the
  pack's installed distribution), the interpreter that runs it (a container path: the image's own or one inside the
  keeper's eval trees), whether it needs the GPU and the eval trees, and a time limit (default 1200 s); a name that is
  both a per-item and a batch generator, or is declared by two packs, is refused. The container sees the sealed items
  at `/in/items.jsonl` (one canonical JSON line `{"item_id", "input"}` per item, never a label, written to a new
  keeper-only file), the sampler and the registered seeds at `/in/sampler.json`, the keeper's copy of the model files
  at `/in/model` (AN-13), the script at `/gen/<name>`, and one empty keeper-owned output directory at `/out`; every
  mount but `/out` is read-only, and nothing about the items is passed in the arguments or the environment. A generator that declares assets (AN-38)
  also gets each one read-only at `/assets/<name>` and no other new mount. The keeper
  runs one container per arm on its own rootless daemon, whose socket lies under the keeper's runtime directory (mode
  0700) out of the user's reach: the image by the ID its environment record holds, `--user 0:0 --cap-drop ALL
  --security-opt no-new-privileges --read-only --network none --log-driver none` with Docker's default seccomp
  profile, a tmpfs `/tmp`, a fixed environment that keeps the inference libraries offline, no image pull, and the
  GPU through `--device nvidia.com/gpu=all` when the generator needs it. Container root is the keeper uid on the
  host, so a container escape through a bug in the inference code or the kernel gives the keeper account, and the
  guarantee says so; a subordinate uid is not used, since the sealed file would then have to be readable by a uid
  range the keeper does not control exclusively. Before the grant, so that a refusal spends nothing, the keeper checks
  that the image ID is unchanged and the script is a file of a distribution in its environment record (AN-13), that
  eval trees are configured when the generator needs them, that the generator's time limit fits the driver's wait for
  an evaluation (the GPU wait, two time limits and 600 s), and, for a GPU generator, waits for the GPU as the backend
  does (AN-23) and refuses when it stays busy. After the run, `/out` must hold exactly one regular file,
  `predictions.jsonl`, of at most 256 MiB, with one canonical JSON line (RFC 8785, as gatedtrain encodes it) with the
  keys `item_id`, `seed` and `prediction` for each item and seed; a pack script that writes with a standard JSON
  library keeps predictions to strings, integers, booleans and null, whose encoding is canonical. Anything else is a
  crash (AN-9). The keeper removes the container and its run directory on every path, and at start removes leftovers
  of both. Each container's image ID, run time, GPU time and exit code enter the attempt's signed records and the
  report's `compute` block (AN-10).

- **AN-26 (greedy decoding and the control seed; revision 26).** A registration with `sampler.decoding: greedy`
  (temperature exactly 0, `top_p` absent or 1, one `eval_seed`, `samples_per_item` 1, one clause) is accepted only by
  a path that runs this check (the AI-native `preregister` and the keeper's `register`); `check_contents` refuses it
  elsewhere, and refuses temperature 0 without the switch, the switch with another temperature, several seeds and
  several clauses (`REG-GREEDY`). For such a registration, `evaluate_sealed` (the keeper and the in-process path)
  generates every sealed item under the registered seed and once more under a control seed: an integer the
  registration does not name, drawn by the keeper for each arm and attempt from the system's random source, which the
  generator is given only in the same `/in/sampler.json` as the registered seed, listed first or second at random, so
  that it cannot tell the two apart; a batch generator gets both seeds in its one container call. The keeper compares
  the two sets of predictions itself, as the typed JSON values it read from `predictions.jsonl` (`1` and `1.0` differ),
  and takes nothing about determinism from the container. Any difference, or a prediction that is not a JSON value,
  refuses with `AN-26` after the grant: the attempt settles as not passed and costs its alpha, like a crash (AN-9),
  because whether the predictions differ is a bit about the sealed items. The refusal states no count and no
  prediction. Only the registered seed's predictions are scored. Repeating the run under the same seed would not
  show greedy decoding, since seeded sampling repeats as well. Known limits: a decoder that samples is caught only
  where its samples differ (a set on which every output agrees under any seed is, for that set, greedy); the control
  pass runs in the same process as the registered pass, so differences between processes are not seen; a generator
  that is not repeatable on its hardware (batch composition, prefix caching, reduction order) fails closed. The check
  also runs, on the kind's `determinism: seed_free` and not on a key named `decoding`, for the sampler kinds of AN-39,
  with the one-clause rule of `REG-GREEDY` kept for `decoding: greedy` only (AN-41).

**The keeper's inference environment.** The recipe's inference code runs from a virtual environment inside a public
CUDA base image without Python. An environment or image the user built would let the agent change the inference
code, so the keeper's is root-owned: the tree `/opt/gatedtrain-keeper` holds a CPython installed by uv
(`/opt/gatedtrain-keeper/python`) and the virtual environment `/opt/gatedtrain-keeper/eval-venv` built from it with
the pack's hash-pinned requirements (the PyPI hashes are the integrity anchor), both built by the host script. Links
may point anywhere inside the configured eval trees and nowhere else. The tree is mounted read-only at the same path
in the container. The base image is pulled by digest by the keeper's own daemon at setup, and the keeper refuses
another image ID. The eval trees' file hashes and the image ID are in the keeper's environment record (AN-13). That tree is
root-owned for a separate-user keeper; a same-user keeper's tree may instead be owned by the owner and built without sudo
(`setup eval-tree`, AN-36), with the limits stated there.

**Model hand-off.** Model files reach the keeper through a hand-off directory the keeper user can traverse: the
`output_root` of the host file points at `/srv/gatedtrain/out` (owner, 0755, outside the owner's home, which other
users cannot enter), the backend's `hand_off` checks that the keeper can read each file (AN-22), and the keeper copies
and hashes the files and runs only the copy (AN-13), so the owner changing a file after the check changes nothing the
keeper runs. The owner's and the keeper's image stores and data roots are on the root disk.

**The GPU on one host.** The keeper and the backend each wait (bounded) until no other process holds GPU memory above
the threshold before they start a GPU container; the pipeline is sequential, so they do not race in the normal flow.
The owner's GPU guard sees the owner's rootless containers through the context `gatedtrain`.

**Budget and approvals are cooperative.** They are not a guarantee against the agent: the owner's account, and so the
agent, can run its own rootless containers and edit its own records. The backend's GPU budget stops honest overruns,
and the report states the backend's GPU time from the backend's records, marked as the driver's. "Each GPU job
approved by the user" is a rule of a hand-run end to end, not a mechanism. The keeper's sealed-evaluation GPU time is
in the keeper's signed records and shown in the report; the owner's GPU log gets the backend's jobs only.

### 18.11 The image lock (revision 27)

Revision 25 pinned the NeMo RL trainer images in code. A pin that lives in code names facts about one machine, and a
rebuild of the image, which gets another ID, is refused with no way to accept it. Revision 27 moves the accepted
images into data. Code refers to logical image names (`nemo-rl/tierb`, `nemo-rl/tierb-uid1000`,
`nemo-rl/tierb-rootless`), never to IDs.

- **IMG-1 (the lock).** A versioned file shipped with the release lists, for each logical image, its accepted IDs; each
  entry carries the origin `maintainer-built`, the recipe (name, source, commit, the hash of the Containerfile or null,
  where the recipe is built), the base image ID or null, the build date and who added it. The file has a `schema` and a
  `schema_version` that must equal 1 (a higher or a lower version is refused, never read as best effort), exact key
  sets (an unknown or a missing field is refused), no duplicate JSON keys, IDs of the form `sha256:<64 hex>`, and size
  caps; a malformed lock is refused (IMG-1). The two IDs the code pinned before revision 27 are entries of it, so
  registrations and records that name them keep verifying; the module attributes the published packs import are kept
  and computed from the lock. The entry of the uid1000 image (`nemo-rl/tierb-uid1000`) has a null Containerfile hash
  and a note saying why: the maintainer image was built from the file before it took the base image as an argument,
  so the shipped file's hash would claim a build that did not happen.
- **IMG-2 to IMG-4 (the owner's config and precedence).** The owner can add IDs in one file of their own,
  `$XDG_CONFIG_HOME/gatedtrain/images.json` (default `~/.config/gatedtrain/images.json`), with the same schema rules and
  the origin `user-built`; an entry needs a recipe commit or a Containerfile hash. The file can only add IDs to logical
  images the lock names: it cannot invent a logical image or edit or remove a lock entry (IMG-2). It is read without
  following links and must be a regular file owned by the running uid that group and others cannot write; a file that
  is not is refused, not ignored (IMG-3). Precedence: lock entries first, then the config's in file order; a config that names an ID the shipped lock lists is
  refused (IMG-2), so there is no overlap to resolve. No environment variable, command-line flag or project file adds an accepted ID, since an
  agent controls its own environment and project; an unknown logical image is refused (IMG-4).
- **IMG-5 and IMG-6 (the commands).** `gatedtrain image list` shows the accepted IDs with origin, recipe and source; with the top-level `--json` it also
  gives the sha256 of the lock it read (`lock_sha256`), informational until release hashes exist to compare it with.
  `image check LOGICAL --ref REF | --id ID` exits 0 when the image is accepted and 1 when it is not, printing the
  `image add` command; the ID of a reference comes from `docker image inspect`. `image add` records an image the owner
  built, at a terminal or with `--yes`, atomically, mode 0600; it only adds, says that the report will flag the image,
  and there is no remove command (the file is the owner's). The entry is recorded for provenance only: the packs adopt
  `accepted_images(logical)` in a later release, so for now it changes nothing for gating (§18.7).
- **IMG-7 to IMG-9 (provenance in the report).** The driver's job totals sent with `report` (the `compute.backend`
  block, cooperative, AN-10) gain `images`: for each distinct trainer image ID of the project's job records, its logical
  name, origin, recipe and source (`lock`, `owner_config` or `unlisted`). The keeper does not trust the declaration: it
  validates its shape and re-derives `in_maintainer_lock` from its own copy of the shipped lock, which in separate-user
  mode lies in code the user's account cannot change, whatever the driver sent; an ID outside the maintainer lock is
  flagged `user_added`. For an ID the lock lists, the keeper fills in the logical name, origin and recipe from the lock
  (`declared_by: keeper`). For any other ID the only declaration kept (`declared_by: driver`) is `source: owner_config`
  with origin `user-built`, a logical name and a recipe; every other claim, such as `maintainer-built` or `source:
  lock`, is reduced to `source: unlisted` with no name, origin or recipe, so a signed row never contradicts itself; the
  same ID twice is refused (IMG-8). The report also signs the sha256 of the lock bytes the keeper checked against
  (`images_lock_sha256`). `report.md` has one line per image (IMG-7) saying that the keeper recognises the ID (or that it is user-added) and
  that the driver declares that jobs ran in it, followed by the limit line "not observed: job records are the driver's
  (agent-writable); the keeper recognises an image ID but never saw which image ran"; a reader refuses (AN-14) an
  image entry that is malformed or contradicts itself instead of rendering it. The report request degrades one thing
  at a time: a job directory without its record (a submit cut short) is no job, an unreadable image list still sends
  the job totals, with a warning, and the driver retries without `images` only for an older keeper's exact refusal of
  the `compute` block, never for another AN-10 refusal. A report without `images` (an older driver) is valid.
  `verify` prints a warning for each user-added image and for a report whose jobs have no image list, and prints the
  lock hash and the not-observed limit line; `images_lock_sha256` is informational until release hashes are published
  to compare it with, and in same-user mode the lock file is writable by the user. `--require-maintainer-images` makes
  `verify` exit 1 for a user-added image, for a project with no report, and for any report that does not list at
  least one keeper-checked image (no backend totals, zero jobs, an empty list or undeclared images state nothing), so
  it passes only when every listed image is in the maintainer lock (IMG-9).
  Limits: the provenance is the driver's declaration checked only against the keeper's own lock: the keeper
  recognises the ID, the driver declares that jobs ran in it, and nobody observed which image a container really ran; the owner's config
  can be edited by anything running as the owner.
- **Recipes.** The images are built from recipes shipped in `containers/` of the prototype (the Tier B image from NeMo
  RL's own Dockerfile at the pinned commit, and the two derived images that change the ownership of the ten vLLM files
  NeMo RL patches at start-up, which a rootless host needs because the container's root is the owner and the job drops
  all capabilities). The ID of a source build is host and time specific, so a user's build is accepted only through
  `image add`, and the report says so.

### 18.12 Campaigns (revision 30)

A campaign runs several rounds of improving one model against three kinds of sealed set that the keeper holds: S for the
rounds, C for one closing test, and R for regression sets. The person confirms the campaign once and approves each
round; the agent trains the rounds and sees one bit per round. The campaign adds no statistics: the gate library (§3),
the alpha-investing rule (§18.5) and the five trust stages are unchanged, and each sealed set has its own ledger. This
section defines the campaign, its rule AN-37, the sets and their sizes, the keeper's ops, what the agent sees, the
decoding and what the scores estimate, the keeper mode of a campaign, and the closing report.

**AN-37 (campaigns).** A campaign is opened on a target file with a confirmed claim (scorer, direction, round margin and
closing margin), caps (`max_rounds`, 1 to 8; `max_consecutive_fails`, 1 to `max_rounds`), a GPU budget (above 0 and at
most 100,000 hours, the same bound EXT-264 puts on the host file's `gpu_cap_h`) and the start model's files (each name 1
to 255 characters, no path separator, not `.` or `..`, no control character). A campaign id is never a project id at the
same keeper, and one campaign runs per target set. Every argument is checked and the data are sized before anything is
stored. The person confirms the campaign once and approves each round, both from the owner uid only; the confirmation
sentence must name every value the keeper lists for it, the decoding included (§18.12.4). A round opens only when the
earlier rounds are finished and the keeper admits it: the cap on sealed attempts, the cap on consecutive rounds that
were not accepted, the wealth of S and of every R set, and a GPU reserve that keeps one more round plus the closing test
inside the budget. A round's candidate files must have plain names (the same rule as the start files), because they
become the chain head. The regression check and the closing test run on the model records the keeper kept at `evaluate`;
after the close nothing more is tested on the campaign's sets. The person's waivers are the regression guard
(`no_regression_guard` at the open, named in the confirmation sentence) and, at the close, `abandon_pending` and
`skip_closing_test`, which come from the owner uid only; the report states each. `campaign_approve_round` and
`campaign_round_open` settle an attempt on S that a crash left open (gated when its per-item records were stored, else
not passed), so the next round does not wait for the crashed project's `report`; they settle only after the checks that
do not need the settled round (the owner uid, the arguments, the sentence's campaign and round, a round already opened
or not the next one, the round's approval, a new project, the campaign's state and its mode policy), so an op refused
for one of those leaves the attempt open, and admission and the GPU hours the approval sentence names are checked on the settled round, so `campaign_round_open` without an approval is refused with the `approval` field before any admission field. The GPU hours that the round plan, the status and the reserve count include the containers an open attempt on S, C or R already ran (the rows its settle signs), so the status shows the hours rising after each arm's container before the settle, and the settle that `campaign_approve_round` makes does not change the hours the person was shown. A refusal carries the rule and a fix text and never a value derived from a sealed set.

**§18.12.1 Sets, sizes and alpha.** The target file is split by the keeper: S and C each get the rows that the larger of
two superiority plans needs (S at the round MDE, default 0.05; C at the closing margin plus the round MDE over a null at
the closing margin, which is the same distance and so the same size), taken in the data hash's order, and together at
most half of the file's distinct rows; the remaining rows are released as training rows. With the default MDE and the
usual planning values that is 1,595 items in each of S and C and 6,380 distinct rows in the file. Each R set comes from
a file of its own, at most 3 per campaign, planned for non-inferiority at its margin (default 0.05: 3,190 rows). When a
file is smaller than its plan the keeper refuses before anything is stored, and takes it only with
`accept_inconclusive`, which sizes S and C for the largest effect the rows support and says so in every report (AN-6
carries over). Each set has its own ledger. S takes at most `max_rounds` granted attempts (a round abandoned before its
grant takes none). R takes at most `max_rounds` round tests (one per round whose S test passed) and one closing test. C
takes one test, at the close, and only when a round was accepted. A round is accepted when its S test passed and every R
set held, tested against the start model (model_0). An R set whose ledger cannot bid at a round test is not tested and
counts as not held; at the closing test it is not tested either, and the report then cannot be a PASS (headline
`regression_guard_not_completed`). The headline is one of `PASS`, `no_gain_found`, `closing_test_not_passed`,
`regression_guard_not_completed`, `regression_not_held` and `closing_test_not_run`; PASS requires the closing test on C
and the closing test of every R set to pass.

**§18.12.2 Ops, signed kinds and the guarantee clause.** The keeper's campaign ops are `campaign_open`,
`campaign_add_regression`, `campaign_confirmation_plan`, `campaign_confirm`, `campaign_round_plan`,
`campaign_approve_round`, `campaign_round_open`, `campaign_round_abandon`, `campaign_check_regression`,
`campaign_account_gpu`, `campaign_close`, `campaign_status` and `campaign_records`; an enrolled round project also asks
`campaign_round_base` (the chain head: the file names and hashes the round's baseline must list) and
`campaign_round_sizes` (the set sizes its `intake_seal` plan shows). The campaign is stored under `campaigns/<hex>/`
with its document, its rounds, its signed records, `mode_seen.json`, the model records it kept and, after the close, its
report. The signed kinds are `campaign_open`, `campaign_confirmation`, `round_open` (steps `approval` and `open`),
`round_result` and `campaign_report`. A campaign's own tests on C and R name `owner {kind: campaign, id}`, a `purpose`
(`round` or `closing`) and a `round` in place of a project id.

Changes to the existing keeper ops, for an enrolled round project and for ordinary projects:

- A set that belongs to a campaign is evaluated only for a project that is enrolled in one of its rounds, and only on S;
  C and the R sets are tested by the campaign alone. An enrolled project gets one sealed attempt.
- The baseline of an enrolled round's attempt must list the chain head's files, checked by file hash at `evaluate`; for
  the campaign's attempts the baseline cache is keyed by the file hashes, so a new reference to the same files hits it.
- An enrolled project's registration must carry the campaign's confirmed scorer, parameters, direction and round margin
  and the campaign's pinned decoding (AN-8), and signs the stronger of its own policy and the campaign's
  (`require_keeper_mode`, §18.12.5).
- The `report` of an enrolled project runs the round's regression check and returns a signed `round_result`: the round
  number, the one `accepted` bit and the alpha numbers of the S ledger's settle; it does not close the set. The `gate`
  of an enrolled project returns the settle and the round number, no gate summary, and its `status` does not separate
  FAIL from INCONCLUSIVE.
- `campaign_check_regression` is refused after the close.
- The ops that may run several sealed tests in sequence (`SEQUENTIAL_TEST_OPS`: `campaign_check_regression`,
  `campaign_close` and `report`) make the client wait one long-op deadline per test, so the `report` of every project,
  campaign or not, waits up to four.
- An ordinary project's registration must hold one superiority clause (AN-7). A non-inferiority clause is registered
  only by a campaign's own regression and closing tests; a project can no longer register a `non_inferiority` or
  `equivalence` clause.

The guarantee text (§18.9, `Guarantees`) gains a campaign clause: "a campaign's round set is scored only for the round
projects it enrolled and its closing and regression sets only by its own operations, within the caps the person
confirmed, and the closing set only once, at its close", and it names the campaign's confirmation and round approvals as
only as strong as the user's own account. A separate-user keeper states the new text for every set, campaign or not;
`verify` still accepts the revision 25 text, which every separate-user keeper of gatedtrain 0.5.0 to 0.7.x states, and
reads the separate-user mode from it.

**§18.12.3 What the agent sees.** Per round the agent sees the round's state, one `accepted` bit, the alpha numbers of
the signed round result, the wealth of S and of C, `r_can_fund` (one bit for all R sets: whether every set's ledger
could fund a round test and the closing test after it; null when the regression guard was waived) and the GPU hours used
(the driver-reported ones and the keeper's own, labelled). It is never shown a score, an effect, an interval, FAIL
against INCONCLUSIVE, a status reason, or which of S or R was the reason a round was not accepted. The signed report at
the close is the only place where effects and intervals appear. Leakage (an argument, not a proof): S's alpha numbers
already show per attempt whether S passed, and nothing else about S; whether R held can only be learned for rounds whose
S test passed, because R is tested only then. The limit of that argument is stated in §18.7: the GPU hours include the
keeper's own time on the regression sets, so a round that failed on S can be told from one that failed on R.

**§18.12.4 Decoding and the estimand.** `campaign_open` may take a deployment `{sampler, eval_seeds}`. It is checked
with the registration's own sampler and seed rules, refused before anything is stored when it fails them (under the
campaign rule), and pinned from the start: the confirmation sentence must name the decoding mode, the temperature and
the samples per item, and every round, round 1 too, must register that deployment (AN-8). Without a deployment the
sentence says "decoding mode not pinned until round 1", and the first granted round pins the sampler, the evaluation
seeds and the samples per item for every later round. The other statistical fields of a round's registration are not
pinned. The confirmation clause, sampled, reads: "every model answers with sampled decoding (temperature 0.7, top_p 1,
at most 1,024 new tokens, 4 samples per item under seeds 11, 12, 13, 14); each score is the mean over the 4 samples, an
estimate of the expected score under this sampler, not a greedy score"; greedy: "every model answers with greedy
decoding (temperature 0, one sample per item); each score is the greedy decoder's score". The numbers are the
deployment's, shown exactly.

The campaign report states what its scores estimate: `decoding` holds the pinned deployment, `pinned_by`
(`confirmation`, `first_round`, or null when no round was granted) and a line, sampled: "decoding: sampled, temperature
0.7, top_p 1, max_new_tokens 1024, 4 samples per item (seeds 11, 12, 13, 14); scores estimate the expected score under
this sampler"; greedy: "decoding: greedy, temperature 0, one sample per item"; with no deployment: "decoding: not pinned
(no round registered a deployment)". The known limit `decoding`, sampled, reads: "sampled decoding: each score is the
mean of 4 samples per item at temperature 0.7 and estimates the expected score under that sampler as the keeper's
inference engine runs it; it is not a greedy score and must not be compared with one; the samples are not guaranteed to be bitwise reproducible across runs (one repeated sampled evaluation in a second container differed), so another run may draw a different sample of the same quantity; the interval includes this sampling noise because each item's score already
contains it; the sampled baseline's draw is cached by file hash and reused across rounds"; greedy: "greedy decoding: the
score is the greedy decoder's score on the sealed items, not comparable with a sampled score; determinism was checked by
one control seed in the same container (AN-26), not across processes". The signed text names no scenario pack's numbers,
because every sampled campaign report carries it. `campaign verify` recomputes the `decoding` block, its line and the
limit from the deployment that the confirmation and every closing and regression test registered, and refuses a report
that states another.

**§18.12.5 Keeper mode.** Every campaign op takes the mode the keeper observes for its own connection, never the mode of
an earlier op. An op that signs, grants or changes the campaign records that mode on S, C and every R set and in
`campaigns/<hex>/mode_seen.json` (once per mode, never removed); a refused op records no mode; the read-only ops
(`campaign_status`, `campaign_records`, the plans, `campaign_round_base`, `campaign_round_sizes`) record none.
`campaign_approve_round` and `campaign_round_open` check the policy without recording the mode before they settle a
crashed attempt. The campaign's mode is the weakest of its own record, its sets' records and the signed claims on them.
The policy `require_keeper_mode` (`any` or `separate_user`) is fixed and signed at the open, together with the mode
observed for the opening connection; a requirement the keeper cannot meet is refused before anything is stored. Every op
that leads to a sealed test is refused (AN-28) when the mode does not meet the policy, round projects included, whose
registrations sign the stronger of their own policy and the campaign's. `campaign_round_abandon`, `campaign_account_gpu`
and a close that runs no test record the mode but are never refused for the policy, because they spend nothing. The
registrations of the C and R tests sign no mode, since one registration serves every round of a set; each test's claim
carries the mode. The confirmation, approval, `round_open` and `round_result` records sign no mode; the mode is signed
in `mode_seen.json`, the claims, the `campaign_open` record and the report.

**§18.12.6 The report and `campaign verify`.** The signed `campaign_report` is `schema_version` 2 (the project report's
schema is 3). Besides the headline, the claim, the caps, the rounds with their reasons and alpha numbers, the closing
tests with effects, intervals and power, the exported ledgers of every set, the campaign's own registrations and the GPU
hours, it states `keeper_mode` (the campaign's weakest mode, so a round project's same-user op on S counts),
`modes_seen` (each mode with the first time it was recorded) and `require_keeper_mode`. Its guarantee text is that of
the mode, and in same-user mode the headline line ends with the qualifier that a project report's headline carries. The
GPU hours are shown with their source: the keeper's own, from its signed records, and the driver-reported ones, which
are cooperative.

`campaign verify` checks the records against a trust anchor chosen as `verify` chooses one (the keeper's own key with
the kernel's attestation of its listener, AN-29, a fingerprint from outside, or none) and replays every ledger (AN-15).
It states the mode with `verify`'s fields. The effective mode is the weakest of the attested claim, the report's mode,
every round project's evidence and every signed claim. Exit 0 needs an anchor (a keeper under another OS user without
rootful Docker access, or a fingerprint), a separate-user effective mode (an unknown mode is not one), no report that
states another guarantee, every round project found, and no warning from a round project's own `verify`. `--accept-mode
same-user` turns exactly a same-user result into exit 0, with every round project verified and none of unknown mode. The
campaign's policy, and any round project's, is checked against the evidence whatever the option (AN-28, exit 3). A
report at any other `schema_version` than 2, or whose mode contradicts its text, its `modes_seen`, a claim it exports or
the open's policy, is refused (AN-14).

### 18.13 Scenario capabilities beyond text generation (revision 31)

Revision 30 left the AI-native path with one kind of evaluation: a batch generator that runs the model under test, a
scorer that compares its prediction with a label, one superiority clause, an LLM sampler and training data that travel
through the keeper in one file. This section lets a scenario pack declare five more things, each opt-in: a model-based
evaluator or a simulator that runs beside the model in the generator's container (AN-38), a sampler that is not an LLM
sampler (AN-39), items without a label (AN-40), guard clauses beside the one superiority clause (AN-41), and training
data that stay with the user (AN-42). The alpha-investing rule (§18.5) and the five trust stages are unchanged; the gate library gains one interval variant, the
studentized cluster bootstrap (§3.4, revision 33), which guard projects use. A pack that declares none of them, and a registration that carries none of the new fields, behave and hash
as in revision 30, byte for byte. The capabilities exist under the keeper only: on `InProcessTrust` (§18.3), which
protects nothing, a pack that declares one is refused at `preregister`, the first stage that names the pack, before any
claim (a project does not know its pack at creation or at intake, so no refusal that depends on what a pack declares is
made earlier; where a rule below needs the pack's declaration at intake, the stage states it, as AN-40 does). A campaign
(§18.12) opens and enrols rounds only for a pack that declares none of them, refusing at the point where the campaign's
pack is first known: it refuses a pack with assets, a sampler kind, `label_policy: "none"`,
guards or `training_data: "reference"`, because its code reads the LLM sampler keys and pins them across rounds. Code
that a model or an agent writes is not part of this revision: no stage executes it (§18.12 and AN-4 unchanged), and a
design that would allow it is a separate revision.

Every statement in this section is about what the keeper checks. Where a check catches an honest mistake and not an
agent that works around it, or holds only where the keeper's uid is not the user's (AN-27), the text and the report say so.
A rule's text amends the earlier rule it touches in the rule itself (AN-6, AN-16, AN-18, AN-25, AN-26 carry one sentence
each that names AN-38 to AN-42; change table R31-10).

#### 18.13.1 Generator assets

**AN-38 (generator assets).** A batch generator may declare `assets`, a list of asset names (default none). An asset is a
read-only directory that holds what the generator needs besides the model under test: the weights of an evaluator model
(an OCR engine, a speech recogniser, a speaker-embedding model), the base weights that an adapter-only candidate needs,
or the code and data of a simulator. The keeper mounts each declared asset read-only at `/assets/<name>` in the
generator's container and mounts nothing else that is new: the container keeps no network, a read-only root and one
writable output (AN-25, which AN-38 extends by these mounts and no others), and the generator's command line is
unchanged. A metric on this path is the scorer, the generator's script and its assets together: the registration binds
the scorer and the script by name and by the environment record below, and the assets by hash.

- *Owner-side asset lock.* The keeper takes the directory of an asset from the owner's own settings (a keeper option and a
  layout key, as for the eval tree, AN-34 and AN-35), never from a pack, a project or the environment, so the lock holds
  no path. The lock is a file with a schema and validation, a trust rule for the file, a precedence and no widening from
  the environment, as the image lock is (IMG-1 to IMG-4). It is read from a keeper-owned or root-owned location that the
  keeper option names; the user's home or configuration directory is never a source. An entry is `{name, kind,
  manifest_sha256, licence, provenance, independence, added_by, added_on}`; `kind` is `evaluator_model`, `base_weights` or
  `environment_code`; `independence` states, in the owner's words, that the asset was built without the sealed items (an
  evaluator trained on them, or a simulator that holds reference answers, would hold labels). Every free-text field (and
  the pack's `label_free_statement`, AN-40) is one printable line: no control character, no newline, no escape sequence,
  checked when the lock and the pack are loaded, so a file cannot forge a line of the report or of the person's terminal
  (as the image lock does). An entry that is not in a root-owned lock is marked `user_added` in the signed record and in
  the report, because a file in the user's account is no boundary against an agent in that account (the image lock's own
  limit, IMG-4): it can state false provenance but cannot make a bad directory pass the ownership rule below. Adding or
  changing an entry is the owner's recorded act, and commands in the manner of IMG-5 and IMG-6 list, check and add
  entries; an agent never widens the lock. The manifest is the canonical JSON of the sorted `[relative name, sha256]`
  pairs of the directory's regular files and `[relative name, "link:" + target]` pairs of its links, the form of an eval
  tree's record (AN-13). That form holds no empty directory, no mode bit (the execute bit) and no non-regular node, and a
  link by its target text; an asset whose behaviour depends on them is not covered, and a FIFO, socket or device file in
  an asset is refused.
- *The keeper's check.* An asset directory passes the eval tree's ownership rule (AN-13: owned by the keeper's uid or by
  root, writable by no other uid, no link that leaves the configured directories). Its manifest is computed when the
  keeper starts and compared with the lock, together with a stat fingerprint taken before the hashing and again after it
  (a difference refuses the start, so an edit during the minutes of hashing a large asset is not baked into the baseline): the sorted path, size, modification time, change time and inode of every node inside the
  asset, and for each directory above the asset root only its device, inode and owner uid, with no time or size (a change
  to a sibling of the asset moves an ancestor's times and must not refuse a run; the replacement of an ancestor
  directory changes its inode and does). Before every container run the keeper takes the
  fingerprint again and compares it, without hashing contents: a difference refuses the run before the grant, and a
  second comparison when the run's specification is made refuses it after the grant, which settles as a crash (AN-9), and
  a third comparison after the container exits settles the attempt as a crash too, so that no attempt is scored on bytes
  that changed during its run. If any asset
  of the lock fails these checks at start (missing, owned or writable wrongly, a special file, a manifest that differs
  from its entry), the keeper refuses to start and names the asset: an owner who locked an asset asked for it, a keeper
  that started without it would serve projects whose registered asset it cannot supply, and removing the entry (an
  owner's recorded act) is the way to start without it. Later checks (the fingerprint before each run) refuse that run
  only. The manifests and the
  fingerprints are part of the keeper's signed environment record, and the report says what that is: "hashed when the
  keeper started; a stat comparison before each run; not hashed again". The files of an asset are opened without following links and without blocking on a special file. A change by the owner
  uid or by root that keeps size, times and inode is not detected, nor is a write through a mapping opened earlier (times
  update lazily), nor the swap of an ancestor directory away and back (only its device, inode and owner are kept), and a same-user keeper's uid is the user's, so there the ownership rule and
  the stat comparison hold nothing back from the user's own account; the mode line (AN-27) says so, and an asset is as
  strong as that account. Assets are mounted, not copied (the model files are copied, AN-13), so a large asset costs its
  hashing at start and no copy per attempt; a keeper-owned cache of per-file hashes keyed by the fingerprint may let a
  restart hash only what changed.
- *The generator's script.* The script is bound by the environment hash only for as long as the keeper has not restarted, so
  the keeper also takes a stat fingerprint of each generator script before the environment record is hashed and again after
  it (a difference refuses the start) and compares it before the grant, after the grant and after the run, as for an asset;
  a script path that is a link is refused at start. The pack's other distribution files are covered by the environment hash
  taken at start and not fingerprinted again, and the report's limit says so: "the script is checked by a stat comparison
  before each run, the pack's other files are not".
- *Registration.* The registration carries `generator_assets: {name: manifest_sha256}` for exactly the assets its
  generator declares (an optional key; absent for a generator without assets) and, for any project that uses a capability
  of this section, `environment_sha256`, the hash of the keeper's signed environment record at the time of `register`
  (the pack's files, the generator's script and the image are in it, AN-13). `preregister` writes the hashes the
  keeper reports for them. `register` refuses a value that differs from the keeper's own (AN-7), a missing or surplus
  name, and an asset the lock does not hold. `evaluate` refuses, before the grant (AN-8), an arm whose assets differ from
  the registered ones, and a keeper whose environment hash differs from the registered one (a pack upgrade or a changed
  script between two attempts of one project is then a refusal that costs no alpha, and the project registers again).
  The baseline cache key (AN-8) includes the registered assets and `environment_sha256`, so a baseline scored with one
  asset set or one pack version is never reused with another, and the claim record and every container run's signed
  record name the asset manifests and the environment hash they ran with.
- *Baseline from a pack-locked policy or base weights.* The baseline arm is either the model files listed as before or an
  asset of kind `base_weights`, which the registration names (`baseline_asset`). This is how an adapter-only candidate
  and a pack that ships an owner-pinned baseline (a base policy of an environment pack, which has no pretrained model
  and, under AN-4, cannot have one trained in the pipeline before `preregister`) are registered: the base model of AN-7 is
  then identified by that asset's `manifest_sha256` (not by a model file list), the registration holds it in
  `generator_assets` like any asset, the baseline cache key and the signed records carry it, and the lock entry's
  `provenance` says how the policy was made (outside the pipeline, by the owner) and `independence` that it was made
  without the sealed items. AN-4 is unchanged: nothing is trained before `preregister`, the baseline is an existing,
  hash-pinned object. Every candidate arm still lists non-empty model files, and the pickle rule below applies to them. What the container sees:
  every arm of the registration gets the declared assets, the baseline's `base_weights` asset among them, read-only at
  `/assets/<name>`; the candidate arm gets the keeper's copy of its model files at `/in/model` (AN-13) and the baseline
  arm of a `baseline_asset` registration gets `/in/model` as an empty read-only keeper-owned directory (it has no model
  files, and nothing is copied for it). The generator tells the arms apart only by whether `/in/model` holds files, reads
  the base weights from `/assets/<name>` and applies the candidate's files on top when there are any; the command line
  and `/in/sampler.json` are unchanged and name no arm, so nothing about the arms reaches the generator that it could
  not see before. The baseline's identity in the claim, the run record and the baseline cache key is the asset's
  manifest hash, not a model hash. The baseline record that the keeper uses is its own: of what the agent sends it takes
  the `generator` only, requires that it list no model files, and sets the private marker for the empty directory itself (a
  key of that name in an agent's record is dropped); the registered base is the asset's manifest hash, and `evaluate_sealed`
  accepts a base model reference whose hash is not the registered base for such a registration.
- *Simulators and native dependencies.* An asset of kind `environment_code` is a directory of any content the owner
  locks: a simulator's code and data, a built tree of Python packages with compiled extensions, shared libraries, built
  from sources that the keeper's own eval tree (wheels only, AN-13) cannot install. The generator's script puts it on its
  path from `/assets/<name>`. The keeper checks the directory by its ownership, manifest and stat fingerprint as for any
  asset and does not interpret it; that it loads in the container (the image's libc and interpreter ABI, a writable
  place for what it generates, which is only `/out` and the tmpfs) is the pack's own test and is not checked by the
  keeper, and a native executable depends on a mode bit that the manifest does not hold (see the manifest scope above), so
  the generator starts such code through the interpreter or a library. Native code in an asset runs in the container with
  the container's limits (no network, read-only root, the keeper uid as root, AN-25) and is as trusted as the owner who
  locked it; the lock's `provenance` names how it was built.
- *What an asset is not.* The keeper's mounts never hold sealed content: the sealed inputs reach the container only at
  `/in/items.jsonl`, no label is ever in it, and its only output is `/out` (AN-25). The keeper does not check the bytes of
  an asset for sealed content; the lock's `independence` is the owner's statement and the report prints it. The
  generator's script is not an asset; it is a file of a distribution in the keeper's environment record, and the code hash
  binds that file only, helper modules being covered by the environment record alone. A generator that returns an
  evaluator model's reading as its prediction makes that model and that script a part of the metric's definition: the
  scorer sees `(prediction, label)` and never the input, so a label-free metric that needs the input is computed in the
  generator, and the report lists each asset with its kind, manifest hash, licence, provenance, independence statement
  and whether it is `user_added`. The rule that model files are data only (`.safetensors`, `.json`, `.jsonl`, `.txt`,
  `.jinja`, AN-13) applies to the candidate's model files, not to assets, which the owner locks.

#### 18.13.2 Sampler kinds

**AN-39 (sampler kinds).** The registered sampler may carry `kind`. A sampler without `kind`, or with `kind: llm`, is
today's sampler (`name`, `temperature`, `max_new_tokens`, `top_p`, `enable_thinking`, `decoding`), checked as before,
including AN-26 and `REG-GREEDY`. Any other kind is declared by a scenario pack in `sampler_schemas`: `{kind: {keys,
determinism, max_draws, seconds_per_item_seed}}`, where `keys` is a closed set of names, each with a type from `int` (with
`min` and `max`), `number` (finite, with `min` and `max`), `bool` and `enum` (strings), and nothing else (no nested value,
no free text). The names `name`, `kind`, `decoding`, `temperature`, `max_new_tokens`, `top_p`, `enable_thinking` and
`seeds` are reserved: a schema that declares one, or a kind named `llm`, is refused when the pack is loaded, and the
control-seed check keys on the kind's `determinism`, never on a key called `decoding` (so `is_greedy` stays the test of the
LLM sampler only, and a pack's key cannot turn the check off or on). The registration holds `sampler: {kind, ...the
kind's keys}` and `sampler_schema_sha256`, the hash of the canonical JSON of the declared schema. The keeper refuses
(AN-7) a kind no installed pack declares, an unknown, missing or ill-typed key, a value outside its bounds, and a schema
hash that differs from the installed pack's; a pack cannot widen its keys after registration, since the schema is hashed
into the registration and the pack's files are in the keeper's environment record. A kind belongs to a
pack that also declares a batch generator, and a registration that names a kind is accepted only with a batch generator
of that same pack (a per-item generator and another pack's generator are refused). A project that uses a kind is a
project that uses a capability of this section, so it also registers `environment_sha256` (§18.13.1), `evaluate`
refuses a changed one before the grant, and the baseline cache key carries it. The generator receives the sampler
unchanged (`/in/sampler.json`, AN-25). The keeper checks the keys and does not interpret them. Integer and number bounds
of a schema, and a value, lie within the canonical JSON range (at most 2^53 in magnitude) and `seconds_per_item_seed` is
at most 10^9, checked when the pack loads and naming the field; the worst-case confirmation clause of a kind (32 keys, an
enum value of 128 characters) fits the 4,000 characters of a confirmation sentence, checked when the pack loads.

`determinism` is `seed_free` or `sampled`. `seed_free` means that the generator's output does not depend on the seed (a
control policy; an LLM under greedy decoding is the same case): the registration holds exactly one evaluation seed (its `max_draws` is fixed at 1; a schema
that declares another is refused when the pack is loaded) and `evaluate` runs the control-seed check of AN-26 on every arm (AN-26's text names `seed_free` kinds), so a generator whose
predictions under a seed the registration does not name differ is refused. The known limit `seed_free` states the
same-process caveat of AN-26: the control pass runs in the same container as the registered pass, so an output that
depends on wall-clock time or on GPU reduction order passes the check and may differ in another process, where a cached
baseline is reused. `sampled` means that the output depends on the seed (the noise of a diffusion sampler, an LLM above
temperature 0): the registration holds one or more evaluation seeds, at most `max_draws` (the pack's bound, itself bounded
by the framework constant `MAX_SAMPLED_DRAWS`, which is 8 and lives in `limits.py` with a test in
`tests/test_single_source.py`; raising it is a design revision), as sampled decoding does (§18.12.4), the check of AN-26
does not apply (a seed-dependent output would fail it by construction), and the report's known limit says that the draws
are not guaranteed to be bitwise reproducible across runs and that the baseline's draw is cached by file hash and
reused. That reuse makes the tests of later attempts dependent through one shared baseline draw, which the
alpha-investing argument does not assume (§18.5); the limit says so, as revision 30 does for sampled LLM decoding. The
choice of `determinism` is the pack's and is hashed into the registration; a pack that declares `seed_free` for a
generator whose output depends on its seed fails its first evaluation, which is the check working.

The values of a kind (a guidance scale, a number of steps, a noise level) are the setting of both arms and are chosen by
the agent, which could pick the one at which its candidate wins. The confirmation sentence of AN-18 therefore names the
kind, its determinism, every value, the number of samples per item and the seeds (campaigns do this for LLM decoding, §18.12.4), and the keeper
enforces it: `register` of a kind recomputes the clause from the registered sampler, schema and seeds and refuses unless a
confirmation of the same project, matching the registration (AN-18), contains that clause as a delimited whole (§18.13.4),
and `confirm` shows the clause of the project's latest deployment so that the owner sees what is confirmed.

*The cap of 8 draws.* One attempt costs the same alpha whatever the number of draws (§18.5), so the cap is not an alpha
price; it bounds the generator's time and the damage of a timeout. At the time limit of 1,200 s (AN-25) and 8 draws a
sealed set of n items needs `seconds_per_item_seed` of at most 150 / n (n = 150 at one second, 1,500 at 0.1 s), so a
larger cap would admit only faster generators or smaller sets, while a timeout after the grant costs
alpha_j / (1 - alpha_j) of the set's wealth, shared by every project on the set (AN-16). Eight draws also leave one eighth
of the single-draw within-item variance (the between-item variance is unchanged by any number of draws), so more draws
buy little. The value is the first implementation's choice (the prototype's `limits.py`) and is now the rule.

*Time budget.* The pack declares `seconds_per_item_seed`, a measured upper bound of one item under one seed for its
generator at the schema's largest values (an agent who picks the largest `steps` the schema allows must not exceed it),
with its provenance (source, n, date). `register` refuses, before any alpha is spent, a registration for which
`n_sealed * passes * seconds_per_item_seed` exceeds the generator's time limit (AN-25), where `passes` is the number of
evaluation seeds, and one more for the control pass of a `seed_free` kind. A container that runs past its time limit is a
crash after the grant that costs alpha_j like any other (AN-9) and the report counts it apart from other crashes; the
registration check exists so that a set's wealth, which every project on that set shares (AN-16), is not drained by an
attempt that cannot finish.

#### 18.13.3 Label-free items

**AN-40 (label-free items).** A scenario pack may declare `label_policy: "none"` (default `"required"`), and each of its
scorers that is usable on label-free items declares `label_free: true` together with its own `label_free_statement`, a
non-empty text of at most 500 characters, one printable line, that says, in the pack's words, which property of the
outputs that scorer measures and how the training reward relates to it. For every other pack AN-6 stands as written: data
without a verifiable answer or label per example are refused (AN-6 carries a sentence that points here). The rule has
five parts.

- *Intake.* The `intake` op takes `label_policy` (default `required`); the keeper knows no pack at intake, and neither does the
  project (the pack is named at `preregister`, after `intake_seal`), so the policy comes from the intake stage's decision
  file (`label_policy`, default `required`, `none` only when the person's decision says so), is sent in the op and is
  recorded in the signed intake record. It is a statement of the stage, not a fact about the pack; it is checked against
  the pack at registration in both directions (below), so a set sealed under a policy that the pack does not have is
  refused there before any alpha is spent and cannot be used with that pack. Under `none`
  a row is `{"input": X}` or `{"input": X, "label": null}`, and a row with any other label is refused with its line
  number: a file that mixes labelled and unlabelled rows, or a labelled file offered as label-free, is refused, so a label
  can never be dropped silently. Under `required` a missing or null label is refused as before; `parse_rows` keeps
  `required` as its default, and a campaign passes no policy. When an intake reuses a sealed set of a byte-identical file
  (AN-16, which only hash-checks the file), the stated policy is compared with the policy recorded for that set and a
  difference is refused at intake. The keeper computes and shows no label counts for a label-free set. Rows are still
  deduplicated by their input.
- *Registration.* The registered pack's `label_policy` must equal the sealed set's, in both directions, and the
  registration records it; `register` also refuses a pair of pack and generator that does not match (the pack named in the
  registration must declare the generator), as AN-39 does for a kind, so that the refusal does not wait for `evaluate`. A scorer is usable on a label-free set only when it declares `label_free: true` (the optional
  key of a pack scorer's declaration, AN-17), and a library scorer never has it. A scorer that does not declare it is
  refused on a label-free set, and a scorer that declares it is refused on a labelled set, in both cases at registration,
  before any alpha is spent. The declaration is needed because the existing check that a label is one the scorer takes
  (`label_ok`) is true of a null label for the library's `exact_match` and for every pack scorer that leaves `label_ok` out, so
  without it an exact-match score against a null label would be taken for a measurement. The scorer sees `(prediction,
  label)` with a null label and never the input; a metric that needs the input is computed in the generator (AN-38).
- *The person's confirmation.* The confirmation of AN-18 is per project, as it is for every project. For a label-free set
  its sentence must contain, besides the values AN-18 lists, the framework's fixed sentence, which a pack cannot change:
  "No ground truth: these items have no correct answers. The deciding metric measures <property>. A PASS means that
  <property> improved on held-out inputs; it does not mean that the outputs are correct or better.", with `<property>` and
  the statement of the registered scorer given verbatim. `register` refuses a label-free set unless the same confirmation
  record that matches the registration (scorer, parameters, direction, margin, AN-18) contains both, so a confirmation of
  one scorer cannot carry another scorer's registration; the record holds the sha256 of the statement it showed, and a
  confirmation of another project does not count. What this confirmation is: the keeper records that it came from the
  owner's uid, not that a person typed it (the known limit `metric_confirmation`, AN-18), so an agent with the user's
  shell can make it. The protection is the pack the owner installed, which fixes the policy and the statements, the fixed
  sentence in the report and the headline qualifier, and the `label_free` limit repeats the `metric_confirmation` limit.
  This rule does not claim that the agent cannot relax the metric.
- *The keeper's setting.* A keeper registers a label-free set only for a pack that the keeper was told to allow: the
  keeper option `--allow-label-free <pack>` (repeatable; the layout key `keeper.allow_label_free` and the same option in
  `setup keeper` for both keeper modes, AN-34 and AN-35, where the pack is validated as an entry-point name and printed into
  the keeper's `ExecStart=`) names the packs, is never taken from a pack, a project or the environment, and is recorded in the keeper's signed environment
  record as `allow_label_free`. A keeper started without it refuses `register` of a label-free set before any alpha is
  spent, whatever the confirmation says. The report states the setting with the keeper mode (AN-27). In a separate-user
  keeper the option is given by the keeper's owner when the keeper is set up and the user's account, which the agent runs
  as, cannot change it: the agent cannot relax the metric by itself, and the report says "label-free allowed by the keeper's
  setting for this pack". In a same-user keeper the option is given by the account the agent runs as, which can start a
  keeper with it, so the setting is recorded and reported but holds nothing back from that account, and the report says
  so: "label-free allowed by a setting of a keeper started by the user's own account; an agent in that account can set
  it". The setting adds to the person's confirmation and the fixed sentence and replaces neither (owner decision of
  2026-12-04: both the wording above and this setting).
- *Report.* The report states `label_policy`, a headline qualifier "(no ground truth)" and the known limit `label_free`
  with the fixed sentence and the statement; `report.md` is rendered from `report.json` alone (AN-10).
- *Not covered.* A campaign refuses a label-free target file (its sets are sized and split for labelled files, §18.12).

#### 18.13.4 Guard clauses

**AN-41 (guard clauses).** Under the keeper a project's registration may hold one superiority clause and zero to two
guard clauses, in the existing `clauses` form (§3.1, §3.5) with `multiplicity: {plan: all_clauses_must_pass}`. A guard is
a blocking `non_inferiority` clause with its own `name`, its own `evaluator` (a library or pack scorer, AN-17) and its own
margin; all clauses share the predictions, the evaluation seeds and the sampler. This changes the limit of revision 30 (AN-7:
one superiority clause) to one superiority clause and at most two guards; a project still registers no second
superiority clause and no `equivalence` clause, and a campaign's own tests keep their single clauses. A registration with
`decoding: greedy` keeps the one-clause rule of `REG-GREEDY` (AN-26); a `seed_free` sampler kind (AN-39) may carry guards,
and the control pass of AN-26 then runs once per arm on the predictions that all clauses share.

- *The form of a registration.* Under a pack that declares `guards_required` or `cluster_key` the keeper accepts only the
  `clauses` form, with every required guard and the cluster key on every clause, and refuses the singular `clause` form
  whatever the driver does (the driver is the agent's code; the keeper is the boundary, and the singular form reaches no
  guard check and resamples items, not clusters). The `clauses` form may hold one superiority clause and no guard, so a
  clustered pack that requires no guard registers in it. `registration._check_multi` is extended for this: it accepts a
  library or pack scorer of AN-17 as a clause's evaluator (it took only the older evaluator ids), accepts a one-clause
  `clauses` form when the pack declares a cluster key, and holds the clause fields below. `check_contents` accepts a `clauses` form of one clause on the AI-native paths when the keeper's guard check
  runs, that is when the pack declares a cluster key and requires no guard (the one clause is the superiority clause, and the
  driver writes this form); the gate library keeps its revision 18 rule of two clauses or more, and the guard shape check takes
  one to three clauses. The singular form stays refused on such a pack. The first implementation refused the one-clause form (its delta
  15), a gap against this text that is closed in code, not in the text: a clustered superiority-only registration must
  resample clusters, which only the `clauses` form does, so refusing it would make a cluster key unusable without a guard.
- *Who decides what.* The scenario pack declares each guard it supports: `guard: {name, protects, max_margin}` on the
  scorer's pack entry (AN-17), hashed with it, and may declare `guards_required`. The keeper refuses a registration that
  lacks a required guard, a guard whose margin is above the scorer's `max_margin` (the keeper's `MAX_MARGIN` is a
  bound for a superiority margin, where a large value is conservative, and does not apply to a guard, where it is the weak
  direction), and a guard whose scorer declares none. The agent proposes; the person may only lower a margin. The `confirm`
  op takes the optional arguments `role` (`superiority` or `guard`) and `clause` (the name), the confirmation record
  holds them, and a registration's clause matches one confirmation by role, name, scorer, parameters, direction and
  margin, so a confirmation of a superiority margin cannot carry a guard. The keeper renders the confirmation sentence
  from the registered values and the plan; the record of a guard's confirmation holds `rendered_sha256`, the sha256 of the
  sentence the keeper rendered, and a sentence that differs is refused. The superiority clause's confirmation must contain
  the planning sentence that the keeper renders (the planned powers in whole percent; a rounding difference between two
  machines can only refuse a registration, never accept one). A clause that the keeper requires in a sentence (this one,
  and the sampler clause of AN-39) is compared as a delimited whole that ends with a full stop, never as a prefix, so that
  a confirmation of `... under seeds 11, 12.` does not carry a registration of seeds `11, 1`. For each guard the sentence
  states: "<name>: <what the scorer counts>; the new model may be worse than the base model by at most <margin> before
  this attempt fails (<k> planning SDs); a PASS shows it is not worse than that, not that nothing changed." It also names
  every clause, the planned power of each and the joint planned power. Known limit (AN-18): the keeper records that the
  confirmation came from the owner's uid, not that a person typed it, so in same-user mode an agent can confirm what it
  proposed; the report says so.
- *Binding of the clause set.* The clause set (every field of every clause, the pinned bootstrap and the registration's
  sampler) is bound to the sealed set at the grant of its first attempt. A registration of any project on that set with a
  different one is `post_hoc` (§3.5), so a weaker clause set cannot be tried in a second project after a failure; the keeper
  checks this at `register` and again at every grant, before the claim, so that a weak set registered before any attempt
  exists is refused at its own first grant once another set has been bound. The evaluation seeds and the number of samples
  per item are clause fields and so are bound; a retry on the same set with another sampler or other seeds is therefore
  `post_hoc` and cannot PASS (choosing a sampler after a failure would be tuning, and binding it is the safe side). The
  report states what is bound.
- *The fields of a clause.* In a guard registration the keeper accepts only the clause fields that the framework sets:
  `unit: item`; `samples_per_item` and `eval_seeds` the same for every clause (the registration's); no `estimator` other
  than the mean (the studentized interval below is for mean differences); `interval: cluster_bootstrap`;
  `bootstrap_variant: studentized`; `bootstrap` `{replicates: BOOTSTRAP_REPLICATES, seed: the seed derived from the sealed
  set's hash}`; the planning fields of the Planning bullet; the pack's `cluster_key`; and no key that the framework does not
  set (a whitelist). `BOOTSTRAP_REPLICATES` is a named framework constant of at least 4,000 (the simulation below used
  4,000), the same for every project. The reason is not tidiness: an agent-chosen field can make one clause MISSING for
  every candidate (`estimator: ratio_of_sums` on the superiority clause, or another second seed in a guard's
  `eval_seeds`), and under the precedence of §3.8 that turns the combined status into an oracle on the other clause; and
  100 replicates give a guard size of 2.0 to 4.3 times alpha_j on the recipe's structure, so an agent that wants a liberal
  test would register few replicates.
- *The interval and the clusters.* Every clause of a guard registration on a pack that declares `cluster_key`, the
  superiority clause included (the conjunction does not mix methods), uses `bootstrap_variant: studentized` (§3.4): a
  cluster bootstrap-t, the one-sided lower bound at alpha_j being the observed difference minus the (1 - alpha_j) quantile
  of the replicates' t statistics times the cluster-robust standard error. A pack whose items are independent declares no
  cluster key, and its clauses keep item resampling with the gate's default interval and carry no variant. A clause names
  `cluster_key` (§3.4), a field of the pack's item set; a pack whose items share a source of variation declares it (the
  voice of a speech item), and the keeper refuses a registration without it. All clauses of a registration resample the same
  clusters. The keeper's decision passes the items' clusters to the gate. The cluster labels are fields of the sealed-item
  file that arrive with the data: the keeper cannot check that they are the real source of dependence, and an agent that
  prepares the file can give every item its own label (450 clusters of size 1 is item resampling); the report states the
  labels' source, the number of clusters and the effective number of clusters. The next bullet is the check that the
  keeper can make.
- *The number and the size of the clusters.* The keeper reads the cluster value of every sealed item at `register`, counts
  the items m_g of each cluster and refuses a guard registration with fewer than `min_clusters` clusters (30; decided by the
  owner, 2026-12-04) and with an effective number of clusters G_eff = (sum m_g)^2 / sum m_g^2 below
  `MIN_EFFECTIVE_CLUSTERS` (25; decided by the owner, 2026-12-07). G_eff equals G for equal sizes and falls when a few
  clusters hold much of the items: three clusters holding half of 38 give 15, one cluster holding 40% of 30 gives 8. The
  reason is a measurement through the implemented gate (450 items, design effect 1.506, normal noise unless stated, 10,000
  replicates, a bootstrap seed per set as the keeper derives it from the set hash; the maintainers' record of this revision).
  Before the rule, the studentized interval passed 1.1 to 1.9 times alpha_j for a clause at its boundary when three clusters
  held half of the items (G_eff 13 to 15) and 1.6 to 3.1 times when one cluster held 40% (G_eff 8). With the two cluster rules alone, over
  144,000 sets that the keeper would accept (twelve cells of cluster-size laws: lognormal, Dirichlet, Pareto, three clusters
  holding 30%; 30 to 100 clusters; 12,000 sets per cell), a clause at its boundary passed 0.9 to 1.4 times alpha_j by cell, and
  on average 1.05, 1.09 and 1.14 times at the three attempts for a guard and 1.07, 1.10 and 1.17 for the superiority clause;
  in the sets where one cluster holds 12% or more of the items the guard passed about 1.3 times; the size rises with the
  attempt number. Those two rules therefore do not make the size alpha_j, and the next bullet adds the cap on the largest
  cluster that the bins above 14% called for. The worst case of the composite null is the clause with the true null at its
  boundary and the other passing surely, so these are the false-PASS multiples of alpha_j. The maintainers' own first
  simulation drew Dirichlet-4 sizes (G_eff 26 to 33) and so measured the benign case only.
- *The share of the largest cluster.* The keeper also refuses a guard registration in which the largest cluster holds more
  than `MAX_CLUSTER_SHARE` of the sealed items, 12% (decided by the owner, 2026-12-08, the value from the cap table of the
  maintainers' record). The reason is the bin the previous figures show: with one cluster at 12% or more of the items the
  guard passed about 1.3 times alpha_j although the set had at least 25 effective clusters, and the effective number of
  clusters does not see a single large cluster among many small ones. How 12% was chosen: through the gate, 144,000 sets for
  the fit and 228,000 sets of normal scores with fresh seeds for the check, every set an accepted registration under the
  other two rules: with the largest cluster up to 14% of the items the accepted sets passed 0.9 to 1.3 times alpha_j in every
  bin (pooled 0.95 to 1.17), and the excess starts at 14% (1.25 in a controlled cell with one large cluster, up to 1.7 where
  several clusters are large); 12% is the loosest tested cap under that point and sits two points below it, because the
  excess depends on the shape of the sizes (the next tested cap, 15%, admits the 14 to 15% sets). With the cap at 12% the
  accepted sets passed 1.06 times alpha_j pooled for a guard and 1.04 to 1.09 for the superiority clause, and the worst
  cluster-size law 1.20 to 1.21. What it costs: the cap refuses nothing more for equal or Dirichlet-4 sizes with 38 or more
  clusters (the recipe's structure), 0.2 to 0.7% more for lognormal(0.7) at 38 clusters and lognormal(1) at 80, 4 to 6% more
  for lognormal(1) at 60 and lognormal(1.3) at 80, and 9% more for Pareto(1.2) at 100 clusters (laws that the effective-cluster
  floor already refuses 2 to 7% of); a cap of 6 or 7% would refuse 3 to 15% of the recipe's own structure. **Heavy-tailed
  scores are not fixed by the cap.** With scores of t(3) noise a clause at its boundary passed about 1.3 times alpha_j on
  average (guard 1.26, 1.35, 1.53 at the three attempts, with or without the cap), up to 1.7 in single cells and 2.07 for
  the superiority clause with one cluster of 15% (which the cap refuses); skewed scores were conservative (0.9). The keeper
  does not look at the scores' tails at `register`, because the candidate's scores exist only at the attempt, and this
  revision adds no rule for them: the signed limit says it, and a heavy-tail rule is an open owner decision (§18.7, item 8).
- *What the refusals reveal.* The three refusals of this rule (fewer than `min_clusters` clusters, fewer than
  `MIN_EFFECTIVE_CLUSTERS` effective clusters, a largest cluster above `MAX_CLUSTER_SHARE`) are one refusal with one text for
  every set that fails any of them: the text states the three constants and nothing taken from the sealed set, neither a
  count, G, G_eff, a share nor which rule failed. (The first implementation gives the effective-cluster and the cap refusals a text each, naming their constant, and states
  the count in the refusal for too few clusters, its deltas 23 and 27; the one text is the rule here, a gap closed in code,
  since a count is more than a bit about the data.) What it discloses is one bit about the
  sealed set, "its cluster structure does not meet the rule", and why that is no more than the agent may learn: the cluster
  values are fields of the sealed items that the person supplies with the data; the bit is decided from the multiset of
  cluster sizes alone, never from an input's text, a label, a prediction or a score; it is made at `register`, before any
  claim and any alpha; and `cluster_key` is the pack's, fixed in its files and in the registration hash, so the agent cannot
  change the question: registrations of any project on one sealed set return the same answer, which is one bit per set and
  not one per attempt, and no candidate, clause set or sampler changes it. The figures that the confirmation sentence shows
  before registration are those of the floor of 25 effective clusters and say nothing of the observed sizes. The bit is
  named in the known limit `oracles` (§18.9) text. Where the agent prepared the sealed file itself (reference mode, AN-42) it
  knows the sizes already.
- *What was measured.* The gate library's default BCa interval, which the first implementation used, and the percentile
  interval are too liberal for this structure; the studentized interval is not. Simulated on the recipe's structure (450
  items, 38 or 30 speakers with Dirichlet-4 cluster sizes, design effect 1.506, guard standard deviation 0.0493, margin
  0.01, superiority standard deviation 0.14, independent clauses, normal data; 40,000 sets per cell; alpha_j 0.02375,
  0.011586 and 0.005725, the ledger's three first bids; the gate of the implementation for BCa and percentile, a
  bootstrap-t of 4,000 cluster resamples for the studentized interval; the script and the results are in the maintainers'
  record of this revision): the probability that a guard at its boundary passes, in multiples of alpha_j, was 1.26, 1.41
  and 1.67 (38 clusters) and 1.40, 1.62 and 1.96 (30 clusters) for BCa; 1.21, 1.37, 1.58 and 1.34, 1.55, 1.79 for the
  percentile interval; and 1.01, 1.03, 1.03 and 1.00, 1.01, 1.03 for the studentized interval (Monte Carlo standard
  errors 0.03 to 0.07). The superiority clause at its boundary passed 0.97, 0.96, 1.01 (38) and 1.08, 1.12, 1.23 (30) times
  alpha_j with the studentized interval. The worst case of the composite null is the clause with the true null at its
  boundary and the other passing surely, so the false-PASS probability is the clause's own size: up to 1.03 times alpha_j for
  a guard and up to 1.23 for the superiority clause at 30 clusters of Dirichlet-4 sizes (the next bullets and the one above
  have the uneven laws and the refusal rule). The earlier statement of revision 32, "about 1.2 to 1.25
  times alpha_j" for the conjunction, is withdrawn: it was measured for a percentile interval that no keeper uses. Cost in
  power: the guard's power at a true difference of 0 was 0.89, 0.82, 0.73 (30 clusters) and 0.90, 0.84, 0.75 (38) with the
  studentized interval against 0.92, 0.87, 0.81 and 0.93, 0.88, 0.82 for BCa, and the joint power (the product) at the third
  attempt 0.28 against 0.32 (30) and 0.31 against 0.33 (38), at most about 0.04 lower, and not lower at the first attempts
  at 38 clusters. These figures come from the maintainers' re-implementation of the interval (4,000 resamples, Dirichlet-4
  cluster sizes, so G_eff 26 to 33); a reviewer's run of the implemented gate agrees with them for that structure, and the
  previous bullet has the uneven laws. Not simulated: bounded scores (a 0/1 score), correlated clauses, 50 or more clusters,
  other n. The claim is therefore approximate, and the implementation carries the simulation as a slow test of its own gate:
  both clause types, 30 and 38 clusters and one accepted uneven set (G_eff about 25 and a largest cluster just under the cap),
  each attempt separately, the keeper's 10,000 replicates and per-set seeds from a set hash; a cell fails when its size is
  confidently above 1.3 times alpha_j (the ratio minus two standard errors) and the pooled size over the attempts must lie
  between 0.8 and 1.2 times alpha_j (the BCa interval pools to about 1.4); a strict 1.3 on every attempt needs about 8,000
  sets per cell and attempt, about 40 minutes, so it is a manual run of the maintainers' scripts and not the test's budget of
  about a minute; an exact pure-Python reference of the bound, the upper bound and the p-value checks the resample count,
  the G/(G - 1) factors, the p-value counting and the zero-variance replicate; a change of the interval repeats it.
- *Scoring and the gate.* `evaluate` runs the generator once per arm and scores the same predictions with each clause's
  scorer; the per-item records hold one score per clause, item and seed. The gate runs the statistics of §3 for each clause at
  the attempt's alpha_j and combines the results by `and` (§3.8); each clause is tested at its own alpha, with no split
  (§3.5). One attempt spends alpha_j once: a PASS earns the payout once, and any other status costs alpha_j / (1 - alpha_j)
  once (§18.5); the three first bids are 0.02375, 0.011586 and 0.005725. `post_hoc` and an evaluator hash mismatch act on
  each clause before the combination (§3.5).
- *Items a scorer cannot score.* Under the keeper a prediction that any clause's scorer cannot score crashes the attempt
  (AN-9) and costs alpha_j; the gate library's rule for missing items and `pairing.max_unpaired` are not used, and a
  registration with guards that sets `pairing` is refused. A pack's scorers are total on the pack's smoke items, which the
  keeper scores with every scorer before it grants an attempt (a scorer defect then costs no alpha). A scorer used by a
  clause declares, in its pack entry (AN-17), either `resolution` (a positive number, the step of its scale) or
  `continuous: true`, not both; the scorers of the library (item-level shares) count as continuous and are never refused. A pack entry that declares both
  is refused when the pack loads, `register` refuses a clause whose pack scorer declares neither, and refuses one whose
  `resolution` exceeds
  `RESOLUTION_SHARE` (0.1) of the clause's margin (one tenth of the smallest margin it serves, decided by the owner,
  2026-12-04), in the `clauses` form whatever the number of clauses; the report states the resolution or "continuous".
  The first implementation printed "resolution not declared" and refused nothing, and had no `continuous` key (its review 4,
  A6), a gap against this text that is closed in code. A bound that equals the margin does not pass (§3.4).
- *What the driver sees.* For a project with guard clauses the driver receives `passed` (true only for PASS) and a status
  that is one of PASS, NOT_PASSED or CRASHED, and the gate result and the report carry the same three. CRASHED means a
  crash after the grant; every other attempt that is not a PASS, a gate result of MISSING included (it can only come from a
  keeper fault or from an agent's registration), is NOT_PASSED, so that the status carries no information about which clause
  failed whatever the registration says. FAIL, INCONCLUSIVE and MISSING of a clause are not told apart: under the `and`
  precedence of §3.8 the combined status is a function of each clause (on a set too small for the superiority clause, a
  combined FAIL would mean that a guard failed). A refusal of a crashed attempt names no clause and no scorer. The signed
  gate record holds every clause's result, and the report, which closes the set (AN-16), states each clause's effect,
  interval and power. This limits what one attempt tells the agent; it does not prevent the agent from learning about a
  guard: a second project with another clause set on the same sealed set (which shares the wealth, AN-16) is `post_hoc` and
  cannot PASS, but its status still differs from the first project's for one more bid; so the bound on what can be
  learned is the ledger (§18.5), and in same-user keeper mode (AN-27) the signed gate record is readable by the agent's own
  account. The report states both limits (the known limit `guard_visibility`). The message to the person before `report`
  names no clause. (Decided by the owner, 2026-12-04: the collapse to three statuses.)
- *Planning.* The pack declares each clause's planning SD with its provenance (source, n, date) and, for a clustered item
  set, may declare `cluster_design_effect` (1 to 100, only together with `cluster_key`), which the plan applies to every
  clause and the gate does not use (it uses the observed clusters; a small declared value makes the plan optimistic and the
  report states both). The framework fixes the planning effect and the power, and the keeper refuses a registration whose
  clause differs: a superiority clause is planned at its margin plus the planning MDE (a framework constant, 0.10 of the
  scorer's range), a guard at a true difference of 0, at the per-clause power 0.8^(1/m), m the number of clauses (§3.5,
  plan 1); the agent cannot set them. At intake the keeper does not know the pack, so the sealed set is sized for the
  superiority clause alone (AN-6) and a shortfall for a guard is found at `register`. At registration the keeper reports,
  for each clause, the planned power and the smallest margin the set can certify at the per-clause power 0.8^(1/m) (0.894
  for two clauses; on the recipe's numbers 0.0092, where the statistics review's 0.0080 is at power 0.8; the report names
  the power); the joint planned power at the first attempt as the product of the clauses' powers, with the statement that
  the product is exact for independent clauses and may be too high when the clauses are negatively associated (a guard
  exists because a trade-off is possible); the guard's power at a true difference of 0 and of minus half its margin; and
  the joint power of the second and third attempts, which are tested at alpha_j below the planning alpha (§18.5). The plan uses the noncentral t distribution with the t quantile taken on
  `STUDENTIZED_DF_SHARE` times the effective clusters' K - 1 degrees of freedom, `STUDENTIZED_DF_SHARE` being 0.85, and K
  the floor of 25 effective clusters (the driver does not know the sealed set's clusters at confirmation, so the keeper and
  the driver render the figures of the floor; they are a lower bound of the gate's power for an accepted set, which uses its
  own G_eff for `achieved_power` and `mde`). The constant is a fit, not a property of the interval: it was fitted by least
  squares on three cluster-size laws (Dirichlet-4 at 30 and 38 clusters, lognormal(0.7) at 45) and validated through the
  implemented gate on six other laws (lognormal(0.7) at 38, lognormal(1) at 45 and 60, three very large clusters at 60,
  Pareto at 100, Dirichlet-4 at 50; 12,000 accepted sets per cell, nine power cells per law: guard at a true difference of 0
  and of minus half its margin, superiority at its planned gain, three attempts). The largest deviation of the model from the
  gate was 0.019 (root mean square 0.009; Monte Carlo error of a cell 0.005); the first constant, 0.5 of G - 1, fitted to the
  maintainers' own re-implementation and not to the gate, deviated by up to 0.031 on a cell it was not fitted on (0.058 with
  G_eff). The largest planned-minus-observed power was +0.005, so the plan is a lower bound within the Monte Carlo error. The
  report states the plan as an approximation with the deviation of the constant, and the test of the constant compares the
  plan with a simulation of the gate on draws that were not used for the fit. A set too small for the registered power is not refused, but `register` takes `accept_inconclusive`
  (an argument of the op, not a field of the registration) and refuses without it; the signed registration then holds
  `accept_inconclusive: true` and the report prints it. That acceptance is the stage's decision, as for AN-6, and not a
  confirmation by the owner's uid; the cost of a wrong one is alpha, not a false PASS. The report gives each clause's planned
  and observed SD and design effect.
- *Guard sensitivity.* The pack's tests include, for each guard, a degraded-input check (an input with a registered
  degradation that the guard must flag), the check's hash is in the scorer's pack entry, and the report states: "guard
  sensitivity tested by the pack on <what>; not measured on the sealed items". The keeper has no mechanism for it.
- *Report texts* (rendered from `report.json` only, AN-10). PASS: "# PASS: the new model beats the base model by more than
  <superiority margin> on <metric>, and is not worse than the base model by more than <guard margin> on <guard metric>
  (non-inferiority; this does not show that nothing changed)." NOT_PASSED, after `report`, per clause: "<clause>: PASS |
  FAIL (the interval does not clear the margin) | INCONCLUSIVE (the sample cannot decide; planned power <p>, achieved
  <q>)", and the headline "# NOT PASSED: at least one registered clause did not pass; see the clause lines." Each clause
  line states the effect, the interval (a studentized cluster bootstrap) at the one-sided level alpha_j of that attempt (not
  a fixed 95%; the number of clusters is stated), the margin, planned and achieved power and planned and observed SD. The
  known limit `guard_noninferiority` says: "A guard shows that the difference is not below minus the margin at the stated
  level; the margin is a judgement confirmed under AN-18, not a measured tolerance." The known limit `guard_intervals`
  states what was measured, in the signed text: "Each clause's interval is a studentized cluster bootstrap at the
  one-sided level alpha_j of its attempt, and the keeper refuses fewer than 30 clusters, fewer than 25 effective
  clusters ((sum of the cluster sizes)^2 / sum of their squares) and a largest cluster above 12% of the items.
  Measured through the implemented gate on sets of one item structure (450 items) that the keeper accepts, with normal
  scores, a clause at its boundary passed 0.9 to 1.3 times alpha_j (pooled 0.95 to 1.17, about 1.06 on average); the excess
  begins at a largest cluster of 14%, which is refused. With heavy-tailed scores (t with 3 degrees of freedom) it passed
  about 1.3 times on average and up to 1.7 times, which the rules above do not prevent and the keeper does not check; skewed
  scores were conservative. A given set can be worse than the average. The level is approximate, was not measured for other
  structures, bounded scores or correlated clauses, and the cluster labels are fields of the data file, not checked by the
  keeper." The figures are those of the maintainers' record, measured through the gate itself.
  The known limit `guard_visibility` states the two limits of the previous bullet.
- *Keys.* The baseline cache key (AN-8) includes every clause's evaluator, margin and interval variant.

#### 18.13.5 Training data by reference

**AN-42 (training data by reference).** A scenario pack may declare `training_data: "reference"` (default `"intake"`).
The project then holds `training_data = {manifest_sha256, size, n_files}`, the manifest (the form of AN-38) of a directory
that the user owns, computed by the pack's tool when the project is created. The directory is not copied through the
keeper, the limit of AN-6 does not apply to it, and its path is a parameter of the pack's stages and appears in no signed
record. `intake_seal` takes only the sealed-item file, the limit of AN-6 applies to that file alone, and the keeper seals
all of it (there is no split and no training part; AN-6 carries a sentence that points here); the power statement of AN-6
compares its size with the plan's n, without the share a split would leave to training. The sealed items are the user's
file, or a public benchmark's, which the intake record, the registration and the report mark `items_public: true`.

- *What the keeper verifies.* For every project of this kind the report carries a fixed headline qualifier "(training data
  not verified by the keeper)" and the known limit `training_data`: "The keeper holds only a hash of the user's statement of
  the training directory; it cannot see what training read, the directory may have changed after the statement, and the
  overlap check finds exact key matches only." The claim of AN-6 that the training side never saw the sealed items is not
  made for these projects at all, private items or public. The checks below catch an honest mistake in the statement, not an
  agent that trains on something else.
- *Seal-all and AN-16.* An intake under `reference` refuses, naming a count only, when any of its inputs is in the keeper's
  released set (inputs an earlier AN-6 intake released as training) or in an earlier sealed set, so AN-16's rule that an
  input the training side has seen is never sealed still holds. The record of a reference intake states
  `released_input_hashes: []`, so the tracking of AN-16 says what it cannot know.
- *Overlap check.* The pack declares `overlap_key`, which names what a sealed input and a manifest entry share (the input's
  canonical JSON, or one named field of an object input), and the project's manifest is a sorted list of the sha256 of that
  key for each training example, not of file names and contents. The keeper's own function, not pack code, compares the
  two at intake: the list travels in the `intake` op (at most `MAX_OVERLAP_KEYS` entries, 200,000, and `MAX_OVERLAP_KEY_BYTES` bytes, 16 MiB, named constants in `limits.py`;
  a key is 74 bytes in canonical JSON, so 200,000 keys are 14.8 MB, and with a sealed file of 64 MiB sent as base64 the
  request would exceed `MAX_REQUEST_BYTES`: a sealed file of more than about 61 MiB with the largest key list is refused by
  that cap, which fails closed and is a stated limit, not a named rule), its canonical hash must equal the project's `manifest_sha256`, and the function
  is a set intersection that takes inputs only, never labels, and returns an `int` in `[0, n_checked]`. The signed intake
  record holds `overlap: {key, n_checked, n_overlap}`. An intake with `n_overlap` above 0 is refused, naming the count, and
  this revision has no way to accept it (a count that the agent can accept itself would be no check): the person removes the
  items from one side and takes new data. The method and that near-duplicates are not checked are in the report. Because
  the count answers a question about the sealed items for any list the caller sends, it is a membership oracle in the sense
  of the known limit `oracles` (AN-16, §18.9), whose text names it; the hashing of keys makes a guess cost the key's
  entropy, which is low for names and ids and high for text.
- *Public items.* The pack declares the benchmark file's sha256, and the keeper sets `items_public` to whether the sealed
  file's sha256 equals it; no caller flag sets it. The keeper does not know the pack at intake, so the intake op carries
  the hash that the stage states for the pack, the keeper compares it with the file's and records the result, and
  `register` compares the intake record with the pack's own declared hash in both directions and refuses before any alpha;
  a wrong statement at intake therefore burns the set (AN-16 refuses a second sealing of its inputs), which the stage's
  documentation says. For `items_public` the headline carries the qualifier "(public items)" and
  the known limit `public_items` states the framework's fixed sentence: "Public items: the sealed items are published, so
  that something trained on them is not excluded; the seal protects the choice among candidates (AN-8, §18.5), not the
  secrecy of the items." A public benchmark can be sealed once per keeper: AN-16 refuses a second sealing of its inputs, and
  a report closes the set, so the second model on the same benchmark is refused with the fix of AN-16.
- *Time.* The time budget of §18.13.2 applies to the whole sealed file, whose size the 64 MiB limit alone bounds.
- *Not covered.* The keeper cannot see what a training job reads, so the training manifest is the user's statement, held by
  the keeper as a hash. A campaign refuses a project of this kind. `register` refuses a pair of pack and generator that does not match, as for
  label-free sets, before `evaluate` would.

#### 18.13.6 Report schema 4

A report of a project that registered none of the features above stays at `schema_version` 3, unchanged. A report of one
that did is `schema_version` 4 and adds, each only when it applies: `generator_assets` (name, kind, manifest hash, licence,
provenance, independence, `user_added`) with the environment hash, `sampler_kind` with `sampler_schema_sha256` and the
determinism, `label_policy`, `guard_clauses` (each clause's result), `training_data` with its `overlap`, `items_public` and
`released_input_hashes`. `verify` accepts versions 3 and 4 and states which; a verifier of an earlier release refuses
version 4 by its version, which is the intended failure. Every site that tests the version (`verify`, the markdown
renderer, the report builder) tests for both versions, and a version 4 report is rendered with the mode line, each
attempt's keeper mode and every new field, not through the legacy path. Every field is rendered by the existing `report.md`
rule (AN-10), and the known limits above are known-limit entries with fixed ids (`label_free`, `public_items`,
`sampled_draws`, `seed_free`, `overlap`, `training_data`, `guard_noninferiority`, `guard_visibility`, `guard_intervals`). A
version 4 report also carries `features`, the list of the capabilities the project used, and `qualifiers`, the headline
qualifiers (id and text); `verify` compares both and the known limits with the signed registration, and refuses a version 3
report of a project that used a capability. A keeper that does not implement schema 4 refuses `report` for such a project
rather than write a version 3 report that lacks the mandatory qualifiers and limits. An older `verify` cannot read version
4 and refuses it.

#### 18.13.7 Effects on the three invariants

| Rule | Sealed set (AN-6, AN-8) | Alpha ledger (§18.5) | No self-grading (AN-7, AN-18) |
|---|---|---|---|
| AN-38 | Unchanged: no network, one writable output, read-only assets, no label in the container | Unchanged | Strengthened in one respect: an evaluator model's directory is bound by a hash and the pack and script by the environment hash, not by whatever the container holds. Weaker where the keeper's uid is the user's (same-user mode, AN-27), where the lock may be user-written (`user_added`) and where the stat comparison does not see a change that keeps size, time and inode |
| AN-39 | Unchanged | Unchanged; AN-26's check runs for `seed_free`, sampled draws are a stated limit and a shared baseline draw makes the tests of later attempts dependent | Unchanged: the sampler schema and values are registered, hashed and named in the confirmation; a pack cannot widen them after registration |
| AN-40 | Unchanged | Unchanged | Weakened on purpose: "correct" becomes "a property improved". The person's confirmation of the fixed sentence is recorded as coming from the owner's uid, and an agent with the user's shell can make it (AN-18); the protection is the pack the owner installed, the fixed sentence in the report and the headline qualifier |
| AN-41 | Unchanged; the driver sees one of three statuses, CRASHED only for a crash after the grant, and what one attempt tells it is bounded by the ledger, not hidden | Touched: one test of a composite null per attempt at alpha_j. The null is "the candidate is not superior, or some guard's margin is violated". A PASS needs every clause to reject; under a true composite null at least one clause's null is true and that clause rejects with probability at most alpha_j if its interval has level alpha_j (intersection-union, §3.5), so the probability of a PASS is at most alpha_j if each interval has exactly its level, and the alpha is spent once. The intervals have it only approximately: with the studentized cluster interval and an effective number of clusters of at least 25 (which the keeper enforces) the measured probability that a clause at its boundary passes, with a largest cluster of at most 12% of the items, is 0.9 to 1.3 times alpha_j, about 1.06 on average with normal scores, and about 1.3 on average and up to 1.7 with heavy-tailed scores, which no rule here prevents, on the recipe's item structure through the implemented gate (§18.13.4; the BCa default measured 1.26 to 1.96, and below 25 effective clusters the studentized interval itself measured 1.1 to 3.1), so the mFDR statement is approximate, holds for this null as registered (clauses, scorers, margins, cluster key, interval) and says nothing about whether a margin is the right one. Joint power is not bounded by the product (§18.13.4) | The agent proposes; a pack-declared ceiling, the keeper-rendered sentence and the person's confirmation bound the margin; in same-user mode the confirmation is the owner uid's (AN-18) |
| AN-42 | Unchanged as to what is sealed; no claim that training never saw the sealed items is made for any reference project, and for public items the seal protects the choice among candidates only | Unchanged | The overlap check is the keeper's own function on a list that the user's statement hashes; it finds exact key matches in an honest statement and cannot find what training read |

## Notes for the overview and sibling documents

All revision-8 notes are resolved: 02 §2.4 records `last_step_included` and 02 §3 uses this document's schema and enum with no `system_sample_id`; 04 §3 and §10.3 forbid `alpha` inside a family, use Bonferroni at 0.05 for turn gates, block cross-play on the averaged clause, and block story metrics on human evaluation; 06 §12.1 matches §6.1 and 06 §11.1 relies on §13.4; 08 §7.2 owns the P1b throughput criterion; overview open question 12 states the P2 and P3 lineage stores.

## Finding disposition (round 1)

| ID | Section | Resolution |
|---|---|---|
| EVAL-1 | §3, §5 | Typed tests with margins, α, power, MDE, and item-clustered intervals; repeated turn decisions use Bonferroni over T_max or online FDR (updated in revision 8, replacing 1/t² spending). |
| EVAL-2 | §6 | Backbone-family tiers plus a transfer test, now a ratio bound on human-confirmed probes (revision 8); GenEval is T0 for recipes that train on it. |
| EVAL-3 | §7 | Detectors with statistics and triggers in shadow mode; calibration by per-step rate and ARL₀ replay (revision 8, replacing the ten-run rule). |
| EVAL-5 | §8 | Bradley–Terry with labeler effects, balanced randomized designs, IPW with a uniform stratum, on-policy calibration; QC blocks on gold accuracy and fit and monitors Krippendorff's α (revision 8). |
| EVAL-6 | §10.2, §10.3 | Template and slot matching plus prompt-embedding dedup, motivated by measured overlap in flow_grpo's split. |
| EVAL-7 | §4 | G0 feasibility comparison, then registered TOST with at least five seeds, σ upper-bound planning, and per-timestep tests (revision 8). |
| EVAL-8 | §9 | Per-family evaluator sets with independence caveats. |
| RES-6 | §3.3, §5 | Fresh selection subsamples, multiplicity control (Bonferroni or online FDR in revision 8), K ≥ 5, raw paired differences. |
| RES-9 | §4.2 | Three seeds rejected; five is the floor; the seed count follows the power analysis on σ_U. |
| LIN-1 | §12.5, §13.2 | Durable ledger written at each committed cut; Parquet with DuckDB in P2 and Iceberg in P3 (revision 8). |
| LIN-2 | §12.1 | `data_ref` names snapshot, shard, row, and mixture component; `parent_ref` replaces `parent_sample` (revision 8). |
| LIN-3 | §12.3, §12.6 | `FilterDecision` artifacts, Curator filter wrapper, and one outcome enum. |
| LIN-4 | §11, §12.7 | `name@version` resolves to manifest hash and image digest; label batches, reward epochs, partner versions are entities. |
| LIN-5 | §13.1 | Sizing table in package A (82 M records for the large LLM config). |
| LIN-6 | §14 | Statistical re-execution with an extended lockfile, derivable seeds, and cached judge responses. |
| LIN-7 | §10 | Modality-specific, asymmetric, persisted checks with per-model thresholds. |
| LIN-8 | §11, §12.7 | Cache hashes checked on use; RM training consumes immutable preference snapshots. |
| LIN-9 | §13.3 | Chunked Merkle manifests with object lock from P3; P2 manifests record per-file hashes (revision 8). |

## Round-2 disposition

| ID | Section | Resolution |
|---|---|---|
| EVAL2-1 | §6.2 | Upper confidence bound of the evaluator-to-proxy gain ratio below r_max on human-confirmed probes, with a proxy-gain precondition and probe-size formula (88 pairs in the example). |
| EVAL2-2 | §5 | Bonferroni α_FW/T_max (1.66× samples at T_max = 18) or LORD/SAFFRON; final gate family-wise. |
| EVAL2-3 | §7 | Per-step false-alarm rate and CUSUM ARL₀ by block-bootstrap replay of human-labelled runs; run-level claims need about 30 runs. |
| EVAL2-4 | §3.5 | Per-clause power p^(1/m) or an averaged blocking clause with the matrix descriptive (default for cross-play). |
| EVAL2-5 | §4.3 | Random-effects prediction bounds with df = R−1, or per-timestep TOST with Holm. |
| EVAL2-6 | §3.2, §6.1, §9 | Non-LLM blocking evaluator rule with human evaluation for story-level metrics; one α semantics with defaults. |
| EVAL2-7 | §3.6, §4.2 | 80% upper confidence bound of σ_s or blinded internal pilot; worked example recomputed. |
| EVAL2-8 | §2, §7, §8 | QC blocks on gold accuracy and BT fit, α monitored; Fisher or Boschloo spot checks; labeling cost; `mde_estimate` is one-sided 0.025. |
| LIN2-1 | §12.4, §11.3 | Ancestry over `(controller_epoch, counter)` segments, per-lineage rollups, superseded and orphaned marks, step-s inclusion defined. |
| LIN2-2 | §12.2, §12.3, §13.1 | One schema, key `(run, attempt, step, sample)` with the epoch in the segment header (revision 9), merged enum, sizing table, in package A. |
| LIN2-3 | §13.2, §13.3 | Workflow-database tables plus Parquet and DuckDB in P2, join and compaction specified; Marquez or DataHub, Iceberg, and Merkle manifests in P3. |
| LIN2-4 | §11.1 | Required `used` edges for data-producing models, model roles, merges, exports, deployments; registry refusal; conformance test. |
| LIN2-5 | §11.2 | `precision ∈ {row, step_range, iteration, stage}` per edge, reported in results. |
| LIN2-6 | §13.4 | Consent-bounded snapshot expiry, expiring or key-destroyed backups, tombstone replay after restore, conformance test. |
| LIN2-7 | §10.2 | Thresholds calibrated per embedding model and part of the report key. |
| LIN2-8 | §12.6 | Wrapper records dropped IDs from `Filter` and `ScoreFilter`. |
| ARCH2-7 | §12.1–12.3 | One outcome vocabulary; `parent_ref` replaces composition identifiers. |
| EM2-2 (statistics part) | §4.1 | Feasibility procedure with fixed sample count and GPU-hour cap; no TOST in G0. |
| PERF2-2 (reporting part) | §4.2 | P1b parity report carries the ≥ 0.9× throughput ratio; criterion owned by 08. |

## Round-3 disposition

| ID | Section | Resolution |
|---|---|---|
| EVAL3-1 (counting and validator part) | §3.5, §8 | m counts every blocking evaluator in an AND clause; the validator computes required labels from the actual gate configuration and checks the labeling budget (R9-5). Relaxing the defaults is deferred to P10 (`open-issues.md`). |
| EVAL3-2 | §4.3 | Per-timestep TOST is an intersection-union test without Holm, planned at power^(1/T), or an averaged blocking clause; prediction bounds apply to the candidate-seed mean with √(1/m + 1/R). |
| EVAL3-3 | §6.2 | Confirmation asks about the evaluator's construct; both raters must agree, split pairs are excluded and reported; probe-set size from a bootstrap over pilot pairs. |
| EVAL3-4 | §7 | ARL₀ calibration resamples runs, then blocks within runs; the ten-run bound is the exact 0.26. |
| PERF3-1 (reporting part) | §4.2 | Throughput baseline is verl-omni with at least three interleaved run pairs; owned by 08. |
| LIN3-1 | §13.4, §14 | Consent-tagged data in separate lakeFS repositories or Iceberg tables with their own GC; redacted snapshots `wasDerivedFrom` the original; re-execution on them reported as `restated_on_redacted_input` (R9-6). |
| LIN3-2 (05 part) | §12.2 | §12.2 is the single `ConsumptionRecord` schema, now listing `precision`; 02 points to it. |
| LIN3-3 | §12.2, §12.5, §13.1 | MACs are per segment, verified against signed cuts; the sizing table covers `parent_ref`, `precision`, and the per-segment MAC. |
| LIN3-4, LIN3-5 | — | Deferred to P3; recorded in `open-issues.md`. |
| LIN3-6 | §12.6 | Deferred to P2 implementation; recorded in `open-issues.md`. |