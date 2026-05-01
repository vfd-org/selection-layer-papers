# Paper B — Adaptive Closure Transport

> *From fixed response kernels to learned substrate selection. Extends
> the Schrödinger-limit transport-law framework to a 4-tuple
> $(M, L_M, W, R_{\mathrm{hom}})$ in which the substrate co-evolves with
> the field, and delivers two unconditional theorems on the
> cascade-compatible $V_{600}$ substrate.*

This is the **adaptive transport + selection** paper of the paired
release. It introduces the 4-tuple, the passive / active dichotomy, and
a conditional selection hypothesis on the reduced slow-manifold
$W$-flow. Two new theorems on $V_{600}$ are unconditional.

## What this paper claims

Two **substrate-level theorems** on the cascade-compatible $V_{600}$
substrate:

- **Theorem `thm:edge-decomp`** — identifying $V_{600}$ with the binary
  icosahedral group $\twoI$ via the standard quaternion embedding, the
  lifted left-action on the $720$-edge space decomposes into exactly
  $\boxed{6}$ free $\twoI$-orbits, hence (after complexification) into
  $9$ isotypic components with explicit $\C$-dimensions
  $\{6, 24, 24, 54, 54, 96, 96, 150, 216\}$ summing to $720$.
- **Theorem `thm:lyapunov-closure`** — on the closed positive cone
  $\Omega = \R^{E_M}_{\geq 0}$, the explicit
  $V_f(W) = \tfrac{1}{2}\langle f, (L_W + \varphi^{-2} I)^{-1} f\rangle
  + \tfrac{1}{2}\lambda\|W - W_0\|^2$ is strongly convex
  (Hessian $\succeq \lambda I$), coercive, and induces a globally
  convergent subgradient flow $\dot W \in -\partial(V_f + I_\Omega)(W)$
  with linear contraction $\|W(t) - W^*\| \leq e^{-\lambda t}\|W(0) - W^*\|$
  (Brézis 1973). On the open interior $\Omega^\circ$ the flow is the
  unconstrained gradient flow $\dot W = -\nabla V_f(W)$; strong convexity
  gives the Polyak-Łojasiewicz inequality with exponent $\theta = 1/2$.

Both theorems are independently reproducible from canonical numerical
scripts in `repro/` (machine precision; wallclock seconds to ~3 minutes
on a laptop; no fitted parameters).

The paper additionally states a **conditional selection hypothesis**
(`hyp:selection`) on the reduced slow-manifold $W$-flow under six
explicitly catalogued analytic conditions (timescale separation,
Lyapunov existence in the application, hyperbolicity, global existence /
forward-orbit precompactness, Łojasiewicz-Simon, Morse genericity), and
a cascade-equivariant version (`hyp:cascade-selection`) under
$\twoI$-equivariance of the learning rule, fast subsystem, and Lyapunov
potential. Only the closure-derived $V_{600}$ worked example discharges
the analytic stack in this paper.

## What this paper does **not** claim

- No selection theorem for biological substrates — the hypothesis chains
  through six analytic conditions, and only the worked example
  discharges them all.
- No verification that ARIA's `couple_tick` extracts a learning rule
  $G(\rho, j, W)$ in the row-by-row sense of Remark `rem:aria` — ARIA
  is presented as a *candidate active-regime substrate witness* (the
  released `aria-chess` preprint), not as a row-by-row verified
  realisation of the framework.
- No derivation of biological / chemical learning rules — the
  application catalogue (microtubule, phyllotaxis, neural plasticity,
  cell metabolism, DNA methylation) is explicitly **roadmap, not
  results**.
- No derivation of heredity / replication, no measurement / observer
  content, no claim about subjective experience.
- No convergence of the **full** coupled system beyond the worked
  example — only the reduced slow-manifold $W$-flow is treated.
- No row-by-row identification of the $\twoI$ edge-space $6$-orbit /
  $9$-isotypic decomposition with the vertex-space $94 + 26$ split of
  P2 §6.

## Files

```
paper/
├── main.tex               # paper source (~780 lines)
├── main.pdf               # built PDF (~227 KB)

repro/
├── verify_2I_edge_action.py        # Theorem edge-space decomposition witness
├── verify_lyapunov_selection.py    # Theorem closure-derived Lyapunov witness
├── results_2I_edge_action.json     # canonical numerical outputs
└── results_lyapunov_selection.json
```

## Build the PDF

```sh
cd paper && tectonic main.tex
```

## Reproduce the headline numbers

```sh
pip install numpy scipy
cd repro
python3 verify_2I_edge_action.py        # ~10 s
python3 verify_lyapunov_selection.py    # ~3 min
```

Both scripts write their `results_*.json` next to themselves and exit 0
on success.

## Status

Preprint, not peer-reviewed. May 2026.

Codex hostile-review verdict: **publication ready: yes** at round 5.
