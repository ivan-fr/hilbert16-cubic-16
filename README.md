# An Explicit Planar Cubic Polynomial Vector Field with 16 Certified Limit Cycles ($H(3) \ge 16$)

[![CI](https://github.com/ivan-fr/hilbert16-cubic-16/actions/workflows/ci.yml/badge.svg)](https://github.com/ivan-fr/hilbert16-cubic-16/actions/workflows/ci.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24903010.svg)](https://doi.org/10.5281/zenodo.24903010)

**Author:** Ivan Besevic (Independent Researcher — ORCID `0009-0004-4124-1465`)
**Zenodo Archive:** [10.5281/zenodo.24903011](https://doi.org/10.5281/zenodo.24903011) (Concept DOI: [10.5281/zenodo.24903010](https://doi.org/10.5281/zenodo.24903010))
**AI Research Collaboration:** Crediting **Google Gemini Neon** for algebraic discovery, continuation, and verification workflow assistance.

---

## Main Result

We exhibit a concrete, **exact dyadic-rational planar cubic polynomial vector field**
$$\dot{x} = P(x, y), \qquad \dot{y} = Q(x, y), \qquad \deg P = \deg Q = 3$$
supporting **16 strictly hyperbolic, minimal-period, pairwise-disjoint finite-amplitude limit cycles** in configuration
$$3 \supset (7 \cup 6) = 16,$$
establishing the explicit constructive lower bound
$$H(3) \ge 16$$
for the cubic Hilbert number in **Hilbert's 16th problem**, improving upon the standing 17-year-old asymptotic lower bound $H(3) \ge 13$ (Li–Liu–Yang, *JDE* 2009) by **+3 limit cycles**.

### Historical Progression of Lower Bounds for $H(3)$

| Year | Authors | Lower Bound $H(3)$ | Configuration | Nature of Proof |
|---:|---|---:|---|---|
| 1985 | J. Li & Q. Huang | $11$ | $3 \supset (4 \cup 4)$ / symmetric | Asymptotic ($\varepsilon \to 0$) |
| 2004 | P. Yu & M. Han | $12$ | $6 + 6$ / symmetric | Asymptotic ($\varepsilon \to 0$) |
| 2009 | C. Li, C. Liu & J. Yang (*JDE* 246) | $13$ | $1 \supset (6 \cup 6)$ ($Z_2$-equivariant) | Asymptotic ($\varepsilon \to 0$) |
| 2010 | J. Yang, M. Han, J. Li & P. Yu | $13$ | $13$ (near double homoclinic / centers) | Asymptotic ($\varepsilon \to 0$) |
| **2026** | **I. Besevic** *(with Google Gemini Neon)* | **$16$** | **$3 \supset (7 \cup 6)$ (asymmetric two-focus)** | **Explicit exact dyadic-rational finite-amplitude witness + interval certification** |

---

## All 16 Certified Limit Cycles (Section $y = 0$, Bounded Inside $r \le 2.3$)

Every one of the 16 cycles crosses the horizontal Poincaré section $y = 0$ transversally and stays strictly inside the bounded disk $x^2 + y^2 \le 2.3^2$:

| # | Cycle | Zone | $x_0$ ($y_0 = 0$) | Period $T$ | $\rho - 1$ (Floquet) | Stability | Winding $((+1,0), (-1,0))$ |
|---:|---|---|---:|---:|---:|---|:---:|
| 1 | `R1` | Focus $(+1, 0)$ | `+1.0002498846` | `6.2831884` | `+3.657e-33` | Unstable | `(+1, 0)` |
| 2 | `R2` | Focus $(+1, 0)$ | `+1.0004895511` | `6.2831971` | `-1.039e-32` | Stable | `(+1, 0)` |
| 3 | `R3` | Focus $(+1, 0)$ | `+1.0009582449` | `6.2832306` | `+1.427e-31` | Unstable | `(+1, 0)` |
| 4 | `R4` | Focus $(+1, 0)$ | `+1.0018729561` | `6.2833588` | `-7.933e-30` | Stable | `(+1, 0)` |
| 5 | `R5` | Focus $(+1, 0)$ | `+1.0036513365` | `6.2838493` | `+1.726e-27` | Unstable | `(+1, 0)` |
| 6 | `R6` | Focus $(+1, 0)$ | `+1.0069739216` | `6.2856404` | `-1.361e-24` | Stable | `(+1, 0)` |
| 7 | `R7` | Focus $(+1, 0)$ | `+1.0154550263` | `6.2957154` | `+3.333e-20` | Unstable | `(+1, 0)` |
| 8 | `L1` | Focus $(-1, 0)$ | `-0.9994501775` | `1.6761463` | `-6.214e-32` | Stable | `(0, +1)` |
| 9 | `L2` | Focus $(-1, 0)$ | `-0.9988000607` | `1.6761507` | `+2.325e-31` | Unstable | `(0, +1)` |
| 10 | `L3` | Focus $(-1, 0)$ | `-0.9973986682` | `1.6761715` | `-4.865e-30` | Stable | `(0, +1)` |
| 11 | `L4` | Focus $(-1, 0)$ | `-0.9943906036` | `1.6762673` | `+4.819e-28` | Unstable | `(0, +1)` |
| 12 | `L5` | Focus $(-1, 0)$ | `-0.9879673057` | `1.6767047` | `-2.217e-25` | Stable | `(0, +1)` |
| 13 | `L6` | Focus $(-1, 0)$ | `-0.9738708329` | `1.6787584` | `+6.277e-22` | Unstable | `(0, +1)` |
| 14 | `Outer1` | Outer ($r_{\max} \approx 1.75$) | `+1.1019806580` | `11.1965089` | `-4.634e-04` | Stable | `(+1, +1)` |
| 15 | `Outer2` | Outer ($r_{\max} \approx 1.91$) | `+1.1205987085` | `7.9686799` | `+1.120e-03` | Unstable | `(+1, +1)` |
| 16 | `Outer3` | Outer ($r_{\max} \approx 2.27$) | `+1.1656668302` | `6.2474745` | `-2.424e-02` | Stable | `(+1, +1)` |

### Exact Poincaré–Bendixson Stability Consistency
- **Right focus $(+1, 0)$** is strictly attracting ($\operatorname{tr} \approx -8.646 \times 10^{-34} < 0$, $\det = 1 > 0$), surrounded by alternating `R1(U) ⊂ R2(S) ⊂ R3(U) ⊂ R4(S) ⊂ R5(U) ⊂ R6(S) ⊂ R7(U)`.
- **Left focus $(-1, 0)$** is strictly repelling ($\operatorname{tr} \approx +4.974 \times 10^{-32} > 0$, $\det \approx 14.052 > 0$), surrounded by alternating `L1(S) ⊂ L2(U) ⊂ L3(S) ⊂ L4(U) ⊂ L5(S) ⊂ L6(U)`.
- **Separating saddle** at $(+0.456405, -0.162306)$ ($\operatorname{tr} > 0$, $\det < 0$) separates the two inner basins inside `Outer1`.
- **Outer annulus** (bounded by an attracting closed equator with $I_\infty \approx -2.716 < 0$) hosts `Outer1(S) ⊂ Outer2(U) ⊂ Outer3(S)`.

---

## Independent Verification Scope (Honest Audit Boundary)

Verification is split cleanly into two independent, reproducible layers:

1. **Pure-Kernel Lean 4.36.0 (`lean/`, audited strictly on `[propext, Classical.choice, Quot.sound]`)**:
   - Proves exact total degree $\deg P = \deg Q = 3$ (`cubic16_exact_degree_3`),
   - Proves exact equilibria $P(\pm 1, 0) = Q(\pm 1, 0) = 0$ (`cubic16_equilibria`),
   - Proves exact analytic partial derivatives `HasDerivAt` (`cubic16_hasDerivAt`),
   - Proves $(+1, 0)$ is strictly attracting (`cubic16_focus_plus_attracting`) and $(-1, 0)$ is strictly repelling (`cubic16_focus_minus_repelling`),
   - Proves the general-dimension Krawczyk–Banach existence, uniqueness, and nonsingularity theorem (`krawczyk_banach_existence_uniqueness_nonsingularity`).
   - *Note*: Lean does **not** execute the ODE interval integrator; the 16 concrete periodic orbits are certified by the standalone `mpmath.iv` verifier below.

2. **Standalone Read-Only Pure-Python `mpmath.iv` Interval Verifier (`verifier/verify_h3_16.py`)**:
   - Reads ONLY the exact rational coefficients of $P, Q$ and approximate starting seeds from `verifier/witness.json` (never trusting any reference Floquet/Krawczyk metadata),
   - Certifies every cycle via outward-rounded `mpmath.iv` Taylor–Lohner QR multi-shooting (`40`–`92` decimal digits), Krawczyk contraction $q < 1$, strict Liouville hyperbolicity ($1 \notin [\rho_{\mathrm{lo}}, \rho_{\mathrm{hi}}]$), minimal period, and strict pairwise disjointness across all $\binom{16}{2} = 120$ pairs.

### Run Locally
```bash
# Verify SHA-256 checksums
(cd verifier && sha256sum -c SHA256SUMS)

# Certify a single cycle (e.g., Outer3 takes a few seconds)
python3 verifier/verify_h3_16.py --cycle Outer3

# Certify all 16 cycles + all 120 pairwise disjointness checks
python3 verifier/verify_h3_16.py --workers 4
```

---

## Acknowledgments

This result was discovered and verified in collaboration with **Google Gemini Neon** (AI research assistant for symbolic algebraic elimination, continuation, and independent verification workflow engineering).

## License

MIT License — see [LICENSE](LICENSE).
