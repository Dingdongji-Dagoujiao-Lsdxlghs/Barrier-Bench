# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> **Status (`v0.6`, 597-Page / 106-Chapter Milestone, Ongoing):** Research is actively ongoing. The **Astra = 100** unconditional self-contained 2D main anchor stands at **`L_Q ≥ 2.2021241`**, now accompanied by **11 major new chapters** (Ch. 93–104) spanning exact 3-component rigidity (`2.63895843…`), pure-analytic zero-interior-singularity bound (`8/3 ≈ 2.6667`), 3-interior-singularity integer bound (`19/8 = 2.375`, 169.4M combinations verified locally), moving diagonal corner windows refuting `2.362`, universal `1/4` multi-layer mist leakage, and a native 3D $S^2 \times S^2$ unit-cube bound (`> 3.002`). A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.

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
| **Astra `v0.5` / `v0.6` (`tilt`, Current Anchor)** | **Unconditional (AI)** | **`2.2021241`** | **`100.0`** | **597p / 106ch; coupled angular derivative (`lens/tilt.py` direct + polar locally PASS) on `frost` spatial table** |
| *Conditional Track (Wang + Astra)* | *Conditional (External Table)* | *`> 2.300457`* | *`167.1`* | *Depends on Wang's external contact table (`2612.08927v1`); excluded from main anchor* |
| Near-Term Milestone Target | Unconditional Target | `2.3500000` | `208.7` | Active research target |
| Milestone Target | Unconditional Target | `2.4000000` | `258.6` | Deep frontier |
| Milestone Target | Unconditional Target | `2.5000000` | `401.2` | Approaching Jones conjecture |
| Jones Upper Bound ($U$) | Conjectured Optimum | `2.6389584…` | `∞` | $\sqrt{2}+\sqrt{6}/2$ (exact optimum if conjecture holds) |

---

## 3. What's New in `v0.6` (`597 pages / 106 chapters`, 393 verified files)

Compared to `v0.5` (549p / 95ch), **`v0.6`** adds **11 brand-new chapters** spanning exact interior component rigidity, continuous triangle-parity bounds, universal multi-layer mist leakage, moving corner sources, joint phase-space uncertainty, and a native 3D unit-cube proof:

### A. Continuous Triangle Parity & Interior Singularity Ladder (Ch. 102–104)
- **Sharp Boundary 2-Coloring & Pure-Analytic `8/3` Theorem (Ch. 102, `tricolour.md`):** Partitions the entire slope-intercept line space $\mathcal{D}$ (measure `6`) exactly once via 4 rotated continuous families of inscribed triangles $A=(x,0), B=(0,xu), C=(1,(1-x)u)$ (common Jacobian $u\,dx\,du$). Proves:
  1. Under standard Crofton measure, bichromatic chords of **any** measurable 2-coloring of $\partial Q$ have measure **$\le 2\sqrt{2}$** (sharp, unique equality on 2 adjacent edges vs 2 adjacent edges).
  2. For **any** finite-segment barrier whose odd-degree endpoints all lie on $\partial Q$ (arbitrary number of boundary endpoints, arbitrary interior loops/crossings, **segments allowed to extend outside $Q$**), **$L \ge 8/3 \approx 2.666667$** — purely analytic, strictly exceeding Jones's `2.638958`!
- **Interior Odd-Degree Endpoint Ladder up to `19/8 = 2.375` (Ch. 103, `stars.md` + `motion/stars.cpp`):** Computes the exact single-interior-point parity correction $P(a,b)$ (strictly `0` at square center; unique maximum $6 - 4\sqrt{2} \approx 0.343146$ at $(\pm\frac{\sqrt{2}-1}{2}, \pm\frac{\sqrt{2}-1}{2})$), yielding for arbitrary boundary endpoints and segments allowed outside $Q$:
  - `0` interior odd-degree endpoints: **`8/3 ≈ 2.6667`**
  - `≤ 1` interior odd-degree endpoint: **`(2 + 4√2)/3 ≈ 2.5523`**
  - `≤ 2` interior odd-degree endpoints: **`(8√2 - 4)/3 ≈ 2.4379`**
  - `≤ 3` interior odd-degree endpoints: **`19/8 = 2.375`** (**`169,446,547`** 3-cell combinations locally compiled with `-std=c++20 -O3 -ftrapv` and verified with `failed 0`!)
  - `4` interior odd-degree endpoints: explicit `(1/5, 4/5)` counterexample at `1766/765 ≈ 2.3085` showing the sharp limit of a single fixed triangle family.
- **Boundary-Rim Patching Bound (Ch. 104, `rims.md`):** Lifts the patching length for half-boundary main material (`2.0`) to **`1 + (2 - √2)/6 ≈ 1.097631`** (`L ≥ 3.097631`), and proves general partial-boundary bound $L \ge 2 + \max_{0 \le \rho \le 1/4} \{A(\rho) - \sqrt{2}\rho\}$.

### B. Exact Three-Component Interior Theorem (Ch. 93, `braid.md` + `motion/braid.py`)
- Proves that **any closed barrier inside $Q$ with at most 3 connected components** (allowing arbitrary branching and loops) satisfies **$L \ge U = \sqrt{2} + \frac{\sqrt{6}}{2} \approx 2.63895843$**.
- Extends to arbitrary additional fragments of total length $E$ (even outside $Q$) when 3 corner components split as adjacent pair + 2 single corners: **$L + \frac{4}{5} E \ge U$** (forcing $E \ge 0.298698\ldots$ at $L = 2.40$).
- Verified locally with zero floating-point tolerances using exact cyclotomic ring arithmetic ($z^{16} - z^8 + 1 = 0$, 21 directions, 514 force schemes, 181 terminal cases, two independent searchers of `17,700` and `6,935` nodes — `PASS`).

### C. Multi-Layer Thin Mist & Moving Corner Windows (Ch. 94–95, 99–101)
- **Universal `1/4` Multi-Layer Leakage (Ch. 99–101, `multiaxis.md`, `hollow.md`, `stripes.md`, `motion/facets.py`):** Proves $\omega(\ell) \ge (1-b)_{+}(1-f+b)_{+}$ in the local weak limit — splitting total mass `1` equally across **any** $k \ge 2$ depths leaves at least **`1/4`** leaked lines, disproving naive independent-layer multiplication $(1-1/k)^k$ via exact phase-locked equality constructions for $k = 3, 4, 6$ (`motion/facets.py` locally `PASS`).
- **Moving Corner Light Sources to Two Diagonals (Ch. 94, `diagonal.md` + `motion/diagonal.py`):** Reciprocal adjacent-edge coordinates $(p,q) = (1/s, 1/t)$ regularize the corner $1/r$ singularity into bounded diagonal bands. Across 20 exact-rational windows (without pre-grouping or shifted spheres, robust to `ε = 0.002` perturbations), refutes both `2.27` (extra length `> 0.01680`) and 5-sphere-immune **`2.362`** (extra length `> 0.007300`) — `motion/diagonal.py` locally `PASS`.
- **Joint Position–Angle Uncertainty & Vector-Field Certificate $V_T$ (Ch. 95, `joint.md`):** Covariance-determinant uncertainty in 2D line space (50.25× penalty at correlation $r=0.99$) plus explicit smooth tangent vector-field bound $V_T = V_q + \operatorname{div} T - T^\top A_q^{-1} T > 0$ (cutting beam quadratic cost to `< 0.406×`).

### D. Native 3D Unit-Cube Framework on $S^2 \times S^2$ (Ch. 96–98, `rotor.md`, `native.md`, `cube/native.py`)
- **2D-Slice Transfer (Ch. 96):** $\mathcal{H}^2(B) \ge 3.202609$ from planar `2.2021241`.
- **First Native 3D Proof Without 2D Slicing (Ch. 97–98):** Maps oriented 3D lines via unit quaternions to $M = S^2 \times S^2$, represents each surface hit as a rank-1 Hermitian projection of a 2D rotation, bounds contact determinant via complex Hessian $(dd^c Z)^2$ and explicit 4D kernel $(-\Delta/2 + 1)(4/R) \ge \delta_b$, tames 3D thin-tube crowding ($2 s^{3/2}$) via wasted projection area, and proves **$\mathcal{H}^2(B) > 3.002$** natively (`cube/native.py` locally `PASS`).

### E. Major Foundations Retained from `v0.1`–`v0.5`
- **Coupled angular derivative bound `L_Q ≥ 2.2021241` (Ch. 89, `lens/tilt.py` direct + polar locally PASS).**
- **Four-side contact rigidity, unique Jones equality, & rubber-band corridor width/turning-angle trilogy (Ch. 90–92, `motion/press.py` locally PASS).**
- **Dynamic-grouping ordered-path minimax duality & 5-sphere `2.362` refutation (Ch. 87–88, `motion/crossing.py` locally PASS).**
- **Diffuse excess `> 0.03` (Ch. 84–86, `motion/soft.py` locally PASS).**
- **Arbitrary-fragment zero-excess exact rigidity ($= 3$ edge / $= U$ diagonal + $n^3$ stability, Ch. 45, 70–76) & optimal meridian constant `1.5109482927 < λ* < 1.5109482928` (Ch. 67, `lens/well.py` locally PASS).**

---

## 4. Downloads & Independent Verification

All `v0.6` release artifacts are attached under **Releases → `v0.6-astra-106ch`**:

- `Square-Barrier-Monograph-597p-v0.6.pdf` (597 pages, 106 chapters, 24 MB)
- `Square-Barrier-Sources-and-Verification-Kit-597p-v0.6.zip.partaa` (45 MB)
- `Square-Barrier-Sources-and-Verification-Kit-597p-v0.6.zip.partab` (45 MB)
- `Square-Barrier-Sources-and-Verification-Kit-597p-v0.6.zip.partac` (15 MB)

### Reassemble & Verify Checksums
```bash
cat Square-Barrier-Sources-and-Verification-Kit-597p-v0.6.zip.part* \
  > Square-Barrier-Sources-and-Verification-Kit-597p-v0.6.zip

shasum -a 256 Square-Barrier-Monograph-597p-v0.6.pdf \
  Square-Barrier-Sources-and-Verification-Kit-597p-v0.6.zip
# Expected PDF SHA-256: dca2eb5c7234fb168cd14ff6a2901db0188325ea4094c09d8f848fadca08bd13
# Expected ZIP SHA-256: 0e10d77e9bd868366536815b5c3eccdc1c7b8ad2ff6fcb804cfed2e1f6df26d6

unzip Square-Barrier-Sources-and-Verification-Kit-597p-v0.6.zip -d barrier_v06
cd barrier_v06
shasum -a 256 -c SHA256SUMS
```

### Run Key `v0.6` Verifiers (Python 3.11+ & C++20)
```bash
# 1. Unconditional general bound L_Q >= 2.2021241 (direct & polar 816-cubic checks)
python3 -B -E -s -u lens/tilt.py lens/plume.json direct
python3 -B -E -s -u lens/tilt.py lens/plume.json polar

# 2. Exact 3-interior-singularity bound 19/8 = 2.375 (169,446,547 combinations)
clang++ -std=c++20 -O3 -ftrapv motion/stars.cpp -o /tmp/stars && /tmp/stars

# 3. Multi-layer 1/4 phase cells & 3-coordinate masks
python3 -B -E -s -u motion/facets.py

# 4. Exact 3-component interior theorem = 2.63895843... (exact cyclotomic ring)
python3 -B -E -s -u motion/braid.py

# 5. Moving corner diagonal windows (20 windows, refutes 2.27 & 2.362)
python3 -B -E -s -u motion/diagonal.py

# 6. Native 3D S^2 x S^2 unit-cube bound > 3.002
python3 -B -E -s -u cube/native.py

# 7. Four-side contact / ordered-path / diffuse excess (> 0.03)
python3 -B -E -s -u motion/press.py
python3 -B -E -s -u motion/crossing.py
python3 -B -E -s -u motion/soft.py
```

*(Local audit note: All 393 `SHA256SUMS` entries, `lens/tilt.py` [direct + polar], `motion/stars.cpp` [full 169.4M nodes with `-ftrapv`], `motion/facets.py`, `motion/braid.py`, `motion/diagonal.py`, `cube/native.py`, `motion/press.py`, `motion/crossing.py`, `motion/soft.py`, and `lens/well.py` ran and passed locally. Underlying `frost` full-plane C++ sweeps `lens/panel.cpp` [19.64B nodes] and `lens/strip.cpp` [42.34B nodes] were source-audited, compiled cleanly with `-ftrapv`, and checked against shipped logs.)*

---

## 5. Roadmap

- **Push Unconditional Main Bound:** Dualize multi-sphere + ordered-path + moving-corner + vector-field $V_T$ + parity-matching constraints to push self-contained $L_Q$ toward `2.25+ → 2.30+ → 2.35`.
- **Lean 4 Formalization (WIP):** Formalize the problem statement in `Spec.lean` and verify submitted proof terms via `#print axioms`.
