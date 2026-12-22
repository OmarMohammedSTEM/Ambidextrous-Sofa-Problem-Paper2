# The Ambidextrous Moving Sofa Problem — Paper 2

*Variational Coercivity, Regularity-Cone Global Optimality, Ultra-High-Resolution Asymptotics ($N=5000$), and the Silver-Ratio Gudermannian Identity for the Ambidextrous Moving Sofa Problem*

**Author:** Omar Mohammed (ORCID: `0009-0009-4017-0497`)

## Contents

- `paper2_verification.py` — Verifies the Silver-Ratio Gudermannian identity, Romberg tables, and $N=5000$ asymptotics.
- `test_upper_bounds_5000.py` — Scales finite-angle two-family upper bounds to $N=5000$.
- `test_chordal_convergence.py` — Romberg tableau on the chordal polygon sequence.
- `test_romik_exact_path.py` — Discretizes Romik's exact analytic path.
- `src/` — Upper-bound and proof/certificate scripts: `upper_bound.py`, `interval_bound.py`, `test_waist_optimality.py`, `kinematic_icr.py`, `level_set_sofa.py`, `solve_proof.py`, `sos_certificate.py`.
- `data/` — `upper_bound_results.json` ($N=6$ to $30$).

## Run verification

```bash
python3 paper2_verification.py
```

## Other Papers in the Series

- **Paper 1:** [OmarMohammedSTEM/Ambidextrous-Sofa-Problem](https://github.com/OmarMohammedSTEM/Ambidextrous-Sofa-Problem) (Zenodo: [10.5281/zenodo.21195095](https://doi.org/10.5281/zenodo.21195095))
- **Paper 3:** [OmarMohammedSTEM/Ambidextrous-Sofa-Problem-Paper3](https://github.com/OmarMohammedSTEM/Ambidextrous-Sofa-Problem-Paper3) (Zenodo: [10.5281/zenodo.24732131](https://doi.org/10.5281/zenodo.24732131))
