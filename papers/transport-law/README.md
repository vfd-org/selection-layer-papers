# Paper A — Transport Laws and Conservation Currents in Closure Dynamics

> *From the closure functional $\Fcal[\psi]$ to a Schrödinger-limit $U(1)$
> current, the photon-sector spectral witness on $V_{600}$, and proposed
> Fick / Nernst-Planck targets for ARIA active substrates.*

This is the **Schrödinger-limit transport theorems** paper of the paired
release. It collects the conditional probability-current layer of the VFD
closure programme on the 600-cell, and delivers two unconditional theorems
in the Schrödinger-limit regime.

## What this paper claims

Two **substrate-level theorems** in the Schrödinger limit on $V_{600}$:

- **Theorem `thm:u1-explicit`** — for the Schrödinger-limit evolution
  $i\dot\psi = H\psi$ with $H$ any real-symmetric *nearest-neighbour-supported*
  operator on $\R^{V_{600}}$ (the graph Laplacian $L = D - A$ is the canonical
  example), the explicit edge current
  $j_{v\to w} := -2\,\mathrm{Im}(\overline{\psi_v}\,H_{vw}\,\psi_w)$
  satisfies the discrete continuity equation pointwise, is antisymmetric,
  and yields exact $U(1)$ total-probability conservation.
- **Theorem `thm:photon-sector`** — the $\lambda = 0$ eigenspace of
  $L_{V_{600}}$ is one-dimensional, lies in the trivial $\twoI$-isotypic
  sector, and verifies the substrate-side zero-mode facts used by the
  massless ($m = 0$) specialisation of the dispersion ansatz; non-trivial
  eigenmodes oscillate at $\omega = \lambda$ exactly.

Both theorems are independently reproducible from canonical numerical
scripts in `repro/` (machine precision; wallclock seconds on a laptop;
no fitted parameters).

## What this paper does **not** claim

- No derivation of the photon as the trivial $\twoI$-sector — the photon
  identification is conditional on the open $T_{\text{PH}}$ chain of the
  internal cascade alpha-chain note, with the $T_{\text{PH}\,2}$
  "needs polish" caveat reproduced explicitly.
- No closure of the discrete continuity equation for the full *Langevin*
  closure dynamics — only the Schrödinger-limit case is unconditional.
- No derivation of relativistic dispersion — the $\omega^2 = c^2 k^2 + m^2$
  identification is a heuristic / hypothesis, not a theorem.
- No theorem-level pinning of fractional SU(5) charges to $\twoI$-isotypic
  sectors.
- No derivation of the 13-fold microtubule symmetry — the microtubule
  application is an ARIA-class hypothesis, not a first-principles
  combinatorial uniqueness theorem.
- No verification of ARIA `couple_tick` traces against the proposed
  Fick / Nernst-Planck / cascade-pressure-balance objectives — those
  remain part of open item (4).

## Files

```
paper/
├── main.tex               # paper source (~610 lines)
├── main.pdf               # built PDF (~218 KB)

repro/
├── verify_u1_conservation.py     # Theorem U(1) explicit current witness
├── verify_photon_dispersion.py   # Theorem photon-sector spectral witness
├── results_u1_conservation.json  # canonical numerical outputs
└── results_photon_dispersion.json
```

## Build the PDF

```sh
cd paper && tectonic main.tex
```

## Reproduce the headline numbers

```sh
pip install numpy scipy
cd repro
python3 verify_u1_conservation.py     # ~5 s
python3 verify_photon_dispersion.py   # ~2 s
```

Both scripts write their `results_*.json` next to themselves and exit 0
on success.

## Status

Preprint, not peer-reviewed. May 2026.

Codex hostile-review verdict: **publication ready: yes** at round 3.
