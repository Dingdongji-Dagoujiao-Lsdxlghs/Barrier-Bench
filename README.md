# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> **Main Benchmark Track (`v0.9`, 724-Page / 124-Chapter Edition + 119-Page Excerpt, Ongoing):** Research is actively ongoing. The **Astra = 100** unconditional self-contained 2D main anchor stands at **`L_Q ≥ 2.2227660006`** (563 verified files, 3D unit-cube slice transfer **`≥ 3.22330063900144`**), powered by a full-plane `A = 2.225` 32-tangent / 24-direction spatial certificate double-verified across **`557,448,517,312`** (Pass 1) and **`1,114,894,794,752`** (Pass 2, 1.115 trillion) starting region pairs, 5-function periodic angular continuation with 32 per-tangent translations, Ch. 122 double-tangent cubics, and 3-stage segmented adjacent-direction conversion. A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.
>
> **Reverse-Direction / Upper-Extremal Companion Track (`companion-jones-junction-v1.0`, 72-Page / 29-Chapter Monograph):** Separately tracked in **Section 4** below—proves the exact small-spacing variational geometry around the conjectured Jones optimum $U = \sqrt{2} + \frac{\sqrt{6}}{2} \approx 2.63895843$, establishing that **curved barriers strictly beat 4 straight segments at order $d^3$** by $\left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 + O(d^4) \approx 3.964389\,d^3$. *Clearly separated from the unconditional lower-bound leaderboard and does not alter `Astra = 100`.*

---

## 1. Why Barrier-Bench?

Standard AI benchmarks saturate quickly and suffer from training-data contamination. **Barrier-Bench** anchors AI evaluation on a clean, uncontaminated, century-old open problem in geometry:

> **The Unit-Square Opaque Set (Barrier) Problem:**  
> What is the infimum $L_Q = \inf \mathcal{H}^1(B)$ of the 1-dimensional Hausdorff measure (total length) of an **unrestricted** planar set $B \subset \mathbb{R}^2$ (arbitrary fragments, arbitrary orientations, allowed to extend outside the square) that intersects every straight line meeting the unit square $Q = [-1/2, 1/2]^2$?

- **Classical trivial lower bound (Cauchy–Crofton, 1964):** $L_Q \ge 2.0000000$
- **Best known upper bound (Jones, 1964, 4-segment construction):**  
  $$U = \sqrt{2} + \frac{\sqrt{6}}{2} \approx 2.63895843$$
- **Two Complementary Research Directions (Strictly Separated in This Repo):**
  1. **Primary Benchmark Track — From Below (Sections 2–3):** Push the **unrestricted** general lower bound $L_Q \ge L$ upward from $2.0$ toward $U$. Only this track scores on the `Barrier-Bench` leaderboard.
  2. **Companion Track — From Above / Reverse Direction (Section 4):** Analyze the **exact local extremal geometry** of restricted barriers (closed sets inside $Q$ with separated components) perturbing away from the conjectured optimum $U = 2.63895843\dots$.

---

## 2. Main Leaderboard Rules & Scoring Scale (Primary Track: From Below)

**Unconditional Main Leaderboard Rule:**  
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ qualify. Results relying on external unformalized tables (such as Youcheng Wang's `2612.08927v1`) or restricted subclasses (interior-only, finite component counts, small-spacing local theorems around $U$, finite-grid tests, bounded interior odd-degree vertices) are tracked separately in Sections 3 and 4.

### Logarithmic Difficulty Scale (`Astra = 100` Anchor)

$$\text{Score}(L) = 100 \times \frac{\ln\!\left(\frac{U - 2}{U - L}\right)}{\ln\!\left(\frac{U - 2}{U - 2.2227660006}\right)}$$

| Entry / Milestone | Type | Lower Bound $L_Q \ge$ | Barrier-Bench Score | Notes |
|---|---|---:|---:|---|
| Cauchy–Crofton (1964) | Unconditional (Human) | `2.0000000` | `0.0` | Baseline integral geometry |
| Dumitrescu–Jiang (2014) | Unconditional (Human) | `2.0170000` | `6.3` | Classical human refinement |
| Kiderlen (2026) | Unconditional (Human) | `2.0420000` | `15.9` | Preprint `2612.01083v2` |
| Astra `baseline` | Unconditional (AI) | `2.0864150` | `33.9` | Early self-contained projection stage |
| Choi (2026) | Unconditional (Human) | `2.1000000` | `39.7` | Preprint `2612.06455v1` |
| Astra `v0.1` (`facet`) | Unconditional (AI) | `2.1794341` | `76.9` | 282p / 43ch; 7.89B nodes locally verified |
| Astra `v0.3` (`beam`) | Unconditional (AI) | `2.1854052` | `79.9` | 401p / 63ch; 3.46B nodes locally verified |
| Astra `v0.4` (`frost`) | Unconditional (AI) | `2.2006712` | `87.9` | 506p / 86ch; 19.6B + 42.3B nodes audited |
| Astra `v0.5` / `v0.6` (`tilt`) | Unconditional (AI) | `2.2021241` | `88.7` | 597p / 106ch; symmetric angular derivative |
| Astra `v0.7` (`wing`) | Unconditional (AI) | `2.2028705` | `89.1` | 623p / 112ch; 48-arc skew-adapted profile |
| Astra `v0.8` (`A=2.216`) | Unconditional (AI) | `2.2134773` | `94.9` | 687p / 122ch; first 32-tangent full-plane double pass |
| Astra `v0.9` base (`A=2.225`) | Unconditional (AI) | `2.2223042` | `99.7` | `A=2.225` full-plane (`557.4B` + `1.115T` pairs, depth 35) |
| **Astra `v0.9` (`A=2.225` + Ch. 119 §12, Current Anchor)** | **Unconditional (AI)** | **`2.2227660006`** | **`100.0`** | **724p / 124ch; 5-curve 32-label shift + Ch. 122 double-tangent cubics + 3-stage segmented chord conversion (`+0.00929` over `v0.8`, scoring `105.43` on `v0.8` / `112.22` on `v0.7`)** |
| *1st-Gen Single-Center Method Ceiling* | *Method Ceiling (Ch. 116 & 119)* | *`< 2.2473944968`* | *`114.2`* | *297 off-grid rational marks: `< 2.2466746279` uniform / `< 2.2473944968` segmented (caps proof method, not true $L_Q$)* |
| *Conditional Track (Wang + Astra)* | *Conditional (External Table)* | *`> 2.300457`* | *`148.2`* | *Depends on Wang's external contact table (`2612.08927v1`); excluded from main anchor* |
| Near-Term Milestone Target | Unconditional Target | `2.3500000` | `185.1` | Active research target |
| Milestone Target | Unconditional Target | `2.4000000` | `229.4` | Deep frontier |
| Milestone Target | Unconditional Target | `2.5000000` | `355.9` | Approaching Jones conjecture |
| Jones Upper Bound ($U$) | Conjectured Optimum | `2.6389584…` | `∞` | $\sqrt{2}+\sqrt{6}/2$ (exact optimum if conjecture holds) |

---

## 3. Primary Track Highlights — `v0.9` (`724 pages / 124 chapters` + `119-page excerpt`, 563 verified files)

Compared to `v0.8` (687p / 122ch, `L_Q ≥ 2.2134773484`), **`v0.9`** climbs through three successive full-plane spatial tables (`A = 2.220 → 2.223 → 2.225`) to reach **`2.2227660006`** (**`+0.0092886522`** over `v0.8`; **`+0.0198955006`** over `v0.7`), raises the 3D unit-cube slice transfer bound to **`≥ 3.22330063900144`**, and closes out virtually every structural question of the 1st-generation single-center framework:

1. **New Unconditional General Record `L_Q ≥ 2.2227660006` (Ch. 115 & Ch. 119)**
   - **Full-Plane `A = 2.225` Double Verification (Ch. 115):** Certifies `A = 2.225` (`κA ≥ 2.2223041908`) across the entire plane (10,484 interior triangles + 1,182 unbounded exterior vertices, max bisection depth `35`) with two independent C++20 exact-integer verifiers (`557,448,517,312` pairs in Pass 1 & `1,114,894,794,752` ordered pairs in Pass 2, `0` failures).
   - **5-Function Angular Continuation + 32 Per-Tangent Translations (Ch. 119 §5):** Raises $A = 2.225 \to B = 2.2254566$ (`2.2227602376`) using 5 periodic angular functions, 11 Ch. 122 double-tangent cubics, and 32 per-tangent shifts (`2,049` tagged charges cross-checked identically by `horizon/radius.cpp` & `horizon/shiftaudit.cpp`).
   - **Adjacent-Direction Fine Conversion & 3-Stage Segmentation (Ch. 119 §10–12):** Reaches **`L_Q ≥ 2.2227660006`** (3D cube transfer **`≥ 3.22330063900144`**), while proving via `horizon/fold.py` that segmented conversion raises the 297-mark 1st-gen ceiling only from `2.2466746279` to **`2.2473944968`**.
2. **Ch. 121《第十七个坐标》 — Exact Primal–Dual Closure on Dimension & Width Pricing:** On the frozen 16D base table, proves exact global optima across all extra inner-product dimensions ($m = 1 \dots \infty$: saturated by 1 extra coordinate, proved sharp by 2 marks) and all `216,064` width coefficients (proved sharp by 18 dual pairs); unified 16D→64D critical price gain lies in `[0.00000583439, 0.00000583441]`.
3. **Ch. 122《一条三次曲线在两侧相切》 (`horizon/moments.py`):** Exact closed-form moment-optimal cubic upper envelope discovering the double-tangent family touching both sides of the cutoff $t$ (strict improvement on 21/64 sectors).
4. **Ch. 120 §6–8 High-Rank Non-Convexity (`horizon/inertia.py`) & Ch. 116 §9 Fixed-$D$ Ceiling (`horizon/locked.py`):** Certifies `≥ 8,169` independent upward- and downward-curving directions (`≥ 5,888` inside $Q$) and caps fixed-$D$ re-pricing strictly below **`2.2398928546`** (303 marks).
5. **Standalone 119-Page Executive Excerpt (`Square-Barrier-Excerpt-119p-v0.9.pdf`):** 2-page visual comparison dashboard + complete Ch. 109–124.

### Major Foundations Retained from `v0.1`–`v0.8`
- **Ch. 111 arbitrary opposite-side curve `L ≥ 2.351`, Ch. 113 `43%` two-branch spatial case-split, Ch. 117 ideal-$C$ absorption, & Ch. 118 grid-to-continuum convergence.**
- **Ch. 102–110 parity trilogy (`8/3`, `19/8`, `2.41056` / `2.46337`, Venetian-blinds `= 2.0` impossibility) & Ch. 84–101, 104 (`= 2.63895843…` 3-component exact value, Ch. 87 ordered-path & Ch. 94 corner windows, native 3D $S^2 \times S^2$ bound `> 3.002`).**

---

## 4. Companion Track (Reverse-Direction / From Above): Jones Junction & Small-Spacing Optimal Barriers

> **Strict Track Separation — Do Not Confuse with the Main Leaderboard:**  
> This companion monograph approaches the unit-square barrier problem **from the opposite direction**—analyzing the exact local variational geometry around the conjectured Jones optimum $U = \sqrt{2} + \frac{\sqrt{6}}{2} = 2.6389584337\dots$ for **closed barriers contained inside $Q$** whose four components are separated by small distance $d > 0$. **It is an exact structural / local-extremal theorem around $U$, NOT an unrestricted general lower bound, and does NOT change `Barrier-Bench`'s `Astra = 100` anchor (`v0.9 = 2.2227660006`).**

| Dimension | Primary Benchmark Track (`v0.9`, `Latest`) | Reverse-Direction Companion Track (`companion-jones-junction-v1.0`) |
|---|---|---|
| **Direction** | **From Below** ($2.0 \nearrow L_Q$) | **From Above / Around Conjectured Optimum** ($U = 2.63895843\dots$, $d \downarrow 0$) |
| **Allowed Barriers** | Unrestricted planar sets $B \subset \mathbb{R}^2$ (arbitrary pieces, outside $Q$ allowed) | Closed barriers **inside $Q$** with 4 straight segments ($m_{\text{seg}}(d)$) or 4 separated arbitrary connected components holding 1 corner each ($m_4(d)$) |
| **Headline Theorem** | $L_Q \ge 2.2227660006$ (1.115T-pair double-verified) | $m_{\text{seg}}(d) - m_4(d) = \left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 + O(d^4) \approx 3.964389\,d^3 > 0$ (**curves strictly beat straight segments!**) |
| **Release Tag** | [`v0.9-astra-2.2227660006`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.9-astra-2.2227660006) (`Latest`) | [`companion-jones-junction-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0) (`Companion`) |

### Key Results of《Jones 接头与小间距最短屏障》(72 pages / 29 chapters, bundled with predecessor《四分量屏障定理与 Jones 等号》)

1. **Exact Quadratic Coincidence & Tail-Tilt Effect (Ch. 8–20):**  
   At order $d^2$, four straight segments already achieve the exact optimum over all arbitrary 4-component continua—provided the far-away tail segment $BO$ tilts rightward (spending $r^2/2$ to save $\sqrt{3}\,r^2$ on the right arm, cutting the coefficient from $2.575802\dots$ for a fixed tail down to $C_*$):
   $$m_{\text{seg}}(d) = m_4(d) = U + C_* d^2 + o(d^2), \qquad C_* = \frac{\sqrt{2}(2 + 17\sqrt{3})}{24} \approx 1.852906364669\dots$$
2. **Main Theorem — Exact Cubic Separation Where Curves Strictly Beat Straight Segments (Ch. 21–25):**  
   For all sufficiently small $d > 0$, both minima are attained, and the unique optimal 4-component barrier (up to square symmetry) consists of **3 straight segments + 1 curved right arm** (two tangent segments joined by a radius-$d$ circular arc of length $O(d^2)$ wrapping around the upper arm's endpoint $P_D$):
   $$m_{\text{seg}}(d) = U + C_* d^2 + \left(\frac{131}{12} + \frac{313\sqrt{3}}{72}\right)d^3 + O(d^4), \qquad m_4(d) = U + C_* d^2 + \left(\frac{94}{9} + \frac{1007\sqrt{3}}{432}\right)d^3 + O(d^4),$$
   $$m_{\text{seg}}(d) - m_4(d) = \left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 + O(d^4) \approx 3.9643894754\,d^3 + O(d^4) > 0.$$
3. **Continuous Branch Tracking & Exact Second-Arc Bifurcation (Ch. 26–28):**  
   Sixteen certified Taylor-remainder interval tubes (`src/bridge.py`, $10^{-88}$ fixed-point outward-rounded integer arithmetic) track the single-arc stationary branch from $d = 0$ to the exact first contact where the straight upper arm touches the $d$-disk around $P_A$:
   $$d_* \in [0.00476018632243590820107394832,\; 0.00476018632243590820107394833],$$
   and prove locally that for $d > d_*$, allowing a **second circular arc** on the upper arm beats keeping it straight by $\approx 0.0001257337161\,(d - d_*)^2 + O((d - d_*)^3)$.
4. **Honest Scope Boundaries (Ch. 29):** Main theorem is asymptotic for sufficiently small $d > 0$ (no explicit global threshold $d_0$ yet); Ch. 26–28 tracks the fixed 5-collinearity branch up to $d_*$ and compares explicit 1-arc vs 2-arc constructions locally without yet proving global optimality among all 4-component barriers all the way to $d_*$.

*(Local audit note for `companion-jones-junction-v1.0`: All **419/419** `iris/SHA256SUMS` entries, all **66/66** bit-for-bit matched `cert66` force tables, and all **11/11** current-volume verifiers [`swallow`, `prism`, `hub`, `talon`, `cubic`, `spine_run`, `spine_exact` covering all `20,236` tree combinations & `20,834` tables with `0` holes/failures, `station` (14 boxes at $10^{-88}$), `onset`, `bridge` (16 tubes), `secondarc`] ran and passed locally—plus independent 60-digit verification of all 5 collinearities & pairwise separations and manual proof review of the three Ch. 29 §4 analytic checkpoints.)*

---

## 5. Downloads & Independent Verification

### A. Primary Track (`v0.9-astra-2.2227660006` — `Latest`)

Attached under **Releases → `v0.9-astra-2.2227660006`**:
- `Square-Barrier-Monograph-724p-v0.9.pdf` (724 pages, 124 chapters, 28.8 MiB)
- `Square-Barrier-Excerpt-119p-v0.9.pdf` (119-page executive excerpt, 6.5 MiB)
- `Square-Barrier-Sources-and-Verification-Kit-724p-v0.9.zip.partaa` – `.partao` (15 split parts, 638 MiB total)

```bash
cat Square-Barrier-Sources-and-Verification-Kit-724p-v0.9.zip.part* \
  > Square-Barrier-Sources-and-Verification-Kit-724p-v0.9.zip

shasum -a 256 Square-Barrier-Monograph-724p-v0.9.pdf \
  Square-Barrier-Excerpt-119p-v0.9.pdf \
  Square-Barrier-Sources-and-Verification-Kit-724p-v0.9.zip
# Expected Full PDF SHA-256:    0abc1f874aa4727f1e179a91c488177aae50ef545f7262602fc8131ef7d4e526
# Expected Excerpt PDF SHA-256: d9efce51549539a2d3ab35b4dbcc3faa8a27c85a517f8c5820b2040eef26fc86
# Expected ZIP SHA-256:         6fd17ab43209d18fca4c2c3886e2c77fb0044436ae1911bcd29a58617ca4e90e

unzip Square-Barrier-Sources-and-Verification-Kit-724p-v0.9.zip -d barrier_v09
cd barrier_v09 && shasum -a 256 -c SHA256SUMS
python3 -IB reproduce.py continue-price   # certifies 2.2227660006
python3 -IB reproduce.py ceiling          # certifies < 2.2466746279 & < 2.2398928546
python3 -IB reproduce.py inertia          # certifies >= 8,169-dim curvature
```

*(Local audit note for `v0.9`: All **563/563** `SHA256SUMS` entries and the complete Python/C++ local pipeline [`inertia`, `moments`, `fold`, `locked`, `layout`, `radius`, `shiftaudit`, `retune`, `chordcheck` single & 3-stage `steps`, `limit`, `witness`] ran and passed locally; full-plane C++20 sweeps `verify.cpp` [`557.4B` pairs] and `audit.cpp` [`1.115T` pairs] were source-audited, compiled cleanly with `-std=c++20 -O3 -ftrapv`, and cross-checked against shipped logs and regenerated binary table hashes.)*

### B. Reverse-Direction Companion Track (`companion-jones-junction-v1.0`)

Attached under **Releases → `companion-jones-junction-v1.0`** (single-file kit, no splitting required):
- `Jones-Junction-Small-Spacing-Monograph-72p-v1.0.pdf` (72 pages, 29 chapters, 4.0 MiB)
- `Jones-Junction-Small-Spacing-Monograph-72p-v1.0.html` (Standalone interactive HTML, 677 KiB)
- `Jones-Junction-Small-Spacing-Verification-Kit-v1.0.zip` (Complete sources + exact verifiers + bundled predecessor `prior/`, 45.2 MiB)

```bash
shasum -a 256 Jones-Junction-Small-Spacing-Monograph-72p-v1.0.pdf \
  Jones-Junction-Small-Spacing-Monograph-72p-v1.0.html \
  Jones-Junction-Small-Spacing-Verification-Kit-v1.0.zip
# Expected PDF SHA-256:  14451056bf23f3bc3b1e5b99952091dc7675a134357dac74473a7c14f5f961d0
# Expected HTML SHA-256: 234dbf36107bb9ca88573ecd35e49e0d9e53723be38795ae02dba05c19193b22
# Expected ZIP SHA-256:  527ff2ec739d53bfe6cbbcc548284a87215eb7c893a6fc4b312ee11ed5283760

unzip Jones-Junction-Small-Spacing-Verification-Kit-v1.0.zip -d jones_iris
cd jones_iris/iris
python3 replay.py --current   # CPython 3.11+ standard library only (~1 min; verifies all 11 current modules)
python3 replay.py             # full replay including bundled predecessor volume prior/
```

---

## 6. Roadmap

- **Primary Track — Gen-1 Finale (`A = 2.227`):** Pass 1 (`557.4B` pairs) passed at base `2.2243017676`; Pass 2 (`1.115T` pairs) finishing to seal the single-center $r=2$ series.
- **Primary Track — Gen-2 Ignition (Breaking `< 2.2473944968` → `2.30+`):** Active multi-sphere + projection-position pricing + Ch. 87/94 ordered-path & corner-window program (initial 4-way ablations already shattered `interior.json` by `< -0.347` and surfaced strong corner-window / ordered-path gaps `≥ 0.0355`).
- **Companion Track — Quantitative Threshold & Global Second-Arc Optimality:** Extend the Ch. 22–23 repair inequalities quantitatively to $d_* \approx 0.004760$ and test whether changing contact combinatorics saves further length.
- **Lean 4 Formalization (WIP):** Formalize the problem statement in `Spec.lean` and verify submitted proof terms via `#print axioms`.
