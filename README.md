# Laplace Transform ODE Solver

A single self-contained HTML teaching app: enter a first or second order linear ODE with constant
coefficients and its initial conditions, and it walks the whole Laplace method, naming the rule at
every step, with the answer only at the end.

Live: https://sondaorm.github.io/laplace-ode-solver/

- Forcings: none, step H(t), impulse d(t), exponential, sine, cosine, ramp.
- Steps: transform both sides, algebra for Y(s), factorisation and pole types, partial fractions,
  constants, inverse term by term, then the solution with two checks.
- Each answer is verified against an independent numerical (Runge-Kutta) solution of the same ODE.
- Works offline: KaTeX and all fonts are embedded in the file.

Developed by SonDaoVT, PhD
