# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> **Status (`v0.7`, 623-Page / 112-Chapter Edition, Ongoing):** Research is actively ongoing. The **Astra = 100** unconditional self-contained 2D main anchor has been updated to **`L_Q ≥ 2.2028705`** (409 verified files, 3D unit-cube slice transfer **`≥ 3.2033573892`**), adding **6 new chapters** (Ch. 105–110) covering asymmetric material-adapted angular derivatives (`wing`), exact relative-boundary parity matching (`L + M(X) ≥ 8/3`), continuous concentric 4-interior-singularity integer bounds (`2.4105597633035` / `2.4633723510175`), Falconer Venetian-blinds pure-parity impossibility (`= 2.0`), fixed-$m$ 7× boundary reduction, and a 1,000× tightened pairing-budget even-chord bound (`> 1.347 × 10⁻⁷`). A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.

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
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ qualify. Results relying on external unformalized tables (such as Youcheng Wang's `2612.08927v1`) or restricted subclasses (interior-only, finite component counts, bounded interior odd-degree vertices) are tracked separately in Section 3.

### Logarithmic Difficulty Scale (`Astra = 100` Anchor)

$$\text{Score}(L) = 100 \times \frac{\ln\!\left(\frac{U - 2}{U - L}\right)}{\ln\!\left(\frac{U - 2}{U - 2.2028705}\right)}$$

| Entry / Milestone | Type | Lower Bound $L_Q \ge$ | Barrier-Bench Score | Notes |
|---|---|---:|---:|---|
| Cauchy–Crofton (1964) | Unconditional (Human) | `2.0000000` | `0.0` | Baseline integral geometry |
| Dumitrescu–Jiang (2014) | Unconditional (Human) | `2.0170000` | `7.1` | Classical human refinement |
| Kiderlen (2026) | Unconditional (Human) | `2.0420000` | `17.8` | Preprint `2612.01083v2` |
| Astra `baseline` | Unconditional (AI) | `2.0864150` | `38.0` | Early self-contained stage |
| Choi (2026) | Unconditional (Human) | `2.1000000` | `44.6` | Preprint `2612.06455v1` |
| Astra `v0.1` (`facet`) | Unconditional (AI) | `2.1794341` | `86.3` | 282p / 43ch; 7.89B nodes locally verified |
| Astra `v0.3` (`beam`) | Unconditional (AI) | `2.1854052` | `89.7` | 401p / 63ch; 3.46B nodes locally verified |
| Astra `v0.4` (`frost`) | Unconditional (AI) | `2.2006712` | `98.7` | 506p / 86ch; 19.6B + 42.3B nodes audited |
| Astra `v0.5` / `v0.6` (`tilt`) | Unconditional (AI) | `2.2021241` | `99.6` | 597p / 106ch; symmetric angular derivative |
| **Astra `v0.7` (`wing`, Current Anchor)** | **Unconditional (AI)** | **`2.2028705`** | **`100.0`** | **623p / 112ch; asymmetric skew-adapted 48-arc estimate (`lens/wing.py` direct + polar locally PASS) on `frost` spatial table** |
| *Conditional Track (Wang + Astra)* | *Conditional (External Table)* | *`> 2.300457`* | *`166.3`* | *Depends on Wang's external contact table (`2612.08927v1`); excluded from main anchor* |
| Near-Term Milestone Target | Unconditional Target | `2.3500000` | `207.7` | Active research target |
| Milestone Target | Unconditional Target | `2.4000000` | `257.5` | Deep frontier |
| Milestone Target | Unconditional Target | `2.5000000` | `399.4` | Approaching Jones conjecture |
| Jones Upper Bound ($U$) | Conjectured Optimum | `2.6389584…` | `∞` | $\sqrt{2}+\sqrt{6}/2$ (exact optimum if conjecture holds) |

---

## 3. What's New in `v0.7` (`623 pages / 112 chapters`, 409 verified files)

Compared to `v0.6` (597p / 106ch, `L_Q ≥ 2.2021241`), **`v0.7`** raises the self-contained unconditional general lower bound to **`2.2028705`**, lifts the 3D unit-cube transfer bound to **`3.2033573892`**, and adds **6 new chapters** (Ch. 105–110):

1. **New Unconditional General Record `L_Q ≥ 2.2028705` (Ch. 109, `wing.md` + `lens/wing.py`)**
   - Breaks the $90^\circ$ symmetry of Ch. 89 (`tilt`) by orienting the barrier so both the horizontal-vs-vertical projection difference $R(z)$ and diagonal projection difference $S(z)$ are non-negative, then optimizing an asymmetric 48-arc $\pi$-periodic test profile $G(\theta)$ with 35 weighted SOS squares.
   - Reuses the exact `frost` full-plane spatial table (`0.00313` shift bound) with **zero full-plane recomputation**, achieving net margin `0.00350448 > 0.00313 + 120 × 0.000003` (tolerating total leak area `D ≤ 3 × 10⁻⁶`).
   - All **816 cubic symmetric coefficients** locally verified via both `direct` and `polar` exact-rational algorithms (`min slack 4.9148e-7 > 0`, `PASS`).
   - Automatically raises the 3D unit-cube slice transfer bound (Ch. 96) to **$\mathcal{H}^2(B) \ge 3.2033573892$**.

2. **Exact Relative-Boundary Parity Matching & Center Zero-Cost Grounding (Ch. 105, `paircost.md`)**
   - Proves in one line via multiset addition $B \cup M$ (plus an explicit diagram illustrating why physical symmetric difference can open leaks) that for **any** finite-segment barrier with arbitrary non-boundary odd-degree vertices $X$ and minimum boundary-relative matching length $M(X)$:
     $$L + M(X) \ge \frac{8}{3}.$$
   - Introduces the exact pairwise triangle-parity pseudometric $c(p,q) = \int |b_T(p) - b_T(q)|\,d\kappa(T)$, proving that both $\partial Q$ **and the square center $o$** form a single zero-cost equivalence class (`c(o, ∂Q) = 0`), with $O(X) \le C(X) \le 3 M(X)$.

3. **Continuous Concentric 4-Interior-Singularity Integer Bound `2.4105597633035` (Ch. 106, `hubs.md` + `motion/hubs.py`)**
   - Releases all 3 triangle vertices across edge grids with shared boundary coloring probabilities and certifies via **25,171 exact integer triangle weights** (`motion/hubs.py` locally `PASS`) that for all $0 < r < 1/2$ with 4 interior odd vertices at $\{r, 1-r\}^2$ (arbitrary boundary odd vertices, segments allowed outside $Q$):
     - Uniform across all $r \in (0, 1/2)$: **`L ≥ 2.4105597633035`** (rescuing the old `2.308496` family by `+0.102+`)
     - At $r = 1/5$ (2,382 integer weights): **`L ≥ 2.4633723510175`** (`+0.155` over the old single-family bound!)
     - Extends to asymmetric perturbations & extra singularities via $L + m \ge 2.4105597633035$.

4. **Complete Positive/Negative Closure on Pure Parity & Pairing-Budget Bounds (Ch. 107–108, 110)**
   - **Pure-Parity Impossibility (Ch. 107, `sundial.md`):** Using Falconer's Venetian-blinds directional-projection construction + randomized half-retention, proves that without a length/pairing budget, finite interior odd-point lists drive even-chord width $< \varepsilon$ in every direction simultaneously — so pure unconstrained parity has exact infimum **`2.0`**.
   - **Finite Parity Counterexamples & Fixed-$m$ Positive Bound (Ch. 108, `colored.md` + `motion/colored.py`):** Reproduces the `2.33` plateau at 10 points (`2.3328990070`) and breaks it at 74 points (`2.2706333075`, locally `PASS`); proves conversely that for any **fixed** $m$ interior points and arbitrarily complex measurable boundary coloring, a 7× reference-point reduction to $\le m$ jumps per edge guarantees an explicit positive even-chord bound.
   - **Pairing-Budgeted Even-Chord Bound `1.347 × 10⁻⁷` (Ch. 110, `turntable.md`):** Rotates all 28 directions of $\mathcal{A}$ simultaneously (pairwise angular spacing $> 1/1000$) to prove $\sqrt{M_0} + \sqrt{E_\lambda / 2} \ge \sqrt{2.2028705}$, lifting the $M_0 \le 2.2021$ even-chord lower bound **1,000×** to **`> 1.347 × 10⁻⁷`** (verified in exact rationals across 6 tiers in `lens/wing.py`), and strengthening `L ≥ 2.2028705` to sequences whose average leak area $D \to 0$ (no uniform-in-angle assumption required).

### Major Foundations Retained from `v0.1`–`v0.6`
- **Pure-analytic `8/3` zero-interior-singularity theorem & `19/8 = 2.375` 3-interior-singularity integer bound (`169,446,547` combinations locally PASS, Ch. 102–103).**
- **Exact 3-component interior theorem `= 2.63895843…` (`L + 4E/5 ≥ U`, exact cyclotomic ring locally PASS, Ch. 93).**
- **Four-side contact rigidity, unique Jones equality, & rubber-band corridor width/turning-angle trilogy (Ch. 90–92, locally PASS).**
- **Universal `1/4` multi-layer mist leakage & `1.0976` half-boundary patching (Ch. 99–101, 104, locally PASS).**
- **Dynamic-grouping ordered-path duality & 20 moving corner diagonal windows refuting 5-sphere-immune `2.362` (Ch. 87–88, 94, locally PASS).**
- **Joint phase-space vector field $V_T$ (Ch. 95), diffuse excess `> 0.03` (Ch. 84–86), & native 3D $S^2 \times S^2$ unit-cube bound `> 3.002` (Ch. 97–98, locally PASS).**

---

## 4. Downloads & Independent Verification

All `v0.7` release artifacts are attached under **Releases → `v0.7-astra-2.2028705`**:

- `Square-Barrier-Monograph-623p-v0.7.pdf` (623 pages, 112 chapters, 25 MB)
- `Square-Barrier-Sources-and-Verification-Kit-623p-v0.7.zip.partaa` (45 MB)
- `Square-Barrier-Sources-and-Verification-Kit-623p-v0.7.zip.partab` (45 MB)
- `Square-Barrier-Sources-and-Verification-Kit-623p-v0.7.zip.partac` (15 MB)

### Reassemble & Verify Checksums
```bash
cat Square-Barrier-Sources-and-Verification-Kit-623p-v0.7.zip.part* \
  > Square-Barrier-Sources-and-Verification-Kit-623p-v0.7.zip

shasum -a 256 Square-Barrier-Monograph-623p-v0.7.pdf \
  Square-Barrier-Sources-and-Verification-Kit-623p-v0.7.zip
# Expected PDF SHA-256: d3f87338bb514223e4e65b84b3807b2215de1f7e5f8ed77e0b01bd463368ecc3
# Expected ZIP SHA-256: ca98356fc3f4e3a1a2937a63efaf125dbea00fafefbe832b931466f4f88b7e1f

unzip Square-Barrier-Sources-and-Verification-Kit-623p-v0.7.zip -d barrier_v07
cd barrier_v07
shasum -a 256 -c SHA256SUMS
```

### Run Key `v0.7` Verifiers (Python 3.11+ & C++20)
```bash
# 1. NEW Unconditional general bound L_Q >= 2.2028705 (direct & polar 816-cubic checks)
python3 -B -E -s -u lens/wing.py lens/wing.json direct
python3 -B -E -s -u lens/wing.py lens/wing.json polar

# 2. Continuous concentric 4-interior-singularity bounds (2.4105597633035 & 2.4633723510175)
python3 -B -E -s -u motion/hubs.py

# 3. Finite parity examples (10-pt 2.332899, 74-pt 2.270633)
python3 -B -E -s -u motion/colored.py

# 4. 3-interior-singularity 19/8 = 2.375 (169,446,547 combinations) & 3-component = Jones
clang++ -std=c++20 -O3 -ftrapv motion/stars.cpp -o /tmp/stars && /tmp/stars
python3 -B -E -s -u motion/braid.py

# 5. Moving corner windows, ordered-path, multi-layer 1/4, diffuse >0.03, native 3D >3.002
python3 -B -E -s -u motion/diagonal.py
python3 -B -E -s -u motion/crossing.py
python3 -B -E -s -u motion/facets.py
python3 -B -E -s -u motion/soft.py
python3 -B -E -s -u cube/native.py
```

*(Local audit note: All 409 `SHA256SUMS` entries, `lens/wing.py` [direct + polar], `motion/hubs.py`, `motion/colored.py`, `motion/stars.cpp` [full 169.4M nodes with `-ftrapv`], `motion/facets.py`, `motion/braid.py`, `motion/diagonal.py`, `cube/native.py`, `motion/press.py`, `motion/crossing.py`, `motion/soft.py`, and `lens/well.py` ran and passed locally. Underlying `frost` full-plane C++ sweeps `lens/panel.cpp` [19.64B nodes] and `lens/strip.cpp` [42.34B nodes] were source-audited, compiled cleanly with `-ftrapv`, and checked against shipped logs.)*

---

## 5. Roadmap

- **Second-Generation Global Certificate:** Integrate multi-sphere, free-vertical-cut decomposition, moving-corner windows, and ordered-path constraints into a new global continuous certificate to push self-contained $L_Q$ toward `2.25+ → 2.30+ → 2.35`.
- **Lean 4 Formalization (WIP):** Formalize the problem statement in `Spec.lean` and verify submitted proof terms via `#print axioms`.
