# Visualising Mechanical-Engineering Formulae in Python

Small numerical models from my mechanical-engineering coursework (2022), each plotted with Matplotlib:

| Script | What it models |
|---|---|
| `otto.py` | Otto cycle P–V diagram from crank angle (compression, heat addition, expansion, heat rejection) and its thermal efficiency |
| `2arm.py` | Forward kinematics of a planar two-link arm, saving one frame per pose (an early robotics exercise) |
| `Air.py` | Air-cushion vehicle breaking ice: cushion pressure vs ice thickness, solved by relaxed Newton–Raphson, plus the optimum relaxation factor |
| `Bicycle.py` | Aerodynamic drag on a cyclist in five riding positions vs drag coefficient and speed |
| `Curvefit.py` | Polynomial fits (degree 1–9) of specific heat vs temperature with `scipy.optimize.curve_fit` |
| `Data.py` | Reads an engine-simulation output file and plots any two of its columns |

`Curvefit.py` and `Data.py` need their input files (`data`, `engine_data.out`), which are not included.

```bash
pip install numpy scipy matplotlib
python otto.py
```
