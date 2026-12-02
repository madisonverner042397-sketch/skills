---
name: "physics-simulation"
description: "Use when building interactive or visual physics simulations (pendulums, projectiles, orbits, particles, springs, collisions, fields) in JavaScript/Canvas/Three.js or Python, with correct integrators and units."
---

# Physics Simulation

Adapted from Awesome Grok Skills (MIT). For research-grade numerical modelling and validation, see the `physics-simulation-engine` skill.

## Setup
- Choose units up front (SI by default) and comment them on every constant. Scale to pixels only at render time.
- Separate **state** (positions, velocities), **forces/derivatives**, **integrator** and **renderer**.
- Use a **fixed timestep** for physics with an accumulator, decoupled from the render frame rate:
```js
let acc = 0; const dt = 1/240;
function frame(t) {
  acc += Math.min((t - last) / 1000, 0.25); last = t;
  while (acc >= dt) { step(dt); acc -= dt; }
  render(); requestAnimationFrame(frame);
}
```

## Integrators
- **Explicit Euler** — avoid except for demos; gains energy and blows up for orbits/springs.
- **Semi-implicit (symplectic) Euler** — update v then x. Cheap and stable; good default for games.
- **Velocity Verlet / leapfrog** — symplectic, 2nd order; best for orbits, springs, molecular dynamics.
- **RK4** — accurate for smooth non-conservative systems; not energy-conserving long term.
- Stiff systems (stiff springs, chemistry): smaller dt, implicit methods, or SciPy `solve_ivp(method="Radau"/"BDF")`.

## Domain notes
- **Pendulum** — integrate θ'' = −(g/L)·sin θ, not the small-angle approximation, unless requested.
- **Projectiles** — add drag F = −½ρC_dA|v|v when realism matters.
- **Orbits** — Newtonian gravity with softening ε to avoid singularities; verify with Kepler's third law.
- **Particles/collisions** — spatial hashing or a uniform grid for broad phase (O(n) instead of O(n²)); resolve with impulses and a restitution coefficient; Barnes–Hut for large n-body.
- **Springs/cloth** — Hooke's law plus damping; position-based dynamics for robustness.
- **Fields (E/M)** — superposition of point charges; Lorentz force F = q(E + v×B); use the Boris pusher for charged particles in B fields.
- **Heat/waves** — finite differences; respect the CFL/stability condition (e.g. α·dt/dx² ≤ ½ for the 1D heat equation).

## Validation
Always add at least one check: conserved quantity (energy, momentum, angular momentum) drift over time, comparison with an analytic solution (small-angle period 2π√(L/g), projectile range), or convergence as dt halves. Show the check to the user.

## Visualization
Canvas 2D for simple scenes; Three.js for 3D (InstancedMesh for many particles); matplotlib animation or Plotly in Python. Include play/pause/reset and sliders for key parameters when building interactive pages.

## Performance
Typed arrays for particle state, avoid per-frame allocations, spatial partitioning, Web Workers or GPU (WebGL/WebGPU compute) for very large systems. NumPy vectorization (or Numba) in Python.