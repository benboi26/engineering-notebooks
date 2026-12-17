# Engineering Notebooks

Jupyter notebooks from my Electronics Engineering years at Ateneo de Manila University (2020–2021). They use Python and Julia for visualizing, numerical methods and simulation.

| # | Notebook | Course | Language | What it does |
|---|---|---|---|---|
| 01 | [Electromagnetics 3D Plots](01-electromagnetics-3d-plots/electromagnetics_3d_plots.ipynb) | Electromagnetics Lab | Python (NumPy, Matplotlib) | 3D plots of rectangular, cylindrical and spherical coordinate surfaces, their unit vectors, parametric curves and surfaces, and vector fields |
| 02 | [Root-Finding Methods](02-root-finding-julia/root_finding_methods.ipynb) | Adv. Engineering Math (ENGG 27) | Julia | Fixed-point iteration, Newton-Raphson and bisection, each with convergence plots |
| 03 | [Finite Potential Well](03-finite-potential-well/finite_potential_well.ipynb) | Materials Science & Engineering | Python (NumPy, SciPy) | Finds the bound-state energies of a quantum particle in a finite potential well with numerical root finding, then plots the wavefunctions and probability densities |

## Previews

| Cylindrical coordinate surfaces | Vector field on a surface |
|---|---|
| ![](images/em-cylindrical.png) | ![](images/em-vector-field.png) |

| Fixed-point iteration | Bisection convergence |
|---|---|
| ![](images/fixed-point.png) | ![](images/bisection.png) |

| Bound-state wavefunctions in a finite potential well |
|---|
| ![](images/wavefunctions.png) |

## Run them

- **Python notebooks (01, 03):** `pip install numpy scipy matplotlib seaborn jupyter`, then open in Jupyter.
- **Julia notebook (02):** install [IJulia](https://github.com/JuliaLang/IJulia.jl). The first cell installs `Plots`.

GitHub shows every notebook directly, outputs included.

## Credits

- 01: with San Juan
- 02: with John Neil Chan
- 03: with Avila and Cabrera. Parts of the plotting code are adapted from [LibreTexts: The Particle in a Finite Box](https://chem.libretexts.org/Courses/University_of_California_Davis/UCD_Chem_110A%3A_Physical_Chemistry__I), as credited in the notebook.
