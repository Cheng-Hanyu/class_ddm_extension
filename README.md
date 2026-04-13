# CLASS with Decaying Dark Matter and Extended Dark Energy Parameterization

This is a modified version of the [**CLASS**](https://github.com/lesgourg/class_public) code (v3.x). It extends the built-in decaying dark matter (DCDM) framework with a three-parameter dark energy equation of state for CDM:

$$w_\mathrm{cdm}(a) = w_0 + w_a (1 - a) + w_b (1 - a)^2$$

This extends the standard CPL parameterization by adding a quadratic term `w_b`, allowing greater flexibility in reconstructing the dark energy history.

## Key Modifications

The main changes from the original CLASS code are marked with `/* Hanyu */` in the source. Modified files:

- `source/background.c` — extended CDM EoS and pressure with `wb_cdm` term; updated `background_w_cdm()`
- `source/input.c` — reads `w0_cdm`, `wa_cdm`, `wb_cdm` from input file
- `source/perturbations.c` — CDM perturbation equations with three-parameter EoS
- `source/thermodynamics.c` — thermodynamics corrections
- `source/output.c` — outputs `w_cdm`, `(.)p_cdm` background quantities
- `include/background.h` — new `w0_cdm`, `wa_cdm`, `wb_cdm` parameters and background indices

## New Input Parameters

Add to your `.ini` file:

```ini
w0_cdm = 0.0   # CDM EoS w0 (default: 0 → standard CDM)
wa_cdm = 0.0   # CDM EoS wa (default: 0)
wb_cdm = 0.0   # CDM EoS wb, quadratic term (default: 0)
```

## Compilation

```bash
make clean
make -j class       # compile binary
make -j             # compile binary + Python wrapper
```

## Citation

If you use this code, please cite:
- **Cheng et al. (2025)** (in preparation)
- The original CLASS paper: [Blas et al. (2011)](https://arxiv.org/abs/1104.2933)
