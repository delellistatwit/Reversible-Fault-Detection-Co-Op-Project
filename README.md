# Automated Fault Detection for Reversible Logic Circuits

Fall 2026 co-op project with Prof. Susrutha Babu Sukhavasi, Wentworth Institute of Technology.

The goal is to simulate small reversible logic circuits, inject predefined faults, generate test vectors, select a reduced test set, measure fault coverage, and validate selected results through a VHDL simulation.

## Team

- Jeramiah Simon: hardware design and VHDL validation
- Tyler deLellis: simulator and fault injection
- Matthew Santorsa: testing, optimization, and analytics

## Folder Structure

- `src/` is the Python package root, organized by concern:
  - `src/core/` holds the circuit model, reversible gate definitions, and gate schemas.
  - `src/faults_lib/` holds the fault generator, fault catalog, and mutant audit.
  - `src/experiments/` holds the integrated run, exhaustive experiment, optimization, and reproduction entry points.
  - `src/analysis/` holds detection matrices, metrics, plotting, VHDL comparison, and analysis utilities.
  - `src/benchmarking/` holds the benchmark circuit builders (XOR, half adder, full adders, and others).
- `configs/` holds the experiment configuration files (Week 5 experiment, Week 6 optimization, Week 7 reproduction).
- `benchmarks/` holds the RevLib benchmark files (`.real`) and the ModelSim result tables (`benchmarks/vhdl/`).
- `tests/` holds the automated unit and regression tests.
- `results/` holds every generated output: raw results, detection matrices, run logs, fault catalog, mutant audit, optimization results, and reproduction reports. Jeremiah's Quartus projects are stored there as zip files.
- `docs/` holds design documents, the interface agreement, and progress summaries.

## Requirements

Python 3.13 or newer. The simulator, fault engine, experiments, optimization, and reproduction use only the Python standard library (see `environment.txt`). The plotting and analysis scripts in `src/analysis/` also need numpy and matplotlib:

```
python -m pip install -r requirements.txt
```

## How to Run

Run every command from the repository root.

```
python -m unittest discover tests                    # all unit and regression tests
python -m src.experiments.reproduce                  # one command: rebuild every output and compare with the committed results
python -m src.experiments.integrated_run             # full pipeline: simulate, inject faults, detection matrix, greedy selection
python -m src.experiments.experiment                 # exhaustive correct and faulty simulations (configs/week5.json)
python -m src.experiments.optimize                   # greedy and exact test sets, re-simulation, timing (configs/week6.json)
python -m src.faults_lib.fault_catalog               # one CSV row per fault, with the inputs that detect it
python -m src.faults_lib.mutant_audit                # checks that the generated faults are correct and complete
python -m src.analysis.vhdl_compare                  # compares ModelSim results with the Python simulator
```

Add circuit names to run only those, for example `python -m src.experiments.integrated_run HALF_ADDER FULL_ADDER`.

## Releases

- `v1.0-rc1`: release candidate; a clean installation reproduces every Week 4-6 output (`results/clean_install_report.txt`).
