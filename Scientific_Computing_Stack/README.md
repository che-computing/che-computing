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

## Key libraries

| Library | Used for |
|---------|----------|
| `numpy` | Arrays, linear algebra |
| `scipy.optimize` | Root finding (`fsolve`, `root`), curve fitting (`curve_fit`) |
| `scipy.integrate` | Quadrature (`quad`), ODE solvers (`solve_ivp`) |
| `scipy.interpolate` | Splines (`UnivariateSpline`) |
| `lmfit` | Parameter estimation with uncertainty |
| `matplotlib` | Plotting and animation |
