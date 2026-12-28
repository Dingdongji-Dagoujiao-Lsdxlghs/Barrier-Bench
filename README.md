# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> **Status (`v0.5`, Ongoing):** Research is actively ongoing. The **Astra = 100** unconditional self-contained anchor has been updated to **`L_Q ≥ 2.2021241`** (549-page / 95-chapter monograph + 371-file exact rational/integer verification kit). A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.

---

## 1. Why Barrier-Bench?

Standard AI benchmarks saturate quickly and suffer from training-data contamination. **Barrier-Bench** anchors AI evaluation on a clean, uncontaminated, century-old open problem in geometry:

> **The Unit-Square Opaque Set (Barrier) Problem:**  
> What is the infimum $L_Q = \inf \mathcal{H}^1(B)$ of the 1-dimensional Hausdorff measure (total length) of an **unrestricted** planar set $B \subset \mathbb{R}^2$ (arbitrary fragments, arbitrary orientations, allowed to extend outside the square) that intersects every straight line meeting the unit square $Q = [-1/2, 1/2]^2$?

- **Classical trivial lower bound (Cauchy–Crofton, 1964):** $L_Q \ge 2.0000000$
- **Best known upper bound (Jones, 1964, 4-segment construction):**  
  $$U = \sqrt{2} + \frac{\sqrt{6}}{2} \approx 2.63895843$$
- **Zero-contamination, continuously gradable, machine-verifiable:** Every improvement in the unconditional lower bound $L$ requires genuinely new geometric, analytic, or computational-duality mathematics—and every certificate must pass strict exact-arithmetic verification.

---

## 2. Main Leaderboard Rules & Scoring Scale

**Unconditional Main Leaderboard Rule:**  
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ qualify. Results relying on external unformalized tables (such as Youcheng Wang's `2612.08927v1`) or restricted subclasses (interior-only, connected, finite paths) are tracked separately.

### Logarithmic Difficulty Scale (`Astra = 100` Anchor)

Because approaching $U = \sqrt{2} + \frac{\sqrt{6}}{2} \approx 2.63895843$ grows progressively harder, Barrier-Bench scores any verified unconditional lower bound $L \in [2, U)$ via the log-gap ratio anchored to **Astra's latest self-contained unconditional ceiling** ($L_{\text{ref}} = 2.2021241 \equiv 100.0$):

$$\text{Score}(L) = 100 \times \frac{\ln\!\left(\frac{U - 2}{U - L}\right)}{\ln\!\left(\frac{U - 2}{U - 2.2021241}\right)}$$

| Entry / Milestone | Type | Lower Bound $L_Q \ge$ | Barrier-Bench Score | Notes |
|---|---|---:|---:|---|
| Cauchy–Crofton (1964) | Unconditional (Human) | `2.0000000` | `0.0` | Baseline integral geometry |
| Dumitrescu–Jiang (2014) | Unconditional (Human) | `2.0170000` | `7.1` | Classical human refinement |
| Kiderlen (2026) | Unconditional (Human) | `2.0420000` | `17.9` | Preprint `2612.01083v2` |
| Astra `baseline` | Unconditional (AI) | `2.0864150` | `38.2` | Early self-contained stage |
| Choi (2026) | Unconditional (Human) | `2.1000000` | `44.8` | Preprint `2612.06455v1` |
| Astra `v0.1` (`facet`) | Unconditional (AI) | `2.1794341` | `86.7` | 282p / 43ch; 7.89B nodes locally verified |
| Astra `v0.3` (`beam`) | Unconditional (AI) | `2.1854052` | `90.1` | 401p / 63ch; 3.46B nodes locally verified |
| Astra `v0.4` (`frost`) | Unconditional (AI) | `2.2006712` | `99.1` | 506p / 86ch; 19.6B + 42.3B nodes audited |
| **Astra `v0.5` (`tilt`, Current Anchor)** | **Unconditional (AI)** | **`2.2021241`** | **`100.0`** | **549p / 95ch; coupled angular derivative (`lens/tilt.py` direct + polar locally PASS) on `frost` spatial table** |
| *Conditional Track (Wang + Astra)* | *Conditional (External Table)* | *`> 2.300457`* | *`167.1`* | *Depends on Wang's external contact table (`2612.08927v1`); excluded from main anchor* |
| Near-Term Milestone Target | Unconditional Target | `2.3500000` | `208.7` | Active research target |
| Milestone Target | Unconditional Target | `2.4000000` | `258.6` | Deep frontier |
| Milestone Target | Unconditional Target | `2.5000000` | `401.2` | Approaching Jones conjecture |
| Jones Upper Bound ($U$) | Conjectured Optimum | `2.6389584…` | `∞` | $\sqrt{2}+\sqrt{6}/2$ (exact optimum if conjecture holds) |

---

## 3. What's New in `v0.5` (`549 pages / 95 chapters`)

Compared to `v0.4` (506p / 86ch, `L_Q ≥ 2.2006712`), **`v0.5`** adds **9 major new chapters** (Ch. 84–92) and raises the self-contained unconditional general lower bound to **`2.2021241`**:

1. **New Unconditional General Lower Bound `L_Q ≥ 2.2021241` (Ch. 89, `tilt.md` + `lens/tilt.py`)**
   - Recovers the previously discarded angular-derivative energy $p g^{-1} Z_\theta^2$ on the projective sphere via $\theta$-integration by parts with a $\pi/2$-periodic piecewise-linear test function $G(\theta)$.
   - Reuses the exact `frost` full-plane spatial table (`0.00313` shift bound) while verifying all **816 cubic symmetric coefficients** via **two independent exact-rational algorithms** (`direct` antiderivative expansion and `polar` polarization, both passing locally with min slack `5.01299e-5 > 0`, net lower bound `70425603/21252100000 ≈ 0.00331382 > 0.00313`).
2. **Exact Four-Side Contact Rigidity & Rubber-Band Corridor Width Trilogy (Ch. 90–92, `press.md`, `arms.md`, `passage.md`, `motion/press.py`)**
   - **Four-Side Contact Theorem (Ch. 90):** Any compact connected set $C$ whose convex hull $K$ projects onto $[-1/2, 1/2]$ on both axes satisfies $\mathcal{H}^1(C) + \sum_{\alpha=1}^4 \operatorname{dist}(q_\alpha, K) \ge U = \sqrt{2}+\frac{\sqrt{6}}{2}$ (proved via 32 directions, 464 non-trivial diagonals, and 143 exact-integer force-balance schemes verified by two independent recursive searches of `10,192` and `285,943` nodes—both locally PASS). Yields the general exterior-aware corollary $L + L_{\rm out} \ge U$.
   - **Exact Equality Classification (Ch. 91):** Characterizes the 1-parameter branch-trimming family achieving equality for the 4-side functional, and proves that full straight-line opacity uniquely forces the **4-segment Jones construction** (up to $D_4$ symmetry).
   - **Rubber-Band Corridor Width & Forced Turning Angle (Ch. 92):** Proves exact duality $D_x = \max \sum_j 2\rho_j$ between minimum horizontal bridging length and maximum total width of pairwise-disjoint vertical crossing corridors in $Q \setminus B$, giving:
     $$\sum_j 2\rho_j \ge \frac{(U - L - L_{\rm out})_+}{2}$$
     (e.g., any interior finite-segment barrier of length `2.40` must leave disjoint opposite-side crossing corridors of total width **`≥ 0.119479`**), plus a fragmentation-independent total turning-angle lower bound $\sum_j \operatorname{turn}(\Gamma_j) \ge (U - L)_+ \arctan(1/\sqrt{2})$.
3. **Ordered-Path Minimax Duality & Five-Sphere-Immune `2.362` Neighborhood Exclusion (Ch. 87–88, `ordered.md`, `crossing.md`, `motion/crossing.py`)**
   - Allows every real intersection to dynamically switch groups depending on the viewing line and proves via minimax separation that every real barrier induces two fixed path distributions $(\nu_A, \nu_C)$ satisfying $|\pi_A \wedge \pi_C| + 2\sqrt{\lambda(1-\lambda)q} \ge 1$.
   - Exhibits a `2.362` primal distribution passing all 272 projection tests, full-width margins, old window check (`J > 1.09732`), and **five spherical cubic checks** (centered `l=2` + four shifted `l=3.4` spheres, all margins `> 0.16177`), yet strictly refuted by exact-rational $193\times 193$ ordered-path DP (`U < 0.94888`, `V < 0.94894`)—and remaining strictly `< 0.994` across an entire **`±0.002` position & tangent perturbation neighborhood** (`motion/crossing.py` locally PASS).
4. **Diffuse Excess Tripled to `> 0.03` (Ch. 84–86, `pencil.md`, `taper.md`, `offaxis.md`, `motion/soft.py`)**
   - Combines spherical logarithmic Green's-kernel bounds, smooth radial tapering $F(z) = \min\{1, (2/(1+|z|^2/R^2))^{3/2}\}$, and optimal tangent-distance centering to reduce the global contradiction to 8 exact-rational quadratics (`motion/soft.py` locally PASS, min `0.0024774 > 0.0024`), lifting the diffuse excess lower bound from `> 0.01` to **`> 0.03`**.

### Additional Key Highlights Retained from Earlier Releases
- **Arbitrary-fragment zero-excess exact rigidity (Ch. 45, 70–76):** Edge direction $= 3$, diagonal direction $= U = 2.638958\ldots$ with unique 4-segment weak limit; optimal linear far-fragment cutoff `3200ε`; stability exponent tightened from $n^{4302}$ to $n^3$.
- **Exact 6-endpoint (3-path) interior theorem (Ch. 57):** $= U$ (25,828 leaves locally verified); arbitrary-position 6-endpoint $\ge 2.45$ (403,938 leaves locally verified).
- **Optimal meridian Sturm–Liouville constant (Ch. 67):** `1.5109482927 < λ* < 1.5109482928` via Darboux transformation (`lens/well.py` locally PASS).
- **Standalone 1-Page Lemma (`v0.4` asset):** *Two-Point Projection Variance Formula* (Gauss–Legendre $\pm 1/\sqrt{3}$ exact variance identity, Ch. 79).
- **3D Unit Cube Transfer (Ch. 93):** $\frac{1253}{1250}\delta$ transfer yielding $A_{\text{cube}} \ge 3.20115$ from planar improvements.

---

## 4. Downloads & Independent Verification

All release artifacts are attached under **Releases → `v0.5-astra-2.2021241`**:

- `Square-Barrier-Monograph-549p-v0.5.pdf` (549 pages, 95 chapters, 22 MB)
- `Square-Barrier-Sources-and-Verification-Kit-549p-v0.5.zip.partaa` (45 MB)
- `Square-Barrier-Sources-and-Verification-Kit-549p-v0.5.zip.partab` (45 MB)
- `Square-Barrier-Sources-and-Verification-Kit-549p-v0.5.zip.partac` (15 MB)

### Reassemble & Verify Checksums
```bash
cat Square-Barrier-Sources-and-Verification-Kit-549p-v0.5.zip.part* \
  > Square-Barrier-Sources-and-Verification-Kit-549p-v0.5.zip

shasum -a 256 Square-Barrier-Monograph-549p-v0.5.pdf \
  Square-Barrier-Sources-and-Verification-Kit-549p-v0.5.zip
# Expected PDF SHA-256: 2726964f5c7d51c675ad1e237fe8114fcd45da2c0df51264f9eab19d60c03947
# Expected ZIP SHA-256: 62f3bc923cfe944fa5437724862ac16733e06c59356b9f1c1da90d21fcc4a1bc

unzip Square-Barrier-Sources-and-Verification-Kit-549p-v0.5.zip -d barrier_v05
cd barrier_v05
shasum -a 256 -c SHA256SUMS
```

### Run Key `v0.5` Verifiers (Python 3.11+ recommended; C++20 for full-plane `frost` tables)
```bash
# 1. Coupled angular derivative bound (L_Q >= 2.2021241, both independent methods)
python3 -B -E -s -u lens/tilt.py lens/plume.json direct
python3 -B -E -s -u lens/tilt.py lens/plume.json polar

# 2. Four-side contact / Jones rigidity / corridor width (143 force schemes, 2 independent searches)
python3 -B -E -s -u motion/press.py

# 3. Ordered-path 193x193 DP + 5-sphere checks on 2.362 candidate & +/-0.002 neighborhood
python3 -B -E -s -u motion/crossing.py

# 4. Diffuse excess > 0.03 (4096 radial cells + 8 exact-rational quadratics)
python3 -B -E -s -u motion/soft.py
```

*(Note on local audit scope: All 371 `SHA256SUMS` entries, `lens/tilt.py` [direct + polar], `motion/press.py`, `motion/crossing.py`, `motion/soft.py`, `lens/well.py`, and the coarse/fine `frost` linear + 816-cubic SOS checks passed locally. The underlying full-plane C++ integer sweeps `lens/panel.cpp` [19.64B nodes] and `lens/strip.cpp` [42.34B nodes] shared with `v0.4` were source-audited, compiled cleanly with `-std=c++20 -O3 -ftrapv`, and checked against shipped logs `logs/frost.txt` / `logs/frost2.txt`; earlier `v0.1`/`v0.3` full-plane sweeps totaling 11.35B nodes were run to bit-for-bit completion locally.)*

---

## 5. Roadmap

- **Push Unconditional Main Bound:** Dualize multi-sphere + ordered-path + corridor constraints to push self-contained $L_Q$ toward `2.25+ → 2.30+ → 2.35`.
- **Lean 4 Formalization (WIP):** Formalize the problem statement in `Spec.lean` and check submitted proof terms with `#print axioms` to eliminate all human/code-audit trust assumptions.
