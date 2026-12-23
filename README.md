## Federated goal fragments

We provide the code used to produce the analyses of our paper: Goal Fragment Sharing for Coordination in Federated Data
Spaces.

The two scripts evaluate whether selectively disclosed projections of private goal models ("goal fragments") carry enough information for a federation to (i) detect semantic conflicts on shared resources and (ii) order competing requests by the criticality of the goals they serve, and how much of this is lost as disclosure is reduced.

### What is measured

Three conflict detectors are scored per shared resource:

| Detector | Information used | Role |
| --- | --- | --- |
| `surface` | total demand vs. capacity | cheap, observable baseline |
| `projection` | SMT check over goal fragments at a disclosure level | the proposed mechanism |
| `oracle` | SMT check over the complete goal models | fixed ground truth |

Ground truth is always the oracle, and it does **not** vary with disclosure. The
two predictors are scored against it per resource, yielding TP / FP / FN / TN and
the derived TPR, FPR and F1. A resource carrying fewer than two active goals is
not an interaction point and is excluded.

### Requirement types

A goal may place three kinds of requirements on a shared resource:

| Type | Requirement | Violated when |
| --- | --- | --- |
| Exclusivity (E) | exclusive access to the resource | another goal uses the same resource |
| Latency (L) | latency bound in {2, 3, 4} | too many goals share the resource (see physics below) |
| Freshness (F) | data age bound in {10, 15, 20} min | a goal with `degrades_freshness` (bandwidth reallocation) is active on the same resource |

None of these requirements is visible to the `surface` detector.

### Disclosure ladder

| Level | Disclosed | Hidden                            |
| --- | --- |-----------------------------------|
| `full` | everything (oracle-equivalent) | -                                 |
| `coarse` | exclusivity, latency bounds | freshness bound (`max_staleness`) |
| `none` | nothing | the whole goal                    |

`degrades_freshness` is an observable infrastructure side effect and is never
hidden by projection. RQ4 generalizes this ladder to every subset of {E, L, F}
(`coarse` = E+L, `full` = E+L+F).

### Shared physics

Both scripts assume the same resource model, agreed across the federation:

```
latency   = BASE_LATENCY + LATENCY_PER_USER * nshare     # 1.0 + 1.0 * n
staleness = BASE_STALENESS * (STALENESS_REALLOC if realloc else 1)   # 5.0, x6 on reallocation
```

A semantic conflict is an **unsatisfiable** conjunction of the goals'
requirements under this model - not an overloaded resource. The two notions are
independent by construction, which is why the evaluation exhibits both false
alarms (contention without conflict) and latent conflicts (conflict without
contention).


### Installing the dependencies

```shell
pip install -r requirements.txt
```

### Running the experiments

```shell
python experiments_smart_port_scenario_1.py
python experiments_smart_port_scenario_2.py
```

Scenario 2 writes its CSV files to `results/` and its figures to `plots/`
(both directories are created if missing). All runs are seeded and therefore
reproducible.

#### Scenario 1: hand-built smart-port federation (RQ1)

A deterministic, three-organization federation (VTS, CL, EM) with explicit goal
refinement trees over four shared resources (`comms`, `berth`, `tug`,
`ais_feed`). Goals are authored so that each confusion cell occurs at least
once, which makes the surface detector's two failure modes inspectable:

- `berth`: contention without conflict (surface false alarm);
- `ais_feed`: conflict without contention (latent conflict), witnessed by a
  freshness bound and therefore invisible once disclosure is coarsened.

Output is printed only: the goal models, a SimPy trace across normal and
emergency phases at each disclosure level, and a per-resource summary table
showing how each verdict shifts along `full --> coarse --> none`.

#### Scenario 2: randomly generated federations (RQ2-RQ5)

Parameterized federations with a seeded generator (`seed` 0-39), producing
`goals_per_org` goals per organization over `n_resources` shared resources.
Per-goal attributes are drawn with fixed probabilities: exclusivity 0.18,
latency bound 0.45, freshness bound 0.30, freshness degradation 0.10,
emergency-only phase 0.30; demand is uniform on [0.2, 1.0]. The quantitative
experiments evaluate the normal phase (emergency-only goals inactive), with a
uniform capacity of 2.0 / sc per resource.

| RQ | Experiment | Function | Swept |
| --- | --- | --- | --- |
| RQ2 | Detection quality vs. scarcity | `exp_scarcity_sweep` | capacity = 2.0 / sc, sc ∈ {0.3 … 1.5} |
| RQ3 | Robustness vs. federation size | `exp_scale_sweep` | n ∈ {3, 6, 10, 15, 20} |
| RQ3 | Solver and detection latency | `exp_timing` | n × disclosure level |
| RQ4 | Disclosure ladder (kept for reference) | `exp_disclosure` | `none`, `coarse`, `full` |
| RQ4 | False-negative breakdown | `exp_false_negative_analysis` | disclosure level |
| RQ4 | Disclosure granularity | `exp_disclosure_combinations` | 8 subsets of {E, L, F} × 3 workload mixes |
| RQ5 | Priority grounding | `exp_priority_grounding` | criticality disclosure × declaration inflation |

##### RQ4: disclosure granularity

Every subset of disclosed requirement types (`none`, E, L, F, E+L, E+F, L+F,
E+L+F) is evaluated on the same seeds, federations and oracle verdicts, under
three workload mixes (probabilities of exclusivity / latency / freshness):

| Mix | E | L | F |
| --- | --- | --- | --- |
| `default` | 0.18 | 0.45 | 0.30 |
| `balanced` | 0.30 | 0.30 | 0.30 |
| `freshness-heavy` | 0.18 | 0.30 | 0.45 |

The `default` mix keeps the generator's random-number order unchanged, so
RQ1-RQ3 results are not affected. For each oracle conflict, the experiment also
records which requirement types can establish it on their own (`E only`,
`L only`, `F only`, `several`), which explains why partial disclosures recover
most conflicts.

Recall (TPR) per subset; FPR is 0 for every subset and mix:

| Mix | E | L | F | E+L | E+F | L+F | E+L+F |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `default` (145 conflicts) | 0.63 | 0.83 | 0.32 | 0.97 | 0.72 | 0.88 | 1.00 |
| `balanced` (131) | 0.84 | 0.74 | 0.28 | 1.00 | 0.86 | 0.79 | 1.00 |
| `freshness-heavy` (140) | 0.60 | 0.76 | 0.35 | 0.93 | 0.74 | 0.89 | 1.00 |

##### RQ5: priority grounding

Each goal receives a criticality on a common 1-5 scale (used by the oracle),
drawn from a separate random generator so that RQ1-RQ4 federations are
unchanged. Each request carries a priority (`normal` / `high`) declared by its
organization: goals of criticality 4-5 declare `high`, and lower-criticality
goals inflate their declaration to `high` with probability `INFLATION`
(default 0.5).

Competing requests are cross-organization pairs on resources that are
overloaded or semantically conflicting. Orderings are compared against the
oracle criticalities:

- `surface`: order by declared priority;
- `projection-none`: no criticality disclosed;
- `projection-coarse`: two shared tiers (safety-critical for criticality ≥ 4, operational otherwise);
- `projection-full`: exact criticality;
- `projection-mixed`: each organization independently discloses none, coarse or full.

Pairs with equal disclosed tiers or a missing request-to-goal association
remain unresolved; oracle ties are reported separately. The experiment is run
with inflation 0.5 (main setting), 0.0 (control: declared priorities coincide
with the coarse tiers) and 1.0 (every request declares `high`).

Results with inflation 0.5 (795 pairs: 632 oracle-ordered, of which 340 with
identical declared priorities, and 163 oracle ties), in % of each group:

| Condition | Correct | Incorrect | Unresolved | Same declared: correct | Ties ordered |
| --- | --- | --- | --- | --- | --- |
| `surface` | 36 | 10 | 54 | 0 | 26 |
| `projection-coarse` | 60 | 0 | 40 | 57 | 0 |
| `projection-mixed` | 38 | 0 | 62 | 39 | 0 |
| `projection-full` | 100 | 0 | 0 | 100 | 0 |

Projection-based ordering never contradicts the oracle by construction (faithful
disclosure, order-preserving tiers): the experiment measures coverage, not
correctness.

### Outputs (Scenario 2)

| File | Content | Paper |
| --- | --- | --- |
| `plots/plot_rq2_f1.png` | F1 vs. scarcity (surface, projection, oracle) | RQ2 |
| `plots/plot_rq2_tpr_fpr.png` | TPR / FPR vs. scarcity | RQ2 |
| `plots/plot_rq3_scale.png` | F1 vs. number of organizations | RQ3 |
| `results/scenario2_timing.csv` | Z3, projection and oracle times (count, mean, median, p95, max in ms) per n and disclosure level | RQ3 |
| `plots/plot_rq4_disclosure_bars*.png` | TPR / FPR / F1 for `none`, `coarse`, `full` | reference only (superseded by the next figure) |
| `results/scenario2_false_negatives.csv` | missed conflicts per disclosure level, with the violated requirements | RQ4 |
| `results/rq4_disclosure_combinations.csv` | per subset and mix: tp, fn, fp, tn, tpr, fpr, f1; one `#witness` row per mix with the `E only` / `L only` / `F only` / `several` counts | RQ4 |
| `plots/plot_rq4_combinations.png` | recall per subset of disclosed types and per mix | RQ4 (Fig. 8) |
| `results/rq5_priority_grounding_inflation0.5.csv` | main RQ5 results | RQ5 (Table II) |
| `results/rq5_priority_grounding_inflation0.0.csv` | control without inflation | RQ5 (text) |
| `results/rq5_priority_grounding_inflation1.0.csv` | every request declares `high` | not reported |

Columns of the RQ5 files: `ordered_{correct,incorrect,unresolved}` (fractions of
the oracle-ordered pairs), `same_declared_{correct,incorrect,unresolved}`
(fractions of the oracle-ordered pairs with identical declared priorities),
`ties_{tie,ordered,unresolved}` (counts of oracle ties), and the group sizes
`n_ordered`, `n_same_declared`, `n_ties`.

The terminal output additionally prints a SimPy trace of one federation across
normal and emergency phases, and a per-resource visibility summary across
disclosure levels.