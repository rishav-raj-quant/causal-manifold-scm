# CausalManifold-SCM

This Python package brings together several causal-inference experiments: continuous DAG discovery, structural causal models, Double Machine Learning and conformal prediction intervals.

## Modules

- `dag_optimizer.py` — a NOTEARS-style augmented-Lagrangian optimiser for learning a weighted DAG from observational data.
- `structural_equations.py` — structural causal model setup and observational/interventional sampling.
- `double_ml.py` — a partially linear Double Machine Learning estimator with cross-fitting.
- `conformal.py` — conformal prediction intervals for model outputs.
- `graph_metrics.py` — graph-structure metrics.
- `synthetic_generators.py` — synthetic DAG and structural-equation data generation.
- `cli_pipeline.py` — an example pipeline.

## Tests

The `tests/` directory contains checks for acyclicity, DAG optimisation, interventions, DML estimation and conformal interval behavior. The tests use synthetic data.

Install the dependencies in the project configuration, then run:

```bash
pytest
```

## Scope and limitations

The current examples are primarily synthetic. They demonstrate algorithms and software structure; they do not establish causal effects in a real dataset or prove that a learned graph is the true causal graph. Causal conclusions require assumptions about confounding, measurement, identification and data collection that code alone cannot verify.

This is a research and learning package. No production or real-world causal-discovery claim is made.
