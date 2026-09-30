# Scientific Computing Stack

**CHEG 667-013 — Chemical Engineering with Computers**  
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
| [Nonlinear_algebraic_equations](nonlinear-algebraic-equations/) | **Root finding** | Newton's method, successive substitution, `scipy.optimize.fsolve`. Applications to VLE, reactor sizing, and pipe flow. |
| [numerical-integration](numerical-integration/) | **Quadrature** | Midpoint, trapezoid, Simpson's, and Gaussian quadrature. `scipy.integrate.quad` for challenging integrals. |
| [curve-fitting](curve-fitting/) | **Curve fitting** | Nonlinear regression with SciPy and lmfit. Parameter estimation and uncertainty from experimental data. |
| [non-parametric-models](non-parametric-models/) | **Smoothing splines** | `scipy.interpolate.UnivariateSpline` for smoothing noisy data. Choosing smoothing parameters and computing derivatives. |
| [DiffEq](diffeq/) | **Differential equations** | Initial value problems (`solve_ivp`), stiffness, boundary value problems, shooting methods. Reactor dynamics and kinetics. |
| [pdes-and-fd](pdes-and-fd/) | **PDEs and finite differences** | Method of lines, finite difference schemes, stability, grid convergence. Heat equation, diffusion-reaction, advection. |

## Notebooks

Notebooks marked **(student)** are the versions distributed for class and **do not contain solutions**. The matching file without the marker is the complete version.

### nonlinear-algebraic-equations — root finding

#### Lecture 1 — Newton's method and successive substitution

- **[`0th-scipy-docs.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/0th-scipy-docs.ipynb)** — How to read the SciPy documentation and start from a worked example.
- **[`1st-newtons-method.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/1st-newtons-method.ipynb)** — Newton's method derived from the linear approximation of `f(x)`, then implemented by hand and iterated to convergence.
- **[`2nd-nonlinear-eqs-successive-substitution.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/2nd-nonlinear-eqs-successive-substitution.ipynb)** — Successive substitution as an alternative to Newton: fixed-point form, convergence behaviour, and when it fails.
- **[`3a-derivatives-for-nonlin-alg.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/3a-derivatives-for-nonlin-alg.ipynb)** — How a computer takes a derivative: finite differences, step-size trade-offs, and truncation versus round-off error.
- **[`3rd-nonlin-alg-eqn-scipy.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/3rd-nonlin-alg-eqn-scipy.ipynb)** — Handing the problem to SciPy: `fsolve` and `root`, and what the solver returns.
- **[`4th-che-examples-nonlinalg.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/4th-che-examples-nonlinalg.ipynb)** — Problem statement for the pipe-flow example — Bernoulli between two reservoirs, with friction factor as the nonlinearity.
- **[`vle-1.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/vle-1.ipynb)** — Vapor-liquid equilibrium via `root_scalar` and `brentq`; the opening of a homework assignment.
- **[`intro-tables.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/intro-tables.ipynb)** — Short aside on the Great Tables package for presentation-quality tables in project work.
- **[`newtons-method-class.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/newtons-method-class.ipynb)** *(student)* — No solutions.
- **[`nonlinear-eqs-successive-substitution-class.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/nonlinear-eqs-successive-substitution-class.ipynb)** *(student)* — No solutions.
- **[`derivatives-for-nonlin-alg-class.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/derivatives-for-nonlin-alg-class.ipynb)** *(student)* — No solutions. Uses the deprecated `scipy.misc` — see notes below.
- **[`non-alg-eqn-scipy-class.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-1/non-alg-eqn-scipy-class.ipynb)** *(student)* — No solutions.

#### Lecture 2 — automatic differentiation

- **[`3a-derivatives-for-nonlin-alg.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-2/3a-derivatives-for-nonlin-alg.ipynb)** — Numerical derivatives, revised from the lecture 1 copy.
- **[`4th-che-examples-nonlinalg.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-2/4th-che-examples-nonlinalg.ipynb)** — Pipe-flow problem statement, carried forward from lecture 1.
- **[`test-autograd-class.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-2/test-autograd-class.ipynb)** *(student)* — Automatic differentiation with `autograd` — exact derivatives without finite-difference error, via `grad` and `elementwise_grad`.
- **[`class-3rd-nonlin-alg-eqn-scipy.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-2/class-3rd-nonlin-alg-eqn-scipy.ipynb)** *(student)* — No solutions.

#### Lecture 3 — systems of equations and ChE applications

- **[`0th-rootfinding-multiple-eqs.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-3/0th-rootfinding-multiple-eqs.ipynb)** — Framing notebook: moving from a single equation to coupled systems.
- **[`1st-2nd-fluid-flow-example.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-3/1st-2nd-fluid-flow-example.ipynb)** — Full pipe-flow solution — Bernoulli plus a Colebrook-type friction correlation solved with `root`.
- **[`newton-tutorial-claude.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-3/newton-tutorial-claude.ipynb)** — Step-by-step Newton-Raphson walkthrough with geometric illustrations of each iteration.
- **[`cstr-example-class.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-3/cstr-example-class.ipynb)** *(student)* — CSTR steady state solved with `root`.
- **[`mchem-startup.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-3/mchem-startup.ipynb)** — One-cell demo of `mhchem` LaTeX syntax for typesetting reaction equations in markdown.
- **[`class-1st-fluid-flow-example.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-3/class-1st-fluid-flow-example.ipynb)** *(student)* — No solutions.
- **[`class-2nd-fluid-flow-example.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-3/class-2nd-fluid-flow-example.ipynb)** *(student)* — Problem statement only.

#### Lecture 4 — CSTR case study and Python tooling

- **[`cstr-example.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-4/cstr-example.ipynb)** — Extended CSTR exercise: sweep operating conditions with pandas, solve each case with `root`, and plot the result with Seaborn.
- **[`class-cstr-example.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-4/class-cstr-example.ipynb)** *(student)* — No solutions.
- **[`numpy-array-slicing-tutorial.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-4/numpy-array-slicing-tutorial.ipynb)** — Array slicing from scratch — basic slices, strides, multidimensional indexing, and views versus copies.
- **[`json-and-notebooks-tutorial-1.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-4/json-and-notebooks-tutorial-1.ipynb)** — What JSON is and why a `.ipynb` file is one — useful background for understanding diffs and merge conflicts.
- **[`lorenz-attractor.ipynb`](nonlinear-algebraic-equations/scientific-computing-lecture-4/lorenz-attractor.ipynb)** — The Lorenz system solved with `solve_ivp`, with 3-D plots, animation, and interactive parameter sliders.

### numerical-integration — quadrature

#### Lecture 1

- **[`quadrature-tutorial-1.ipynb`](numerical-integration/numerical-integration-1/quadrature-tutorial-1.ipynb)** — The main quadrature reference: trapezoid, Simpson's, and Gaussian rules built up from the weighted-sum definition, plus `quad` and `dblquad` for hard integrals.
- **[`numerical-integration-class.ipynb`](numerical-integration/numerical-integration-1/numerical-integration-class.ipynb)** *(student)* — No solutions.
- **[`fstrings-tutorial.ipynb`](numerical-integration/numerical-integration-1/fstrings-tutorial.ipynb)** — Formatting numeric output with f-strings — alignment, precision, and scientific notation.
- **[`class-update.ipynb`](numerical-integration/numerical-integration-1/class-update.ipynb)** *(student)* — Short homework guidance on adapting a function to operate on DataFrame rows.

#### Lecture 2 — object-oriented modelling

- **[`python-oo-stuff-class.ipynb`](numerical-integration/numerical-integration-2/python-oo-stuff-class.ipynb)** *(student)* — Functional versus object-oriented styles for numerical models.
- **[`0th-objects-tutorial.ipynb`](numerical-integration/numerical-integration-2/0th-objects-tutorial.ipynb)** — Python classes from the ground up: attributes, methods, and `__init__`.
- **[`pfr-oo-class.ipynb`](numerical-integration/numerical-integration-2/pfr-oo-class.ipynb)** *(student)* — Plug-flow reactor rebuilt as a class, with `quad` for the design integral.
- **[`drones-in-cpi.ipynb`](numerical-integration/numerical-integration-2/drones-in-cpi.ipynb)** — Short motivational piece on drone inspection in the chemical process industries.
- **[`json-and-notebooks-tutorial-1.ipynb`](numerical-integration/numerical-integration-2/json-and-notebooks-tutorial-1.ipynb)** — Duplicate of the JSON tutorial in `nonlinear-algebraic-equations/scientific-computing-lecture-4`.
- **[`lorenz-attractor.ipynb`](numerical-integration/numerical-integration-2/lorenz-attractor.ipynb)** — Duplicate of the Lorenz attractor notebook in `nonlinear-algebraic-equations/scientific-computing-lecture-4`.

### curve-fitting — nonlinear regression

- **[`intro-topics.ipynb`](curve-fitting/intro-topics.ipynb)** — Why curve fitting underpins nearly all engineering simulation — thermodynamics, kinetics, and transport models. Read first.
- **[`1-curve-fit-with-scipy.ipynb`](curve-fitting/1-curve-fit-with-scipy.ipynb)** — Baseline approach with `scipy.optimize.curve_fit`: define a model, fit, and inspect the covariance.
- **[`nonlinear-regression-lmfit.ipynb`](curve-fitting/nonlinear-regression-lmfit.ipynb)** — The full `lmfit` tutorial with learning objectives — named `Parameters`, bounds, fixed values, and uncertainty estimates.
- **[`2-curve-fit-with-lmfit-class1.ipynb`](curve-fitting/2-curve-fit-with-lmfit-class1.ipynb)** *(student)* — Accessing best-fit parameter values from an `lmfit` result.
- **[`3-curve-fit-with-lmfit-efficient-class.ipynb`](curve-fitting/3-curve-fit-with-lmfit-efficient-class.ipynb)** *(student)* — Adding many parameters at once rather than one at a time.
- **[`4-curve-fit-with-lmfit-guesses.ipynb`](curve-fitting/4-curve-fit-with-lmfit-guesses.ipynb)** — Why initial guesses matter, with `ipywidgets` sliders for exploring the parameter space interactively.
- **[`paa/paa-viscosity-fitting.ipynb`](curve-fitting/paa/paa-viscosity-fitting.ipynb)** — Applied case study: fitting rheological models to polyacrylamide solution viscosity data.
- **[`pandas-comment.ipynb`](curve-fitting/pandas-comment.ipynb)** — Brief note on using pandas alongside fitting workflows.

### non-parametric-models — smoothing splines

- **[`smoothing-splines-tutorial-5.ipynb`](non-parametric-models/smoothing-splines-tutorial-5.ipynb)** — Current version of the tutorial: `UnivariateSpline` for smoothing noisy data, choosing the smoothing factor `s`, and differentiating the fitted spline.
- **[`smoothing-splines-tutorial-3.ipynb`](non-parametric-models/smoothing-splines-tutorial-3.ipynb)** — Earlier revision of the same tutorial.
- **[`smoothing-splines-exercises.ipynb`](non-parametric-models/smoothing-splines-exercises.ipynb)** — Self-contained practice problems reinforcing the tutorial.

### DiffEq — ordinary differential equations

#### Lecture 1 — introducing `solve_ivp`

- **[`class-lorenz-solve-ivp-1.ipynb`](diffeq/diffeq-lecture-1/class-lorenz-solve-ivp-1.ipynb)** *(student)* — `solve_ivp` introduced through the Lorenz system, with 3-D trajectories and interactive controls.
- **[`class-chem-eng-solve-ivp.ipynb`](diffeq/diffeq-lecture-1/class-chem-eng-solve-ivp.ipynb)** *(student)* — `solve_ivp` applied to reactor dynamics, built up from first principles.
- **[`lorenz-exercises.ipynb`](diffeq/diffeq-lecture-1/lorenz-exercises.ipynb)** — Graded exercises following the Lorenz tutorial — sensitivity to initial conditions and trajectory divergence.
- **[`cstr-multiplicity.ipynb`](diffeq/diffeq-lecture-1/cstr-multiplicity.ipynb)** — Steady-state multiplicity in a non-isothermal CSTR (see lecture 3 for the current copy).
- **[`look-ivp.ipynb`](diffeq/diffeq-lecture-1/look-ivp.ipynb)** — Neat trick: evaluating an integral by posing it as an initial value problem and calling `solve_ivp`.
- **[`module-look.ipynb`](diffeq/diffeq-lecture-1/module-look.ipynb)** — Python modules and imports, using the classic `fibo` example.

#### Lecture 2 — Euler's method

- **[`euler-method-ivp.ipynb`](diffeq/diffeq-lecture-2-ivps/euler-method-ivp.ipynb)** — Explicit Euler implemented by hand, with step-size and stability behaviour shown interactively before handing off to `solve_ivp`.

#### Lecture 3 — reactor dynamics

- **[`cstr-multiplicity.ipynb`](diffeq/diffeq-lecture-3-ivps/cstr-multiplicity.ipynb)** — Steady-state multiplicity for an exothermic first-order reaction: three steady states from the heat generation/removal balance, with stability from dynamic simulation.
- **[`class-cstr-multiplicity.ipynb`](diffeq/diffeq-lecture-3-ivps/class-cstr-multiplicity.ipynb)** *(student)* — No solutions.
- **[`mult-ss-cstr-description.ipynb`](diffeq/diffeq-lecture-3-ivps/mult-ss-cstr-description.ipynb)** — Prose description of the multiplicity case study — background reading, no code.
- **[`damkohler-number-1.ipynb`](diffeq/diffeq-lecture-3-ivps/damkohler-number-1.ipynb)** — The Damköhler number as dimensionless reaction engineering, with `brentq` and interactive sliders.
- **[`cstr-pandas-apply-soln.ipynb`](diffeq/diffeq-lecture-3-ivps/cstr-pandas-apply-soln.ipynb)** — Homework solution: using `apply` over DataFrame rows to solve the CSTR equations across many flow rates at once.

#### Lecture 4 — boundary value problems

- **[`spread-bvp.ipynb`](diffeq/diffeq-lecture-4-bvps/spread-bvp.ipynb)** — Worked examples of `solve_bvp`, the direct route to boundary value problems.
- **[`shooting-method-example.ipynb`](diffeq/diffeq-lecture-4-bvps/shooting-method-example.ipynb)** — The shooting method — recasting a BVP as an IVP plus a root-find on the unknown initial slope. Adapted from *Python Programming and Numerical Methods*.
- **[`shooting-method-example-class.ipynb`](diffeq/diffeq-lecture-4-bvps/shooting-method-example-class.ipynb)** *(student)* — No solutions.
- **[`che-example.ipynb`](diffeq/diffeq-lecture-4-bvps/che-example.ipynb)** — Shooting method applied to the concentration profile in a catalytic reactor.
- **[`che-example-class.ipynb`](diffeq/diffeq-lecture-4-bvps/che-example-class.ipynb)** *(student)* — No solutions.

### pdes-and-fd — partial differential equations

- **[`finite-difference-tutorial.ipynb`](pdes-and-fd/finite-difference-tutorial.ipynb)** — Deriving first- and second-order finite difference approximations and their truncation error. The fullest treatment of the four FD notebooks.
- **[`finite-difference-tutorial-1.ipynb`](pdes-and-fd/finite-difference-tutorial-1.ipynb)** — Shorter revision of the above with interactive widgets.
- **[`fdm-tutorial.ipynb`](pdes-and-fd/fdm-tutorial.ipynb)** — Assembling a finite difference system into a matrix and solving it with `scipy.linalg`.
- **[`fdm-tutorial-1.ipynb`](pdes-and-fd/fdm-tutorial-1.ipynb)** — Revision of `fdm-tutorial.ipynb`.
- **[`mol-intro.ipynb`](pdes-and-fd/mol-intro.ipynb)** — The method of lines introduced gently — discretize in space, then hand the resulting ODE system to `solve_ivp`. Start here for PDEs.
- **[`method-of-lines-pde.ipynb`](pdes-and-fd/method-of-lines-pde.ipynb)** — Method of lines in full, applied to chemical engineering transport problems.
- **[`che667-s26-transient-fd-class.ipynb`](pdes-and-fd/che667-s26-transient-fd-class.ipynb)** *(student)* — Transient heat conduction by finite differences — the S26 in-class notebook.
- **[`matplotlib-animations-tutorial.ipynb`](pdes-and-fd/matplotlib-animations-tutorial.ipynb)** — Animating time-dependent solutions: travelling concentration waves and thermal transients.
- **[`animation-example.ipynb`](pdes-and-fd/animation-example.ipynb)** — Minimal `FuncAnimation` snippet, no commentary.
- **[`hw-method-of-lines.ipynb`](pdes-and-fd/hw/hw-method-of-lines.ipynb)** — Homework: solve a parabolic PDE with the method of lines. Includes a name field and marking structure.

### Notes

**Duplicated notebooks.** Several files appear in more than one place, with the copies substantively identical:

- `cstr-multiplicity.ipynb` — in `diffeq-lecture-1` and `diffeq-lecture-3-ivps` (`diffeq-lecture-3-ivps` looks like the current one)
- `json-and-notebooks-tutorial-1.ipynb` and `lorenz-attractor.ipynb` — in both `scientific-computing-lecture-4` and `numerical-integration-2`
- `3a-derivatives-for-nonlin-alg.ipynb` and `4th-che-examples-nonlinalg.ipynb` — in both `scientific-computing-lecture-1` and `scientific-computing-lecture-2`

**Superseded revisions.** `fdm-tutorial.ipynb` / `fdm-tutorial-1.ipynb`, `finite-difference-tutorial.ipynb` / `finite-difference-tutorial-1.ipynb`, and `smoothing-splines-tutorial-3.ipynb` / `-5.ipynb` are successive drafts of the same material rather than distinct topics.

**Naming conventions.** Student copies use two different markers: a `class-` prefix and a `-class` suffix. One convention would make them easier to filter.

**Deprecation.** `derivatives-for-nonlin-alg-class.ipynb` imports `scipy.misc`, which was removed in SciPy 1.12. The updated `3a-derivatives-for-nonlin-alg.ipynb` uses `scipy.optimize` instead.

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
