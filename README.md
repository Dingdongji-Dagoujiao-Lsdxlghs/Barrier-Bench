# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> **Status (`v0.8`, 687-Page / 122-Chapter Edition, Ongoing):** Research is actively ongoing. The **Astra = 100** unconditional self-contained 2D main anchor has jumped **`+0.0106068484`** to **`L_Q ≥ 2.2134773484`** (526 verified files, 3D unit-cube slice transfer **`≥ 3.21398969403616`**), backed by a brand-new 32-tangent / 24-direction full-plane spatial certificate double-verified across **`557,448,517,312`** (Pass 1) and **`1,114,894,794,752`** (Pass 2, 1.11 trillion) starting region pairs plus exact price-continuation angular verification (`horizon/retune.py`, 5,984 angular triples). Adds **10 new chapters** (Ch. 111–120, plus updated Ch. 121–122) covering the arbitrary opposite-side curve bound `L ≥ 2.351`, exact single-center method ceiling `< 2.2466746279` (297 off-grid rational marks), the two-branch spatial case-split (`43%`), ideal-$C$ dimension absorption, a norm-free grid-to-continuum convergence theorem, and spectral curvature branching (`O(ρ²)` loss). A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.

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
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ qualify. Results relying on external unformalized tables (such as Youcheng Wang's `2612.08927v1`) or restricted subclasses (interior-only, finite component counts, finite-grid tests, bounded interior odd-degree vertices) are tracked separately in Section 3.

### Logarithmic Difficulty Scale (`Astra = 100` Anchor)

$$\text{Score}(L) = 100 \times \frac{\ln\!\left(\frac{U - 2}{U - L}\right)}{\ln\!\left(\frac{U - 2}{U - 2.2134773484}\right)}$$

| Entry / Milestone | Type | Lower Bound $L_Q \ge$ | Barrier-Bench Score | Notes |
|---|---|---:|---:|---|
| Cauchy–Crofton (1964) | Unconditional (Human) | `2.0000000` | `0.0` | Baseline integral geometry |
| Dumitrescu–Jiang (2014) | Unconditional (Human) | `2.0170000` | `6.6` | Classical human refinement |
| Kiderlen (2026) | Unconditional (Human) | `2.0420000` | `16.7` | Preprint `2612.01083v2` |
| Astra `baseline` | Unconditional (AI) | `2.0864150` | `35.7` | Early self-contained projection stage |
| Choi (2026) | Unconditional (Human) | `2.1000000` | `41.9` | Preprint `2612.06455v1` |
| Astra `v0.1` (`facet`) | Unconditional (AI) | `2.1794341` | `81.1` | 282p / 43ch; 7.89B nodes locally verified |
| Astra `v0.3` (`beam`) | Unconditional (AI) | `2.1854052` | `84.3` | 401p / 63ch; 3.46B nodes locally verified |
| Astra `v0.4` (`frost`) | Unconditional (AI) | `2.2006712` | `92.7` | 506p / 86ch; 19.6B + 42.3B nodes audited |
| Astra `v0.5` / `v0.6` (`tilt`) | Unconditional (AI) | `2.2021241` | `93.5` | 597p / 106ch; symmetric angular derivative |
| Astra `v0.7` (`wing`) | Unconditional (AI) | `2.2028705` | `93.9` | 623p / 112ch; 48-arc skew-adapted profile |
| Astra `v0.8` base (`horizon`) | Unconditional (AI) | `2.2133151` | `99.9` | 32-tangent / 24-dir full-plane (`557.4B` + `1.115T` pairs) |
| **Astra `v0.8` (`continue-price`, Current Anchor)** | **Unconditional (AI)** | **`2.2134773484`** | **`100.0`** | **687p / 122ch; price-continuation + 5,984-coeff piecewise cubic angular upgrade (`continue-price` locally PASS; `+0.01061` over `v0.7`, scoring `106.45` on `v0.7` scale)** |
| *1st-Gen Single-Center Method Ceiling* | *Method Ceiling (Ch. 116)* | *`< 2.2466746279`* | *`120.0`* | *Exact rational 297 off-grid mark obstruction (caps proof method, not true $L_Q$)* |
| *Conditional Track (Wang + Astra)* | *Conditional (External Table)* | *`> 2.300457`* | *`156.2`* | *Depends on Wang's external contact table (`2612.08927v1`); excluded from main anchor* |
| Near-Term Milestone Target | Unconditional Target | `2.3500000` | `195.2` | Active research target |
| Milestone Target | Unconditional Target | `2.4000000` | `241.9` | Deep frontier |
| Milestone Target | Unconditional Target | `2.5000000` | `375.2` | Approaching Jones conjecture |
| Jones Upper Bound ($U$) | Conjectured Optimum | `2.6389584…` | `∞` | $\sqrt{2}+\sqrt{6}/2$ (exact optimum if conjecture holds) |

---

## 3. What's New in `v0.8` (`687 pages / 122 chapters`, 526 verified files)

Compared to `v0.7` (623p / 112ch, `L_Q ≥ 2.2028705`), **`v0.8`** delivers a major generational leap in the full-plane self-contained spatial certificate (**`+0.0106068484`**, almost **5×** the combined gain of `v0.4 → v0.7`), lifts the 3D unit-cube slice transfer bound to **`3.21398969403616`**, and adds **10 brand-new chapters** (Ch. 111–120, plus expanded Ch. 121–122):

1. **New Unconditional General Record `L_Q ≥ 2.2134773484` (Ch. 115 & Ch. 119, `horizon/` + `continue-price`)**
   - **32-Tangent / 24-Direction Full-Plane Spatial Table (Ch. 115):** Refines the full plane into **10,484 interior triangles** (`6,537` mesh vertices, `1,182` exterior unbounded vertices, `408` projection cuts — mesh topology independently verified via `horizon/tiling.py` and `horizon/layout.py`) and certifies $A = 2.216$ ($\kappa A \ge 2.2133150952$) via two independent exact integer C++ verifiers:
     - Pass 1 (`horizon/verify.cpp`): **`557,448,517,312`** starting region pairs, `failure = 0`, `limit = 0`;
     - Pass 2 (`horizon/audit.cpp`): recomputes all swapped order pairs & independent covariance interior bounds across **`1,114,894,794,752`** (1.115 trillion) starting region pairs, `failed = 0`.
   - **Zero-Recomputation Price Continuation (Ch. 119, `horizon/radius.cpp` + `horizon/retune.py`):** Shifts projection prices using `horizon/translate.txt` (34 exact constants computed from the frozen 355 MB spatial table) and re-verifies all **5,984** angular triples via piecewise-blended cubic upper bounds (both `direct` and `polarization` locally `PASS`, `min slack 4196 × 10⁻¹⁰`), raising $A = 2.216 \to 2.21616245$ and locking **`L_Q ≥ 2.2134773484`** (3D unit-cube slice transfer **`≥ 3.21398969403616`**).

2. **Exact Ceiling of the 1st-Gen Single-Center Method `< 2.2466746279` (Ch. 116, `ceiling.md` + `horizon/ceiling.py`, `tangent.py`, `tangent_check.py`)**
   - Constructs four explicit rational probability distributions passing all 408 projection hats and 32 width constraints—culminating in a **297-mark off-grid rational distribution** at $A = 2.2494$—proving via two independent exact-rational checkers (Bernstein quartics + interval subdivision, all 8 checks locally `PASS`) that **regardless of inner-product dimension** ($d \to \infty$), the single-center decoupled framework cannot surpass **`2.2466746279`** (caps the proof method, not true $L_Q$).

3. **Arbitrary Opposite-Side Curve Theorem `L ≥ 2.351` (Ch. 111, `arch.md` + `motion/arch.py`, `arch_review.py`)**
   - Proves that any interior barrier containing a continuous curve connecting two opposite sides of $Q$ (arbitrary tilt/offset) has length **$\ge 2.351$**, verified locally by both binary (`16,768` boxes) and ternary (`31,637` boxes) exact-integer partitioners (`PASS`).

4. **Finite-Grid Benchmarks, Dimension Ablations & Two-Branch Spatial Pricing (Ch. 112–114, `atlas/` + `horizon/matched`)**
   - Strictly separated from full-plane bounds: `783`-point dense grid (`5.022B` pairs, `2.2226537667`), `211`-point coarse grid (`364.7M` pairs, `2.2290463` across 16D/32D/64D showing `< 10⁻⁶` spread), and **Ch. 113's first spatial case-split** (`atlas/cases.py paired`, locally `PASS` across `2 × 91,179,008` pairs): splitting on whether near-center-tangent mass reaches `43%` pushes the original 16-tangent grid to `2.23330`.

5. **Three Structural Theorems Guiding Generation 2 (Ch. 117, 118, 120)**
   - **Ch. 117 (`freedom.md`):** Proves that when $C(x,y)$ is relaxed to an arbitrary symmetric position kernel, all inner-product vectors absorb directly into $C$ (explaining why 16D → 64D only yields `~10⁻⁵` approximation gains), and constructs a 2-mark example separating unconditional vs projection-conditioned pricing (`0` vs `1/4`).
   - **Ch. 118 (`spacing.md`):** Proves a **norm-free & dimension-free grid-to-continuum extension formula** ($U_X = \overline{U}_X + 2M(\overline{\beta}_X - \beta_X)$), establishing rigorous convergence of refined finite-grid dual optima to the full-plane optimum.
   - **Ch. 120 (`branches.md`):** Proves that partitioning feasible distributions solely along **upward-curving (non-convex) eigendirections** into cells of radius $\le \rho$ controls the per-branch pricing loss within **`O(ρ²)`**—providing the mathematical blueprint for multi-branch Generation-2 certificates beyond `< 2.2466746279`.

### Major Foundations Retained from `v0.1`–`v0.7`
- **Asymmetric skew-adapted 48-arc bound `2.2028705` & 1,000× tightened pairing-budget even-chord bound `> 1.347 × 10⁻⁷` (Ch. 109–110, locally PASS).**
- **Exact relative-boundary parity matching `L + M(X) ≥ 8/3`, continuous concentric 4-singularity `2.4105597633035` (`2.4633723510175` at $r=1/5$), pure-parity `= 2.0` Venetian-blinds impossibility, & fixed-$m$ 7× reduction (Ch. 105–108, locally PASS).**
- **Pure-analytic `8/3` zero-interior-singularity theorem & `19/8 = 2.375` 3-interior-singularity bound (`169.4M` nodes locally PASS, Ch. 102–103).**
- **Exact 3-component interior theorem `= 2.63895843…`, 4-side contact/rubber-band trilogy, universal `1/4` mist leakage, ordered-path & 20 moving corner windows refuting `2.362`, & native 3D $S^2 \times S^2$ unit-cube bound `> 3.002` (Ch. 84–101, 104, locally PASS).**

---

## 4. Downloads & Independent Verification

All `v0.8` release artifacts are attached under **Releases → `v0.8-astra-2.2134773484`**:

- `Square-Barrier-Monograph-687p-v0.8.pdf` (687 pages, 122 chapters, 27.5 MiB)
- `Square-Barrier-Sources-and-Verification-Kit-687p-v0.8.zip.partaa` – `.partan` (14 split parts, 13 × 45 MiB + 1 × 34 MiB = 619 MiB total)

### Reassemble & Verify Checksums
```bash
cat Square-Barrier-Sources-and-Verification-Kit-687p-v0.8.zip.part* \
  > Square-Barrier-Sources-and-Verification-Kit-687p-v0.8.zip

shasum -a 256 Square-Barrier-Monograph-687p-v0.8.pdf \
  Square-Barrier-Sources-and-Verification-Kit-687p-v0.8.zip
# Expected PDF SHA-256: 560b527e1998c7baf24e986597e24508dcf51dfc2492aba1fbfd28e36e1342d7
# Expected ZIP SHA-256: 5431ee59d90b60fc3de5d1b8650d44824d6fe13b9b8d910367c23165404c6b7d

unzip Square-Barrier-Sources-and-Verification-Kit-687p-v0.8.zip -d barrier_v08
cd barrier_v08
shasum -a 256 -c SHA256SUMS
```

### Run Key `v0.8` Verifiers (Python 3.11+ & C++20)
```bash
# 1. Ch. 115 angular 5,984-coeff check (2.2133150952) & Ch. 119 price continuation (2.2134773484)
python3 -IB reproduce.py horizon-angle
python3 -IB reproduce.py continue-price

# 2. Ch. 116 exact 1st-gen method ceiling < 2.2466746279 (4 distributions, 8 independent checks)
python3 -IB reproduce.py ceiling

# 3. Ch. 111 opposite-side curve >= 2.351, Ch. 112 limits, Ch. 113 43% spatial case-split
python3 -IB reproduce.py arch
python3 -IB reproduce.py limits
python3 -IB reproduce.py atlas

# 4. Full-plane Pass 1 (557.4B pairs) & Pass 2 (1.115T pairs) — multi-hour C++20 integer runs
python3 -IB -u reproduce.py horizon --jobs 4
python3 -IB -u reproduce.py horizon-audit --jobs 4
```

*(Local audit note: All **526/526** `SHA256SUMS` entries, `motion/arch.py`, `motion/arch_review.py`, `motion/limits.py`, `atlas/cases.py paired` [`2 × 91.18M` pairs with `-ftrapv`], `horizon/tiling.py`, `horizon/sector.py` [direct + polarization], all 8 `ceiling` checks [`cap`, `strong`, `bridge`, `interior`], and the full `continue-price` pipeline [`horizon/layout.py` reproducing `plane.layout` & `plane.raw` SHA-256 bit-for-bit + `horizon/radius.cpp` compiled with `-ftrapv` + `horizon/retune.py` certifying `2.2134773484`] ran and passed locally. The full-plane C++ sweeps `horizon/verify.cpp` [`557.4B` pairs] and `horizon/audit.cpp` [`1.115T` pairs] were source-audited, compiled cleanly with `-std=c++20 -O3 -ftrapv`, and cross-checked against shipped logs and regenerated binary table hashes.)*

---

## 5. Roadmap

- **Higher Full-Plane Table (`A = 2.220` / `2.223`):** Ongoing full-plane integer verification targeting **`2.2173+ → 2.220+`**.
- **Generation-2 Multi-Branch Global Certificate:** Implement Ch. 120 spectral curvature branching + asymmetric multi-center / ordered-path constraints to cross the single-center `< 2.2466746279` ceiling toward `2.25+ → 2.30+ → 2.35`.
- **Lean 4 Formalization (WIP):** Formalize the problem statement in `Spec.lean` and verify submitted proof terms via `#print axioms`.
