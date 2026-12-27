Granularity Matters: Superadditive Damage of Region-Level Label Edits and the Limits of Pointwise Pricing

This package contains the code that produced every number in the manuscript, the
result tables it wrote, and the five datasets whose licences allow redistribution.
The other six datasets are public and are **not** redistributed here; §2 says where
each one comes from and where to put it. No GPU is needed, and no result depends on
a seed that is not written into a file.

---

## 1. Layout

```
uploadfile/
├── README.md                 # this file
├── code/
│   ├── stage0_config.py      # dataset registry, split protocol, all constants
│   ├── stage0_prep.py        # raw csv -> fixed 60/20/20 splits -> results/stage0/processed/*.npz
│   ├── data_utils.py         # loader, splitter, AP/AUC/F1/ECE
│   ├── routeb_*.py           # the experiment suite: one script -> one or two CSV files
│   ├── build_dataset_config.py   # regenerates dataset_config.csv (manuscript Table 1)
│   └── figures/              # figure scripts (vector PDF output)
├── DATA/                     # bank-full.csv, HTRU_2.csv (shipped, see §2)
├── Jdatasets/                # taiwan_credit.csv, polish_Bankruptcy5.csv, SouthGermanCredit.csv
└── results/
    ├── stage0/
    │   ├── dataset_inventory.csv / .json   # what the eleven files are
    │   └── README.md
    └── routeb/               # every CSV quoted in the paper, plus the run logs
        └── dataset_config.csv
```

Paths inside the scripts are derived from `__file__`, so the package runs with the
layout above and no editing — **except `code/stage0_config.py` line 15**, where
`ROOT` is an absolute path from the machine that produced the results. Set it to
the folder that contains `code/` and `results/`.

---

## 2. Data

Eleven binary imbalanced tabular benchmarks, imbalances 2.33–28.10, all public. **Five
are shipped in this package** (marked *shipped* below): they come from the UCI Machine
Learning Repository, which releases them under CC BY 4.0, so redistribution with
attribution is permitted and the package runs on them without a download. The other
six must be downloaded: three are Kaggle competition or dataset pages whose terms
forbid us to repackage the files, one is a Chinese competition dataset distributed
through DataFountain, and two are KEEL files we would rather leave at their canonical
address. Put each file at the path in the last column (the case and the spaces in the
Kaggle filenames matter); nothing else is needed.

| name in code | source | shipped | expected file |
|---|---|---|---|
| `give_me_some_credit` | Kaggle, *Give Me Some Credit* — https://www.kaggle.com/c/GiveMeSomeCredit | no | `Jdatasets/give me some credit.csv` |
| `credit_risk_dataset` | Kaggle, *Credit Risk Dataset* — https://www.kaggle.com/datasets/laotse/credit-risk-dataset | no | `Jdatasets/credit_risk_dataset.csv` |
| `home_equity_loan` | Kaggle, *HMEQ home equity loan data* — https://www.kaggle.com/datasets/ajay1735/hmeq-data | no | `Jdatasets/HomeEquityLoan.csv` |
| `taiwan_credit` | UCI, *Default of Credit Card Clients* — doi:10.24432/C55S3H, CC BY 4.0 | **yes** | `Jdatasets/taiwan_credit.csv` |
| `polish_bankruptcy5` | UCI, *Polish Companies Bankruptcy*, 5th year — doi:10.24432/C5F600, CC BY 4.0 | **yes** | `Jdatasets/polish_Bankruptcy5.csv` |
| `south_german_credit` | UCI, *South German Credit* — doi:10.24432/C5QG88, CC BY 4.0 | **yes** | `Jdatasets/SouthGermanCredit.csv` |
| `pcl_china_credit` | DataFountain, CCF BDCI 2021 individual-loan default track — https://www.datafountain.cn/competitions/530 | no | `Jdatasets/pcl China Credit.csv` |
| `bank_full` | UCI, *Bank Marketing* — doi:10.24432/C5K306, CC BY 4.0 | **yes** | `DATA/bank-full.csv` |
| `htru2` | UCI, *HTRU2* — doi:10.24432/C5DK6R, CC BY 4.0 | **yes** | `DATA/HTRU_2.csv` |
| `page_blocks` | KEEL imbalanced, *page-blocks* — https://sci2s.ugr.es/keel/imbalanced.php | no | `DATA/page-blocks.csv` |
| `yeast4` | KEEL imbalanced, *yeast4* — https://sci2s.ugr.es/keel/imbalanced.php | no | `DATA/yeast4.csv` |

The five shipped files are the UCI downloads unmodified — no row added, removed or
relabelled — and each carries its source DOI in the table above, which is the
attribution CC BY 4.0 asks for; the manuscript's Data availability statement gives the
same identifiers. `results/stage0/dataset_inventory.csv` records the row count and
imbalance ratio of each file as acquired, so a reader can check that the download is
the same one the paper used: the inventory was written from these five files plus the
six downloads, and the row counts for the shipped five can be verified directly.

The last column of each CSV is the label. `stage0_prep.py` walks the whole registry,
so the remaining six files have to be in place before step 1 of §3 will run end to
end; the shipped five need no preparation beyond that.

`results/routeb/dataset_config.csv` is the table behind the manuscript's
configuration table (per-model training sizes after the caps of 60 000 points for
the linear model and 15 000 for the tree ensemble).

---

## 3. Running it

```bash
# 0) set ROOT in code/stage0_config.py to the folder holding code/ and results/

# 1) build the fixed splits (required first: the .npz files are not shipped;
#    the six downloads of §2 must be in place, the five shipped files are ready)
python code/stage0_prep.py        # writes results/stage0/processed/<name>.npz

# 2) the experiment suite, any order; each writes its CSVs to results/routeb
python code/routeb_coherence.py        # Table 2 / Fig 1
python code/routeb_scale11.py          # Table 4, main decision test (63 cells)
python code/routeb_mlp_arm.py          # third model family, relabel axis
python code/routeb_mlp_arm_prune.py    # third model family, prune axis
python code/routeb_budget_trunc.py     # equal-point-count arm (65 of 66)
python code/routeb_budget_alloc.py     # Table 7 and the allocation figure
python code/routeb_newton_verify.py    # Table 3, solver accuracy
python code/routeb_sumposition.py      # Fig 2, summed prices vs joint displacement
python code/routeb_mass_control.py     # matched controls on score band and mass
python code/routeb_screen_control.py   # departure screen precision / recall
python code/routeb_pointpricers.py     # comparator functionals, incl. the htru2 case
python code/routeb_cost_pricing.py     # Table 8, cost
python code/routeb_kappa_scatter.py    # Fig 4
python code/routeb_granularity_floor.py  # noise-floor rule for batch granularity

# 3) figures as vector PDF (creates them under GranularityMatters/figs/)
python code/figures/make_figs.py
python code/figures/make_fig_gap.py
python code/figures/make_fig_kappa.py
```

Environment used for the reported numbers: Python 3.13.16, numpy 2.5.5,
scikit-learn 1.10.0, scipy 1.18.1, pandas, matplotlib; CPU only. The splits are
deterministic (`stage0_config.SEED = 42`, stratified), so a different scikit-learn
version changes them only in the last digits — which is enough to move a reported
average precision slightly. Runtimes are dominated by refits: the eleven-dataset
decision test is the longest run in the suite (tens of minutes to a few hours
depending on the machine), most other scripts take minutes. Randomness is seeded
where it is used: `default_rng(2024)` for samplers, `random_state=0` for the tree
ensemble, `n_init=20` or `50` for k-means, seeds 0 and 1 for the linear model.

---

## 4. Which script produces what

| manuscript item | script | output in `results/routeb/` |
|---|---|---|
| Table 2 and Fig 1, coherence overhead per dataset | `routeb_coherence.py` | `granule_coherence.csv` |
| matched controls (score band, gradient mass) | `routeb_mass_control.py`, `routeb_coherence_matched.py` | `mass_control.csv`, `mass_control_sets.csv`, `granule_coherence_matched.csv` |
| Table 4, decision test (63 cells) | `routeb_scale11.py` | `scale11_policies.csv` |
| paired baseline of the ridge arm (§3.4) | `routeb_gb_scorer.py` | `scale11_gb_scorer.csv` |
| equal-point-count arm (65 of 66) | `routeb_budget_trunc.py` | `budget_trunc11.csv` (+ `.md`) |
| composition of the premium (Table 5) | `routeb_metric_decomp.py`, `routeb_metric_decomp_tree.py` | `metric_decomp.csv`, `metric_decomp_tree.csv` |
| third model family (40 of 50) | `routeb_mlp_arm.py`, `routeb_mlp_arm_prune.py` | `mlp_arm.csv`, `mlp_arm_prune.csv` |
| Table 3, damped Newton vs one-step | `routeb_newton_verify.py`, `routeb_newton_linesearch.py` | `newton_verify.csv`, `newton_linesearch.csv` |
| Fig 2, the non-additive object | `routeb_sumposition.py` | `sumposition.csv` |
| departure screen (§4.3) | `routeb_screen_control.py`, `routeb_guard_definition.py` | `screen_control.csv` |
| comparator functionals, htru2 walk-through | `routeb_pointpricers.py`, `routeb_shapley_stability.py` | `pointpricers_region.csv`, `pointpricers_point.csv`, `pointpricers_stability.csv` |
| Table 6 and Fig 3, identifiability floors (§4.5) | `routeb_lr_floor.py`, `routeb_gb_noise.py`, `routeb_mlp_floor.py` | `lr_damage_floor.csv`, `gb_damage_floor.csv`, `mlp_damage_floor.csv` |
| Table 8, cost | `routeb_cost_pricing.py` | `cost_pricing.csv` |
| Table 7 and the allocation figure | `routeb_budget_alloc.py`, `routeb_alloc.py` | `budget_alloc.csv`, `alloc_rules.csv` |
| Fig 4, coherence factor vs surplus | `routeb_kappa_scatter.py` | `kappa_surplus.csv` |
| granularity floor rule | `routeb_granularity_floor.py` | `granularity_floor_rule.csv`, `granularity_floor_gstar.csv` |
| Table 1, configuration | `build_dataset_config.py` (reads `routeb_scale11.log`) | `dataset_config.csv` |

The other `routeb_*.py` files are the runs behind specific numbers quoted in the text
rather than in a table: the seed and cluster-count sweep of §3.3, the damping
calibration, the closed-form check, the guard and screen controls, the audit
localisation study, the Shapley seed-stability runs, the per-axis policy runs, the
leaderboard of scored rankings, and the small-mass probes.

---

## 5. Conventions

- Damage is on an uncorrected scale: for a policy editing a set `S`, damage is
  AP(model before) − AP(model after), so **larger is worse**. A negative excess means
  the policy beats random.
- Every damage figure comes from a real refit. Surrogate quantities (one-step
  linearisation, summed point prices) are only ever compared *against* a refit.
- A random arm edits the same number of minority points as the policy it is compared
  with, in the same split, with the same seeds — dropped on the prune axis, flipped
  on the relabel axis.
- `n_group` in the CSVs is the number of minority points in the cluster the group
  policy would edit; cells where one cluster holds the whole minority class have no
  group row.

---

## 6. What is deliberately not included

  -Six of the eleven raw datasets. Three come from Kaggle and one from DataFountain,
  whose terms do not permit redistribution of the files; the two KEEL files are left at
  their canonical address. The five UCI files are shipped (§2). The Data availability
  statement of the manuscript cites the same identifiers.
- **The processed splits** (`results/stage0/processed/*.npz`, ~8 MB). They are the
  output of `stage0_prep.py` and are rebuilt by step 1 above.
- **The figures as PDF.** They are produced by the three scripts in `code/figures/`
  and shipped with the manuscript.
- The project's internal chronological log (kept in the authors' working
  repository): notes in Chinese, written for ourselves, not for a reader.
