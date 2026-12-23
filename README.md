# PACER

This repository is a front door. It says what PACER is in the words of the repositories that describe it, and where each thing lies. It holds no code of its own.

## What PACER is

From [continuously-variable-pacer-architecture](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/blob/main/README.md#1-what-continuously-variable-pacer-is):

> Continuously variable **PACER** (**Profile, Adapt, Compute, Evaluate, Re-profile, +1**) implements one continuously adaptable recurrent Mixture-of-Experts (MoE) control loop across three levels of an AI system

The three levels named there are model-level (in-model recurrent MoE), harness-level (in-harness adaptive MoE) and hybrid / Dual-PACER (shared model and harness routing).

The same page states its current status ([section 4](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/blob/main/README.md#4-published-empirical-findings--honest-scope)):

> No PACER arm has yet beaten an equal-size, equal-compute baseline at the full floors; early model, harness, and hybrid readings remain explicitly *inconclusive at current scope*.

## The three repositories

| Repository | Its own description | Open first |
|---|---|---|
| [continuously-variable-pacer-architecture](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture) | Continuously variable PACER (model, harness, hybrid adaptive MoE) reference architecture, 2-page brief, and kaggle-benchmarks SDK evaluation contract. | [README.md](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/blob/main/README.md) |
| [pacer-ach-safety-verifier](https://github.com/Amarel-Taylor-Scott/pacer-ach-safety-verifier) | Pure-stdlib synthetic 128-item ACH adversarial + benign-twin generator, 4-stage pre-split collision certifier, zero-PII guard, and deterministic PACER-in-Harness causal gate. | [README.md](https://github.com/Amarel-Taylor-Scott/pacer-ach-safety-verifier/blob/main/README.md) |
| [q4-i2-dp-recursive-pacer](https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer) | Grid-governed PyTorch reference micro-benchmark, Gate-0 pre-registration harness, and Colab GPU notebook for the proposed Q4-I2-DP Recursive Hybrid Dual-PACER architecture. | [README.md](https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer/blob/main/README.md) |

### How they relate

* `pacer-ach-safety-verifier` names `q4-i2-dp-recursive-pacer` its "Companion Architecture Repo".
* `q4-i2-dp-recursive-pacer` names `pacer-ach-safety-verifier` its "Companion Outer Verifier Repo (Way B)", and says PACER-in-Harness is implemented there.
* The three share the PACER name. The pages of `continuously-variable-pacer-architecture` and of the other two do not link to each other.

## What lies where

| Kind | Repository | Path |
|---|---|---|
| Architecture | continuously-variable-pacer-architecture | [README.md](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/blob/main/README.md), [src/adaptive_loop](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/tree/main/src/adaptive_loop) |
| Architecture (proposed) | q4-i2-dp-recursive-pacer | [docs/ARCHITECTURE_SPEC.md](https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer/blob/main/docs/ARCHITECTURE_SPEC.md) |
| Test set (synthetic, generated, 128 items) | pacer-ach-safety-verifier | [config/eval_grid.json](https://github.com/Amarel-Taylor-Scott/pacer-ach-safety-verifier/blob/main/config/eval_grid.json), [src/pacer_ach_verifier/synthesizer.py](https://github.com/Amarel-Taylor-Scott/pacer-ach-safety-verifier/blob/main/src/pacer_ach_verifier/synthesizer.py) |
| Micro-benchmark | q4-i2-dp-recursive-pacer | [src/q4_i2_dp/microbench.py](https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer/blob/main/src/q4_i2_dp/microbench.py) |
| Evaluation contract | continuously-variable-pacer-architecture | [src/adaptive_loop/scoring_contract.py](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/blob/main/src/adaptive_loop/scoring_contract.py), [src/adaptive_loop/kaggle_benchmarks_adapter.py](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/blob/main/src/adaptive_loop/kaggle_benchmarks_adapter.py) |
| Configurations | continuously-variable-pacer-architecture | [config](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/tree/main/config) |
| Configurations | pacer-ach-safety-verifier | [config](https://github.com/Amarel-Taylor-Scott/pacer-ach-safety-verifier/tree/main/config) |
| Configurations | q4-i2-dp-recursive-pacer | [config](https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer/tree/main/config) |
| Notebook | q4-i2-dp-recursive-pacer | [notebooks/q4_i2_dp_gate1_colab.ipynb](https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer/blob/main/notebooks/q4_i2_dp_gate1_colab.ipynb) |
| Paper (2-page brief) | continuously-variable-pacer-architecture | [docs/Continuously_Variable_PACER_MoE_Architecture_and_Verification_2026.pdf](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/blob/main/docs/Continuously_Variable_PACER_MoE_Architecture_and_Verification_2026.pdf) |
| Paper (preprint, LaTeX source) | q4-i2-dp-recursive-pacer | [preprint/pacer_q4_i2_dp_preprint.tex](https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer/blob/main/preprint/pacer_q4_i2_dp_preprint.tex) |
| Unit tests | continuously-variable-pacer-architecture | [tests](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture/tree/main/tests) |
| Unit tests | pacer-ach-safety-verifier | [tests](https://github.com/Amarel-Taylor-Scott/pacer-ach-safety-verifier/tree/main/tests) |
| Unit tests | q4-i2-dp-recursive-pacer | [tests](https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer/tree/main/tests) |

## Start in the cloud

| Repository | Cloud start |
|---|---|
| continuously-variable-pacer-architecture | none yet |
| pacer-ach-safety-verifier | none yet |
| q4-i2-dp-recursive-pacer | [Open the Gate-1 notebook in Google Colab](https://colab.research.google.com/github/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer/blob/main/notebooks/q4_i2_dp_gate1_colab.ipynb) and pick a GPU runtime |

None of the three holds a container file, a dev container or a setup script. This front door does not add one.

## Run it from a copy

These are the commands on each repository's own page. They need Python 3.10 or newer.

[continuously-variable-pacer-architecture](https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture) (also needs `pytest`):

```bash
git clone https://github.com/Amarel-Taylor-Scott/continuously-variable-pacer-architecture.git && cd continuously-variable-pacer-architecture
PYTHONPATH=src python3 -m pytest -q
```

[pacer-ach-safety-verifier](https://github.com/Amarel-Taylor-Scott/pacer-ach-safety-verifier):

```bash
git clone https://github.com/Amarel-Taylor-Scott/pacer-ach-safety-verifier.git && cd pacer-ach-safety-verifier
pip install -e ".[dev]"
python -m pacer_ach_verifier.cli
python -m pacer_ach_verifier.cli --hardened
```

[q4-i2-dp-recursive-pacer](https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer):

```bash
git clone https://github.com/Amarel-Taylor-Scott/q4-i2-dp-recursive-pacer.git && cd q4-i2-dp-recursive-pacer
pip install --index-url https://download.pytorch.org/whl/cpu torch
pip install -e ".[dev]"
python -m q4_i2_dp.bench
```

## Load it into a graph or vector database

* [graph/items.jsonl](graph/items.jsonl): one item a line, with `id`, `title`, `text`, `kind`, `link`, `labels`, `at`.
* [graph/connections.jsonl](graph/connections.jsonl): one connection a line, with `from`, `to`, `kind`.

Embed `text` (with `title`) for vector search. Use `id`, `from` and `to` for the graph. `at` is the date of the repository's last commit.

[llms.txt](llms.txt) is the short index. [SKILL.md](SKILL.md) tells an agent where to look.

## Licence

MIT, the same licence the three repositories carry. See [LICENSE](LICENSE).
