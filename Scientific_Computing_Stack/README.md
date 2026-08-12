# Scientific Computing Stack

**CHEG 667-013 -- Chemical Engineering with Computers**  
Department of Chemical and Biomolecular Engineering, University of Delaware

---

## Key idea

Use Python's scientific computing libraries to solve the kinds of mathematical problems that arise in chemical engineering.

## Key goals

- Solve nonlinear algebraic equations with root-finding methods
- Perform numerical integration and quadrature
- Fit models to experimental data using nonlinear regression
- Smooth noisy data with non-parametric methods
- Solve initial and boundary value problems for ODEs
- Solve PDEs using finite differences and the method of lines

---

## Sections

| Folder | Topic | Description |
|--------|-------|-------------|
| [Nonlinear_algebraic_equations](Nonlinear_algrbebraic_equations/) | **Root finding** | Newton's method, successive substitution, `scipy.optimize.fsolve`. Applications to VLE, reactor sizing, and pipe flow. |
| [Numerical_integration](Numerical_integration/) | **Quadrature** | Midpoint, trapezoid, Simpson's, and Gaussian quadrature. `scipy.integrate.quad` for challenging integrals. |
| [Curve_fitting](Curve_fitting/) | **Curve fitting** | Nonlinear regression with SciPy and lmfit. Parameter estimation and uncertainty from experimental data. |
| [Non_parametric_models](Non_parametric_models/) | **Smoothing splines** | `scipy.interpolate.UnivariateSpline` for smoothing noisy data. Choosing smoothing parameters and computing derivatives. |
| [DiffEq](DiffEq/) | **Differential equations** | Initial value problems (`solve_ivp`), stiffness, boundary value problems, shooting methods. Reactor dynamics and kinetics. |
| [PDEs and FD](PDEs%20and%20FD/) | **PDEs and finite differences** | Method of lines, finite difference schemes, stability, grid convergence. Heat equation, diffusion-reaction, advection. |

## Notebooks

Notebooks marked **(student)** are the versions distributed for class and **do not contain solutions**. The matching file without the marker is the complete version.

### Nonlinear_algrbebraic_equations — root finding

**Lecture 1 — Newton's method and successive substitution**

| Notebook | Description |
|----------|-------------|
| [0th_scipy_docs.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/0th_scipy_docs.ipynb) | How to read the SciPy documentation and start from a worked example. |
| [1st_newtons_method.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/1st_newtons_method.ipynb) | Newton's method derived from the linear approximation of `f(x)`, then implemented by hand and iterated to convergence. |
| [2nd_nonlinear_eqs_successive_substitution.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/2nd_nonlinear_eqs_successive_substitution.ipynb) | Successive substitution as an alternative to Newton: fixed-point form, convergence behaviour, and when it fails. |
| [3a_derivatives_for_nonlin_alg.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/3a_derivatives_for_nonlin_alg.ipynb) | How a computer takes a derivative: finite differences, step-size trade-offs, and truncation versus round-off error. |
| [3rd_nonlin_alg_eqn_scipy.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/3rd_nonlin_alg_eqn_scipy.ipynb) | Handing the problem to SciPy: `fsolve` and `root`, and what the solver returns. |
| [4th_ChE_examples_nonlinalg.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/4th_ChE_examples_nonlinalg.ipynb) | Problem statement for the pipe-flow example — Bernoulli between two reservoirs, with friction factor as the nonlinearity. |
| [VLE_1.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/VLE_1.ipynb) | Vapor-liquid equilibrium via `root_scalar` and `brentq`; the opening of a homework assignment. |
| [intro_tables.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/intro_tables.ipynb) | Short aside on the Great Tables package for presentation-quality tables in project work. |
| [newtons method-Class.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/newtons%20method-Class.ipynb) | **(student)** No solutions. |
| [nonlinear eqs successive substitution-Class.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/nonlinear%20eqs%20successive%20substitution-Class.ipynb) | **(student)** No solutions. |
| [derivatives for nonlin alg-Class.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/derivatives%20for%20nonlin%20alg-Class.ipynb) | **(student)** No solutions. Uses the deprecated `scipy.misc` — see notes below. |
| [non alg eqn scipy-Class.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/non%20alg%20eqn%20scipy-Class.ipynb) | **(student)** No solutions. |

**Lecture 2 — automatic differentiation**

| Notebook | Description |
|----------|-------------|
| [3a_derivatives_for_nonlin_alg.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_2/3a_derivatives_for_nonlin_alg.ipynb) | Numerical derivatives, revised from the lecture 1 copy. |
| [4th_ChE_examples_nonlinalg.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_2/4th_ChE_examples_nonlinalg.ipynb) | Pipe-flow problem statement, carried forward from lecture 1. |
| [test_autograd-Class.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_2/test_autograd-Class.ipynb) | **(student)** Automatic differentiation with `autograd` — exact derivatives without finite-difference error, via `grad` and `elementwise_grad`. |
| [Class_3rd_nonlin_alg_eqn_scipy.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_2/Class_3rd_nonlin_alg_eqn_scipy.ipynb) | **(student)** No solutions. |

**Lecture 3 — systems of equations and ChE applications**

| Notebook | Description |
|----------|-------------|
| [0th_rootfinding_multiple_eqs.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_3/0th_rootfinding_multiple_eqs.ipynb) | Framing notebook: moving from a single equation to coupled systems. |
| [1st_2nd_fluid flow example.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_3/1st_2nd_fluid%20flow%20example.ipynb) | Full pipe-flow solution — Bernoulli plus a Colebrook-type friction correlation solved with `root`. |
| [newton_tutorial_claude.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_3/newton_tutorial_claude.ipynb) | Step-by-step Newton-Raphson walkthrough with geometric illustrations of each iteration. |
| [cstr example-Class.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_3/cstr%20example-Class.ipynb) | **(student)** CSTR steady state solved with `root`. |
| [mchem_startup.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_3/mchem_startup.ipynb) | One-cell demo of `mhchem` LaTeX syntax for typesetting reaction equations in markdown. |
| [Class_1st_fluid flow example.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_3/Class_1st_fluid%20flow%20example.ipynb) | **(student)** No solutions. |
| [Class_2nd_fluid flow example.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_3/Class_2nd_fluid%20flow%20example.ipynb) | **(student)** Problem statement only. |

**Lecture 4 — CSTR case study and Python tooling**

| Notebook | Description |
|----------|-------------|
| [cstr example.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_4/cstr%20example.ipynb) | Extended CSTR exercise: sweep operating conditions with pandas, solve each case with `root`, and plot the result with Seaborn. |
| [CLASS_cstr example.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_4/CLASS_cstr%20example.ipynb) | **(student)** No solutions. |
| [numpy_array_slicing_tutorial.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_4/numpy_array_slicing_tutorial.ipynb) | Array slicing from scratch — basic slices, strides, multidimensional indexing, and views versus copies. |
| [json_and_notebooks_tutorial_1.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_4/json_and_notebooks_tutorial_1.ipynb) | What JSON is and why a `.ipynb` file is one — useful background for understanding diffs and merge conflicts. |
| [lorenz_attractor.ipynb](Nonlinear_algrbebraic_equations/scientific_computing_lecture_4/lorenz_attractor.ipynb) | The Lorenz system solved with `solve_ivp`, with 3-D plots, animation, and interactive parameter sliders. |

### Numerical_integration — quadrature

**Lecture 1**

| Notebook | Description |
|----------|-------------|
| [quadrature_tutorial_1.ipynb](Numerical_integration/numerical_integration_1/quadrature_tutorial_1.ipynb) | The main quadrature reference: trapezoid, Simpson's, and Gaussian rules built up from the weighted-sum definition, plus `quad` and `dblquad` for hard integrals. |
| [numerical integration-Class.ipynb](Numerical_integration/numerical_integration_1/numerical%20integration-Class.ipynb) | **(student)** No solutions. |
| [fstrings_tutorial.ipynb](Numerical_integration/numerical_integration_1/fstrings_tutorial.ipynb) | Formatting numeric output with f-strings — alignment, precision, and scientific notation. |
| [class_update.ipynb](Numerical_integration/numerical_integration_1/class_update.ipynb) | **(student)** Short homework guidance on adapting a function to operate on DataFrame rows. |

**Lecture 2 — object-oriented modelling**

| Notebook | Description |
|----------|-------------|
| [python_oo_stuff-Class.ipynb](Numerical_integration/numerical_integration_2/python_oo_stuff-Class.ipynb) | **(student)** Functional versus object-oriented styles for numerical models. |
| [0th_objects tutorial.ipynb](Numerical_integration/numerical_integration_2/0th_objects%20tutorial.ipynb) | Python classes from the ground up: attributes, methods, and `__init__`. |
| [pfr_oo-Class.ipynb](Numerical_integration/numerical_integration_2/pfr_oo-Class.ipynb) | **(student)** Plug-flow reactor rebuilt as a class, with `quad` for the design integral. |
| [drones in CPI.ipynb](Numerical_integration/numerical_integration_2/drones%20in%20CPI.ipynb) | Short motivational piece on drone inspection in the chemical process industries. |
| [json_and_notebooks_tutorial_1.ipynb](Numerical_integration/numerical_integration_2/json_and_notebooks_tutorial_1.ipynb) | Duplicate of the JSON tutorial in `Nonlinear_algrbebraic_equations/scientific_computing_lecture_4`. |
| [lorenz_attractor.ipynb](Numerical_integration/numerical_integration_2/lorenz_attractor.ipynb) | Duplicate of the Lorenz attractor notebook in `Nonlinear_algrbebraic_equations/scientific_computing_lecture_4`. |

### Curve_fitting — nonlinear regression

| Notebook | Description |
|----------|-------------|
| [Intro topics.ipynb](Curve_fitting/Intro%20topics.ipynb) | Why curve fitting underpins nearly all engineering simulation — thermodynamics, kinetics, and transport models. Read first. |
| [1 - curve fit with scipy.ipynb](Curve_fitting/1%20-%20curve%20fit%20with%20scipy.ipynb) | Baseline approach with `scipy.optimize.curve_fit`: define a model, fit, and inspect the covariance. |
| [nonlinear_regression_lmfit.ipynb](Curve_fitting/nonlinear_regression_lmfit.ipynb) | The full `lmfit` tutorial with learning objectives — named `Parameters`, bounds, fixed values, and uncertainty estimates. |
| [2 - curve fit with lmfit-Class1.ipynb](Curve_fitting/2%20-%20curve%20fit%20with%20lmfit-Class1.ipynb) | **(student)** Accessing best-fit parameter values from an `lmfit` result. |
| [3 - curve fit with lmfit efficient-Class.ipynb](Curve_fitting/3%20-%20curve%20fit%20with%20lmfit%20efficient-Class.ipynb) | **(student)** Adding many parameters at once rather than one at a time. |
| [4 - curve fit with lmfit guesses.ipynb](Curve_fitting/4%20-%20curve%20fit%20with%20lmfit%20guesses.ipynb) | Why initial guesses matter, with `ipywidgets` sliders for exploring the parameter space interactively. |
| [PAA/PAA_Viscosity_Fitting.ipynb](Curve_fitting/PAA/PAA_Viscosity_Fitting.ipynb) | Applied case study: fitting rheological models to polyacrylamide solution viscosity data. |
| [pandas comment.ipynb](Curve_fitting/pandas%20comment.ipynb) | Brief note on using pandas alongside fitting workflows. |

### Non_parametric_models — smoothing splines

| Notebook | Description |
|----------|-------------|
| [smoothing_splines_tutorial_5.ipynb](Non_parametric_models/smoothing_splines_tutorial_5.ipynb) | Current version of the tutorial: `UnivariateSpline` for smoothing noisy data, choosing the smoothing factor `s`, and differentiating the fitted spline. |
| [smoothing_splines_tutorial_3.ipynb](Non_parametric_models/smoothing_splines_tutorial_3.ipynb) | Earlier revision of the same tutorial. |
| [smoothing_splines_exercises.ipynb](Non_parametric_models/smoothing_splines_exercises.ipynb) | Self-contained practice problems reinforcing the tutorial. |

### DiffEq — ordinary differential equations

**Lecture 1 — introducing `solve_ivp`**

| Notebook | Description |
|----------|-------------|
| [CLASS_lorenz_solve_ivp_1.ipynb](DiffEq/DiffEq_lecture_1/CLASS_lorenz_solve_ivp_1.ipynb) | **(student)** `solve_ivp` introduced through the Lorenz system, with 3-D trajectories and interactive controls. |
| [CLASS_chem_eng_solve_ivp.ipynb](DiffEq/DiffEq_lecture_1/CLASS_chem_eng_solve_ivp.ipynb) | **(student)** `solve_ivp` applied to reactor dynamics, built up from first principles. |
| [lorenz_exercises.ipynb](DiffEq/DiffEq_lecture_1/lorenz_exercises.ipynb) | Graded exercises following the Lorenz tutorial — sensitivity to initial conditions and trajectory divergence. |
| [cstr_multiplicity.ipynb](DiffEq/DiffEq_lecture_1/cstr_multiplicity.ipynb) | Steady-state multiplicity in a non-isothermal CSTR (see lecture 3 for the current copy). |
| [look ivp.ipynb](DiffEq/DiffEq_lecture_1/look%20ivp.ipynb) | Neat trick: evaluating an integral by posing it as an initial value problem and calling `solve_ivp`. |
| [module look.ipynb](DiffEq/DiffEq_lecture_1/module%20look.ipynb) | Python modules and imports, using the classic `fibo` example. |

**Lecture 2 — Euler's method**

| Notebook | Description |
|----------|-------------|
| [euler_method_ivp.ipynb](DiffEq/DiffEq_Lecture_2_IVPs/euler_method_ivp.ipynb) | Explicit Euler implemented by hand, with step-size and stability behaviour shown interactively before handing off to `solve_ivp`. |

**Lecture 3 — reactor dynamics**

| Notebook | Description |
|----------|-------------|
| [cstr_multiplicity.ipynb](DiffEq/DiffEq_Lecture_3_IVPs/cstr_multiplicity.ipynb) | Steady-state multiplicity for an exothermic first-order reaction: three steady states from the heat generation/removal balance, with stability from dynamic simulation. |
| [CLASS_cstr_multiplicity.ipynb](DiffEq/DiffEq_Lecture_3_IVPs/CLASS_cstr_multiplicity.ipynb) | **(student)** No solutions. |
| [mult_ss_CSTR_description.ipynb](DiffEq/DiffEq_Lecture_3_IVPs/mult_ss_CSTR_description.ipynb) | Prose description of the multiplicity case study — background reading, no code. |
| [damkohler_number_1.ipynb](DiffEq/DiffEq_Lecture_3_IVPs/damkohler_number_1.ipynb) | The Damköhler number as dimensionless reaction engineering, with `brentq` and interactive sliders. |
| [cstr pandas apply soln.ipynb](DiffEq/DiffEq_Lecture_3_IVPs/cstr%20pandas%20apply%20soln.ipynb) | Homework solution: using `apply` over DataFrame rows to solve the CSTR equations across many flow rates at once. |

**Lecture 4 — boundary value problems**

| Notebook | Description |
|----------|-------------|
| [spread_bvp.ipynb](DiffEq/DiffEq%29Lecture_4_BVPs/spread_bvp.ipynb) | Worked examples of `solve_bvp`, the direct route to boundary value problems. |
| [shooting_method_example.ipynb](DiffEq/DiffEq%29Lecture_4_BVPs/shooting_method_example.ipynb) | The shooting method — recasting a BVP as an IVP plus a root-find on the unknown initial slope. Adapted from *Python Programming and Numerical Methods*. |
| [shooting_method_example-Class.ipynb](DiffEq/DiffEq%29Lecture_4_BVPs/shooting_method_example-Class.ipynb) | **(student)** No solutions. |
| [che example.ipynb](DiffEq/DiffEq%29Lecture_4_BVPs/che%20example.ipynb) | Shooting method applied to the concentration profile in a catalytic reactor. |
| [che example-Class.ipynb](DiffEq/DiffEq%29Lecture_4_BVPs/che%20example-Class.ipynb) | **(student)** No solutions. |

### PDEs and FD — partial differential equations

| Notebook | Description |
|----------|-------------|
| [finite_difference_tutorial.ipynb](PDEs%20and%20FD/finite_difference_tutorial.ipynb) | Deriving first- and second-order finite difference approximations and their truncation error. The fullest treatment of the four FD notebooks. |
| [finite_difference_tutorial_1.ipynb](PDEs%20and%20FD/finite_difference_tutorial_1.ipynb) | Shorter revision of the above with interactive widgets. |
| [fdm_tutorial.ipynb](PDEs%20and%20FD/fdm_tutorial.ipynb) | Assembling a finite difference system into a matrix and solving it with `scipy.linalg`. |
| [fdm_tutorial_1.ipynb](PDEs%20and%20FD/fdm_tutorial_1.ipynb) | Revision of `fdm_tutorial.ipynb`. |
| [mol_intro.ipynb](PDEs%20and%20FD/mol_intro.ipynb) | The method of lines introduced gently — discretize in space, then hand the resulting ODE system to `solve_ivp`. Start here for PDEs. |
| [method_of_lines_pde.ipynb](PDEs%20and%20FD/method_of_lines_pde.ipynb) | Method of lines in full, applied to chemical engineering transport problems. |
| [che667 S26 transient FD Class.ipynb](PDEs%20and%20FD/che667%20S26%20transient%20FD%20Class.ipynb) | **(student)** Transient heat conduction by finite differences — the S26 in-class notebook. |
| [matplotlib_animations_tutorial.ipynb](PDEs%20and%20FD/matplotlib_animations_tutorial.ipynb) | Animating time-dependent solutions: travelling concentration waves and thermal transients. |
| [animation_example.ipynb](PDEs%20and%20FD/animation_example.ipynb) | Minimal `FuncAnimation` snippet, no commentary. |
| [HW_method_of_lines.ipynb](PDEs%20and%20FD/HW/HW_method_of_lines.ipynb) | Homework: solve a parabolic PDE with the method of lines. Includes a name field and marking structure. |

### Notes

**Duplicated notebooks.** Several files appear in more than one place, with the copies substantively identical:

- `cstr_multiplicity.ipynb` — in `DiffEq_lecture_1` and `DiffEq_Lecture_3_IVPs` (`DiffEq_Lecture_3_IVPs` looks like the current one)
- `json_and_notebooks_tutorial_1.ipynb` and `lorenz_attractor.ipynb` — in both `scientific_computing_lecture_4` and `numerical_integration_2`
- `3a_derivatives_for_nonlin_alg.ipynb` and `4th_ChE_examples_nonlinalg.ipynb` — in both `scientific_computing_lecture_1` and `scientific_computing_lecture_2`

**Superseded revisions.** `fdm_tutorial.ipynb` / `fdm_tutorial_1.ipynb`, `finite_difference_tutorial.ipynb` / `finite_difference_tutorial_1.ipynb`, and `smoothing_splines_tutorial_3.ipynb` / `_5.ipynb` are successive drafts of the same material rather than distinct topics.

**Folder name typos.** `Nonlinear_algrbebraic_equations` should be `Nonlinear_algebraic_equations`, and `DiffEq)Lecture_4_BVPs` has a stray `)` where an underscore belongs. Both are safe to rename with `git mv`, though the links in this file would need updating to match.

**Naming conventions.** Student copies use four different markers: `CLASS_` prefix, `Class_` prefix, `class_` prefix, and `-Class` suffix. One convention would make them easier to filter.

**Deprecation.** `derivatives for nonlin alg-Class.ipynb` imports `scipy.misc`, which was removed in SciPy 1.12. The updated `3a_derivatives_for_nonlin_alg.ipynb` uses `scipy.optimize` instead.

---

## Key libraries

| Library | Used for |
|---------|----------|
| `numpy` | Arrays, linear algebra |
| `scipy.optimize` | Root finding (`fsolve`, `root`), curve fitting (`curve_fit`) |
| `scipy.integrate` | Quadrature (`quad`), ODE solvers (`solve_ivp`) |
| `scipy.interpolate` | Splines (`UnivariateSpline`) |
| `lmfit` | Parameter estimation with uncertainty |
| `matplotlib` | Plotting and animation |
