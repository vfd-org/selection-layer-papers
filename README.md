# selection-layer-papers

> *A paired-preprint reproducibility bundle for the dynamical / selection layer
> on the closure-response operator $C_\varphi = L_M + \varphi^{-2} I$ on the
> 600-cell. Paper A closes the conditional probability-current layer in the
> Schrödinger limit; Paper B extends the framework to adaptive substrates with
> co-evolving conductivity and a closure-derived Lyapunov selector.*

This repository ships **two preprints** as a single coherent release. They
share an operator with the [closure-kernel-papers][ck-bundle] release. Paper A
delivers two unconditional Schrödinger-limit theorems on the fixed substrate;
Paper B extends to the adaptive regime and delivers two further theorems on
that extended substrate.

| | paper | scope | reproduces |
|---|---|---|---|
| **A** | [transport-law][paper-a] — *Schrödinger-limit transport theorems* | $U(1)$ conservation with explicit antisymmetric current; photon-sector spectral witness on $V_{600}$. | `python3 verify_u1_conservation.py` (~5 s) <br> `python3 verify_photon_dispersion.py` (~2 s) |
| **B** | [adaptive-closure-transport][paper-b] — *adaptive transport + selection* | Closure-derived strongly-convex Lyapunov $V_f$ on the closed positive cone with linear-contraction subgradient flow; explicit $\twoI$ edge-space decomposition into 6 free orbits / 9 isotypic components. | `python3 verify_2I_edge_action.py` (~10 s) <br> `python3 verify_lyapunov_selection.py` (~3 min) |

[paper-a]: papers/transport-law/
[paper-b]: papers/adaptive-closure-transport/
[ck-bundle]: https://github.com/vfd-org/closure-kernel-papers

## Headline numbers (already in `repro/results_*.json` and re-derivable)

**Paper A — Schrödinger-limit transport theorems on $V_{600}$**

| quantity | value |
|---|---|
| Schrödinger-limit $U(1)$ Q-conservation drift over 200 steps | $\sim 3 \times 10^{-15}$ |
| analytic continuity-equation residual | $\sim 3 \times 10^{-16}$ (machine precision) |
| current antisymmetry violation | $0$ exactly |
| Laplacian zero-mode multiplicity / uniformity deviation | $1$ / $\lesssim 10^{-15}$ |
| trivial-sector projector $\|L \cdot P_0\|_F$ | $\lesssim 10^{-13}$ (operator zero) |
| trivial-sector evolution drift over 50 ticks | $\lesssim 10^{-13}$ |
| non-trivial mode $\omega = \lambda$ match | $\lesssim 10^{-12}$ |

**Paper B — Lyapunov selection + 2I edge-space decomposition on $V_{600}$**

| quantity | value |
|---|---|
| $V_{600} = \twoI$ (quaternion group) | true (200-sample group law check) |
| $|E_M|$ | 720 |
| 2I edge-action well-defined | true (all $g \in \twoI$) |
| 2I free action on $E_M$ | true (no edge fixed by non-identity) |
| Number of free 2I-orbits | $\boxed{6}$ |
| Edge isotypic dimensions (after complexification) | $\{6, 24, 24, 54, 54, 96, 96, 150, 216\}$ summing to $720$ |
| $V_f$ initial / final (closure-derived Lyapunov, 2000 steps at $\Delta t = 0.05$) | $\approx 9.80 \to 0.057$ |
| $\|\nabla V_f\|$ initial / final | $\approx 1.40 \to 6.2 \times 10^{-5}$ |
| Late-time linear-contraction rate per step | $\approx 3.5 \times 10^{-2}$ |

## What this bundle claims (and does not)

A **single dynamical layer** sits on top of the geometry-fixed
$V_{600}$ closure-response operator $C_\varphi = L_M + \varphi^{-2}I$
of the [closure-kernel-papers][ck-bundle] release. The load-bearing claims
are four theorems delivered across the two papers, listed in the headline
table above. Both papers compile to PDF cleanly and reproduce their
recorded numerical witnesses at machine precision.

Explicitly **not** claimed:
- No derivation of the photon as the trivial $\twoI$-sector — that is a
  conditional identification under the open $T_{\text{PH}}$ chain
  (Paper A, §6).
- No selection theorem for biological substrates — Paper B's selection
  hypothesis chains through six analytic conditions (timescale separation,
  Lyapunov potential existence for the application, hyperbolicity, global
  existence / forward-orbit precompactness, Łojasiewicz-Simon, Morse
  genericity), and only the closure-derived $V_{600}$ worked example
  discharges them.
- No verification that ARIA's `couple_tick` extracts a learning rule
  $G(\rho, j, W)$ in the row-by-row sense of Paper B's Remark `rem:aria`.
  ARIA is presented as a **candidate** active-regime substrate witness
  (the released `aria-chess` preprint in the
  [closure-kernel-papers][ck-bundle] bundle); the row-by-row dictionary
  remains an open item.
- No biological / chemical instantiation derivations — the application
  catalogue in Paper B (microtubule, phyllotaxis, neural plasticity, cell
  metabolism, DNA methylation) is explicitly **roadmap, not results**.
- No biological derivation of the 13-fold microtubule symmetry, gauge-field
  emergence, or heredity — all explicitly listed as open items.

See each paper's abstract / §1 / open-items list for the precise scoping.

## Repository layout

```
papers/transport-law/                     # Paper A — Schrödinger-limit transport theorems
├── README.md                              # paper claims, files, repro
├── paper/                                 # tex + built PDF
└── repro/
    ├── verify_u1_conservation.py          # Theorem U(1) explicit current
    ├── verify_photon_dispersion.py        # Theorem photon-sector spectral witness
    ├── results_u1_conservation.json       # canonical numerical outputs
    └── results_photon_dispersion.json

papers/adaptive-closure-transport/        # Paper B — adaptive transport + selection
├── README.md                              # paper claims, files, repro
├── paper/                                 # tex + built PDF
└── repro/
    ├── verify_2I_edge_action.py           # Theorem explicit 2I edge-space decomposition
    ├── verify_lyapunov_selection.py       # Theorem closure-derived Lyapunov
    ├── results_2I_edge_action.json        # canonical numerical outputs
    └── results_lyapunov_selection.json

LICENSE                                    # MIT
README.md                                  # this file
```

## Build the PDFs

Both PDFs are pre-built (`papers/*/paper/main.pdf`). To rebuild from source:

```sh
cd papers/transport-law/paper                && tectonic main.tex
cd papers/adaptive-closure-transport/paper   && tectonic main.tex
```

(The bibliography uses `natbib` with `plainnat` style.)

## Reproduce the headline numbers

```sh
# numpy + scipy required (no other dependencies)
pip install numpy scipy

# Paper A: ~7 s total, no randomness, no external data
cd papers/transport-law/repro && python3 verify_u1_conservation.py && python3 verify_photon_dispersion.py

# Paper B: ~3 min total, no randomness, no external data
cd papers/adaptive-closure-transport/repro && python3 verify_2I_edge_action.py && python3 verify_lyapunov_selection.py
```

Each script writes its `results_*.json` next to itself; checked-in copies are
the canonical reference outputs.

## Companion releases

This bundle is the **dynamical / selection layer** on top of the
geometry-fixed operator from the [closure-kernel-papers][ck-bundle]
release (Paper A there: operator witness; Paper B there: active-regime
substrate witness via 18 preregistered cortical correspondences and 6
drug/sleep EEG signatures). Read in the order:

1. [closure-kernel-papers][ck-bundle] — what the operator is and that it
   sits beneath two domain-disjoint empirical witnesses.
2. **selection-layer-papers** *(this bundle)* — what dynamics the operator
   carries and how a closure-derived Lyapunov selects an operating point
   on the adaptive extension.

## Status

Preprint, not peer-reviewed. May 2026.

Codex hostile-review verdict: **publication ready: yes** for both papers
(transport-law at round 3, adaptive-closure-transport at round 5).
Round-by-round review notes are checked in to the parent repository under
`docs/reviews/`.

## License

MIT — see [LICENSE](LICENSE).

## Citation

Each paper's bibliography is inlined as `\bibitem` entries inside its
`paper/main.tex`. Refer to those entries when citing.
