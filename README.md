# Laplace Transform ODE Solver

A single self-contained HTML teaching app: enter a linear ODE with constant coefficients, first to
fourth order, with its initial conditions, and it walks the whole Laplace method, naming the rule at
every step, with the answer only at the end.

Live: https://sondaorm.github.io/laplace-ode-solver/

- Orders: first, second, third and fourth, each with the initial conditions it needs
  (y(0), y'(0), y''(0), y'''(0)).
- Forcings: none, step H(t), impulse d(t), exponential, sine, cosine, ramp.
- Steps: transform both sides, algebra for Y(s), factorisation and pole types, partial fractions
  (cubic and quartic denominators, repeated and complex roots), constants, inverse term by term,
  then the solution with two checks.
- Each answer is verified twice: the initial conditions are read back off the closed form, and the
  closed form is compared with an independent numerical (Runge-Kutta) solution of the same ODE.
- Presets: first order heating, damped oscillator, impulse, resonance, critical damping, three tanks
  in a chain (order 3), three identical tanks with a triple pole (order 3), two masses and two
  springs (order 4).
- Light and dark mode, remembered on the device. Solutions are paced: a new step unlocks after
  30 seconds, the first one immediately.
- Works offline: KaTeX and all fonts are embedded in the file.

Developed by SonDaoVT, PhD
