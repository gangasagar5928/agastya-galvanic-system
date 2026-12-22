# Contributing to Agastya Galvanic System

Contributions to simulation scripts, hardware documentation, experimental datasets, and analysis tools are welcome.

## Simulation & Analysis Tools

Located under `tools/`:
- `tools/simulate_agastya_system.py` — Python system simulation
- `tools/efficiency_sweep.m`, `tools/gas_collection.m`, `tools/plot_vt.m`, `tools/polarization_curve.m` — MATLAB analysis scripts

Run the Python simulation:

```bash
python tools/simulate_agastya_system.py
```

## Guidelines

1. Keep claims calibrated to measured or simulated data and cite assumptions clearly in `docs/` and `data/`.
2. Do not commit unverified binary blobs or duplicate large archives.
3. Open an issue or pull request against `main` with a clear summary of changes.
