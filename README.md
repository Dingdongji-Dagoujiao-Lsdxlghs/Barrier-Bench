# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> ### 🏆 Latest World Records (`v0.11`) & Major Solved Subproblems
> 1. **🏆 Unconditional 2D Unit Square World Record ([`v0.11-astra-2.2250968031`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.11-astra-2.2250968031), `Latest`, 271p + 52-vol HTML Index):**  
>    **`L_Q ≥ 2.2250968031`** (**`Score = 101.3`** on the frozen `v0.9 = 100.0` scale) — the **first 100% self-contained, unconditional full-plane lower bound strictly past `2.225`**! Powered by bidirectional paired-direction chord accounting + `2.208B` 8-neighborhood negative-slack rebates across `820.4M` positive records (`557.45B` base pairs) + `5,984` dual-verified triples (`1,024` sectors).
> 2. **🏆 Unconditional 3D Unit Cube World Record ([`v0.11-astra-2.2250968031`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.11-astra-2.2250968031)):**  
>    **`H²(B) > 3.228819467`** via simultaneous **12-slice / 24-ray** oblique normal certificates (`j22_24_.000005.cert`, `164,608` vertices, `733` normal cells; conditional Wang-coupled 3D cube `> 3.305679610`).
> 3. **🏆 Pure Exterior World Record — Upgraded Again to `> 2.669525800` ([`v0.11` `E5`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.11-astra-2.2250968031), plus Proofs I–II [`#7`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-v1.0) & [`#8`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-2.6671-v1.0)):**  
>    Every pure exterior barrier (`B ∩ (0,1)² = ∅`, allowing `∂Q`, non-convex multilayer shards, infinite components, unbounded sets, and purely unrectifiable parts) satisfies **`L_ext > 2.669525800 > 8/3 > U`** (`104,863` leaves, dual `-ftrapv` exact match), pushing **mandatory interior length** (for `L ≤ U`) nearly 4× higher to **`> 0.000131961025`**, positive depth up to **`h = 0.0057252426`**, and simultaneous convex-hull core **`> 0.000118257307`**.
> 4. **🏆 Full-Plane Two-Connected-Component Jones Theorem & Unique Equality ([`companion-two-components-jones-equality-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-two-components-jones-equality-v1.0), 39p):**  
>    For **every** planar barrier `E ⊂ ℝ²` with **at most two connected components** (allowed to extend arbitrarily outside `Q`): **`H¹(E) ≥ U = √2 + √6/2 ≈ 2.63895843`**, with **unique compact equality = Jones up to symmetry**, **infinite-dust stability `L + (3/2)b ≥ U`**, computer-free `L + b ≥ U`, and unbounded/non-closed classification `J \ {O} ⊂ E, H¹(E \ J) = 0`.
> 5. **🏆 Sister-Problem World Record & 18-Volume Companion Anthology ([`#9`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-equilateral-triangle-1.600-v1.0) & [`#17`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-18vol-v1.0)):**  
>    Unconditional full-plane equilateral triangle record **`b_△ ≥ 1.600036960`** (`2.095B` nodes) + 6-way Jones-junction equivalence, and the complete **667-page / 18-volume Collected Edition (*The Holed Square*, 849 verified files)**.
>
> **Honest Scope:** All monographs are computer-assisted research manuscripts whose finite inequalities are independently integer-verified while their continuous analytic reductions await formal human peer review. The unrestricted arbitrary-component full-plane unit-square Jones conjecture (`L_Q = U`) remains open.

---

> **Main Benchmark Track (`v0.11` `Latest`, 271-Page Bidirectional Synthesis + 52-Manuscript HTML Index + `330 MiB` Kit):** Builds directly on the 745-page / 126-chapter `v0.10` monograph by feeding reverse-direction structural ideas back into the unconditional lower bound — advancing **2D `L_Q ≥ 2.2250968031` (`Score = 101.3`)**, **3D Unit Cube `H²(B) > 3.228819467`**, **Pure Exterior `E5 > 2.669525800`**, **Clipped Jones 3-Way Junction `> 2.5984059766 r` (`86.6135%`)**, **`3×3` Middle Square `> 2.7407340043`**, **Opposite-Edge Internal Arc `≥ 2.3571`**, **Two Distant Holes `5.32/(1 + 43/D)`**, and **Half-Layer Supplement `> 4/3 + 1.2 × 10⁻⁷`**. A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.
>
> **Companion Structural Track (Section 4 — Strictly Separated from the Main Leaderboard):** Eighteen independent peer-reviewable companion releases exploring the problem **from the opposite / structural direction, dual air-flux / planar-network & curved-path topology, exact geometric sensing, and sister shapes** (never altering the unconditional arbitrary-component anchor `v0.11`):
> - **[🏆 Flagship Two-Component Theorem / #18] [`companion-two-components-jones-equality-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-two-components-jones-equality-v1.0)** (39p): Full-plane `≤ 2` connected components `H¹(E) ≥ U` with unique compact equality = Jones, infinite-dust stability `L + (3/2)b ≥ U`, computer-free `L + b ≥ U`, and unbounded/non-closed classification (`18/18` SHA-256 + dual `twina`/`twinb` + `20/20` controls PASS in `14 s`).
> - **[📚 667p 18-Volume Grand Finale / #17] [`companion-anthology-holed-square-18vol-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-18vol-v1.0)** (667p / 589ch / 18 Volumes + 1p Diagram): ***The Holed Square: Air, Lines & Minimal Barriers*** + `74 MiB` verification archive (`50` outer + `849` nested SHA-256 files).
> - **[🧭 Chiral Probe & Exact Flux Solver / #16] [`companion-chiral-probe-exact-flux-solver-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-chiral-probe-exact-flux-solver-v1.0)** (52p / 2 vols): Collinear arbitrary-`n` chiral Jones detector (`40` vs. `48`), 2-query junction triangulation, constructive `O(N⁴)` planar dual-graph flux solver, and rational scale differentiability `g'(1) = B_C`.
> - **[🕸️ Planar Air Networks & Open Bubbles / #14] [`companion-open-bubbles-planar-air-networks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-open-bubbles-planar-air-networks-v1.0)** (70p / 2 vols): Open-bubble minimal indistinguishability, exact planar mimicking-network equivalence, `n`-bubble Borromean synergy (`524,248` subsets), Strong Hanani–Tutte synergy-graph planarity, and sharp `2/3` `K_5` distance.
> - **[🌀 Air Topology & Curved Paths / #13] [`companion-air-topology-curved-paths-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-topology-curved-paths-v1.0)** (187p / 5 vols): Near-Jones totally disconnected barriers, sharp curvature switch, Cantor bending energy, full-circle directional inversion, and exact prescribed minimal length `T > U` with `C^∞` penetrability & homotopy inversion.
> - **[💨 Air Flux & Decidability / #12] [`companion-air-flux-decidability-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-flux-decidability-v1.0)** (164p / 4 vols): Bubble inner walls `L ≤ S ≤ (π/2)L`, `2:1` half-flux length recovery `π√17/16`, exact query complexity `⌈(n−k+1)/2⌉`, and finite-segment exact-flux decidability + 5-rod counterexample.
> - **[🔷 Corner Patching & Varifolds / #11] [`companion-center-square-corners-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-center-square-corners-v1.0)** (51p): Exact 4-corner radial optimum (`55%`/`48.2%`, sharpened to `0.545`/`0.477` in `v0.11`), `3×3` middle-square theorem (`> 2.65528`, upgraded to `> 2.7407340043` in `v0.11`), and thin-gap blade varifolds (`7.52549`).
> - **[🎯 Rigidity & Integrality / #10] [`companion-jones-rigidity-integer-intersections-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-rigidity-integer-intersections-v1.0)** (112p / 4 vols): `6.4°` 4-arm cone rigidity, `O(e³)` vs. `Ω(e²)` integer-intersection separation, and uncapped dual-slanted (`≥ 1.0001×`) & dual-vertical (`≥ (1+10⁻⁸)×`) external patching.
> - **[🏆 Sister SOTA / #9] [`companion-equilateral-triangle-1.600-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-equilateral-triangle-1.600-v1.0)** (72p / 2 vols): Unconditional equilateral triangle record **`b_△ ≥ 1.600036960`** + 6-way Jones-junction equivalence.
> - **[🏆 Pure Exterior Flagships / #7 & #8]** Proof I ([`#7`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-v1.0), `> 2.6431`) & Proof II ([`#8`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-2.6671-v1.0), `> 2.6671 > 8/3`, further pushed to **`> 2.669525800`** in `v0.11` `E5`).
> - **[#1–#6 & #15]** Local `d³` junction ([`#1`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0)), Anti-fog & trunks ([`#2`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0)), Boundary blades & disks ([`#3`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-boundary-blades-exterior-v1.0)), Convex shells & ellipses ([`#4`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-shells-ellipses-v1.0)), `0.35` trees & half-strips ([`#5`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-chords-overhang-v1.0)), ALL convex shells `> 2.64` ([`#6`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-all-convex-shells-v1.0)), and 15-vol snapshot ([`#15`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-15vol-v1.0)).

---

## 1. Why Barrier-Bench?

Standard AI benchmarks saturate quickly and suffer from training-data contamination. **Barrier-Bench** anchors AI evaluation on a clean, uncontaminated, 110-year-old open problem in geometry (Mazurkiewicz 1916; Bagemihl 1959; Jones 1964):

> **The Unit-Square Opaque Set (Barrier) Problem:**  
> What is the infimum `L_Q = inf H¹(B)` of the 1-dimensional Hausdorff measure (total length) of an **unrestricted** planar set `B ⊂ ℝ²` (arbitrary fragments, arbitrary orientations, allowed to extend outside the square) that intersects every straight line meeting the unit square `Q = [-1/2, 1/2]²`?

- **Classical trivial lower bound (Cauchy–Crofton / Jones, 1964):** $L_Q \ge 2.0000000$
- **Best known upper bound (Jones, 1964, 4-segment construction):**  
  $$U = \sqrt{2} + \frac{\sqrt{6}}{2} \approx 2.63895843$$
- **Two Complementary Research Directions (Strictly Separated in This Repo):**
  1. **Primary Benchmark Track — From Below (Sections 2–3):** Push the **unrestricted** general lower bound $L_Q \ge L$ upward from $2.0$ toward $U$ (plus 3D unit-cube transfer $\mathcal{H}^2(B)$). Only this track scores on the `Barrier-Bench` leaderboard (`Latest` release = **`v0.11-astra-2.2250968031`**).
  2. **Companion Track — Reverse / Structural, Dual Air-Flux / Sensing & Sister-Shape Results (Section 4):** Culminating in the **full-plane two-connected-component Jones theorem & unique equality ($L \ge U$, $L + \frac{3}{2}b \ge U$)**, **pure exterior resolution pushed to $L_{\mathrm{ext}} > 2.669525800 > 8/3 > U$**, the **unconditional equilateral-triangle record ($b_\triangle \ge 1.600036960$)**, and the complete **667-page 18-volume Collected Edition (*The Holed Square*, 849 verified files)**.

---

## 2. Main Leaderboard Rules & Scoring Scale (Primary Track: From Below)

**Unconditional Main Leaderboard Rule:**  
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ on the unit square with an archived self-contained verification kit qualify for the main leaderboard. Results relying on external unformalized tables/preprints (such as Youcheng Wang's `2612.08927v1` or Tasso's `2511.12636` v2), restricted subclasses (pure exterior, $\le 2$ connected components, convex-shell, pre-blocked center, opposite-edge arc, Jones-neighborhood rigidity, trunk + fog models), dual air-flux/sensing/topology theorems, or sister shapes (equilateral triangle) are tracked separately in Sections 3, 4, and 6.

### Logarithmic Difficulty Scale (Frozen `v0.9 = 100.0` Anchor)

$$\text{Score}(L) = 100 \times \frac{\ln\!\left(\frac{U - 2}{U - L}\right)}{\ln\!\left(\frac{U - 2}{U - 2.2227660006}\right)}$$

*(The denominator remains frozen at `v0.9 = 2.2227660006` so historical scores never drift as new records exceed `100.0`.)*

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
| Astra `v0.9` (`A=2.225`, Frozen `100.0` Anchor) | Unconditional (AI) | `2.2227660006` | `100.0` | 724p / 124ch; 3D cube `≥ 3.2233006390` |
| Astra `v0.10` (`A=2.227` + Ch. 123–126) | Unconditional (AI) | `2.2247292490` | `101.1` | 745p / 126ch; `557.4B` + `1.115T` spatial double pass + sharp `λ=1`, `G+HZ`, `4/√3` + 3D cube `> 3.2263018425` |
| **🏆 Astra `v0.11` (`U2d` Bidirectional Synthesis, `Latest` World Record)** | **Unconditional (AI)** | **`2.2250968031`** | **`101.3`** | **271p Bidirectional Synthesis + 52-vol HTML Index; breaks `2.225` via `2.208B` 8-neighborhood negative-slack rebates + paired-direction chord accounting (`5,984` triples / `1,024` sectors) + 3D cube `> 3.228819467` (12-slice/24-ray) + Pure Exterior `E5 > 2.669525800`** |
| *1st-Gen Single-Center Method Ceiling* | *Method Ceiling (Ch. 116 & 119)* | *`< 2.2473944968`* | *`114.2`* | *297 off-grid rational marks: `< 2.2466746279` uniform / `< 2.2473944968` segmented (caps proof method, not true $L_Q$)* |
| *Conditional Track (Wang + Astra `W2c`)* | *Conditional (External Table)* | *`> 2.3005796`* | *`148.3`* | *Depends on Wang's external `complete.zip` (`2612.08927v1`); 3D cube `> 3.305679610` via 12-slice `j30_24`; excluded from unconditional main leaderboard* |
| Near-Term Milestone Target | Unconditional Target | `2.3500000` | `185.1` | Active research target |
| Milestone Target | Unconditional Target | `2.4000000` | `229.4` | Deep frontier |
| Milestone Target | Unconditional Target | `2.5000000` | `355.9` | Approaching Jones conjecture |
| Jones Upper Bound ($U$) | Conjectured Optimum | `2.6389584…` | `∞` | $\sqrt{2}+\sqrt{6}/2$ (exact optimum if conjecture holds) |

---

## 3. Primary Track Highlights — `v0.11` (`271-Page Bidirectional Synthesis` + `52-Manuscript HTML Index` + `330 MiB Kit`)

Building on the `745p / 126ch` `v0.10` foundation, **`v0.11`** transfers reverse-direction structural ideas back into the unconditional general lower bound and upgrades **three world records at once**:

1. **Unconditional 2D Unit Square Breaks `2.225` (`U2d`, `plane.sh`):** Retains paired adjacent directions (`2.2250228928` → `2.2250428686` → `2.2250608468`) and harvests **`2,207,946,804` 8-neighborhood negative-slack rebates** across the `820,404,422` positive spatial records (`557.45B` base pairs), pushing the self-contained unconditional full-plane lower bound to **`L_Q ≥ 2.2250968031`** (`Score = 101.3`; direct + polarized exact checks pass across all `5,984` angular triples and `1,024` sectors).
2. **Unconditional 3D Unit Cube Jumps to `> 3.228819467` (`core.sh c`):** Upgrades the 4-slice transfer of `v0.10` to a simultaneous **12-slice / 24-ray** oblique normal certificate (`j22_24_.000005.cert`, `164,608` vertices, `733` normal cells), lifting the unconditional 3D unit-cube surface-area record by `+0.0025176` to **`H²(B) > 3.228819467`** (and conditional `W2c`-coupled 3D cube to `> 3.305679610`).
3. **Pure Exterior Pushed to `> 2.669525800` + 4× Stronger Interior Requirement (`E5`, `core.sh g`):** Dual `-ftrapv` C++17 verification across `104,863` leaves (tight leaf `#52516`, strict remainder `4,224,441,441,885,600`) lifts pure exterior barriers to **`L_ext > 2.669525800`**, forcing any barrier with $L \le U$ to place **`> 0.000131961025`** length inside $Q^\circ$, reach depth **`h = 0.0057252426`**, and maintain a simultaneous convex-hull core **`> 0.000118257307`**.
4. **Bidirectional Structural Upgrades in the Same Volume (`core.sh j p h e m` + `center/exact`):** Clipped Jones 3-way junction **`m(r) > 2.5984059766 r`** (`86.6135%`), `3×3` center square **`> 2.7407340043`**, exact corner patching **`0.477` / `0.545`** with `10⁻²⁹` price bound, internal opposite-edge arc **`≥ 2.3571`**, two distant unit-square holes **`5.32 / (1 + 43/D)`** ($D \ge 600$), half-layer boundary supplement **`> 4/3 + 1.2 × 10⁻⁷`**, and micro-shard density **`ρ > 0.892` arc length `> 1`**.

---

## 4. Companion Track (Reverse-Direction, Structural, Air-Flux / Sensing & Sister-Shape Monographs)

> **Strict Track Separation — Do Not Confuse with the Main Leaderboard:**  
> Companion monographs below study the **reverse / structural side**, **dual air-flux / planar-network & geometric sensing theory**, and the **sister equilateral-triangle problem**. **They do NOT modify the unconditional arbitrary-component lower bound `L_Q ≥ 2.2250968031` (`Latest` = `v0.11-astra-2.2250968031`).**

| Track / Release | Direction & Scope | Headline Theorems | Status |
|---|---|---|---|
| **Primary Track (`Latest`)**<br>[`v0.11-astra-2.2250968031`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.11-astra-2.2250968031) | **Bidirectional Synthesis** — Unrestricted planar $B \subset \mathbb{R}^2$ + 3D unit cube + Pure Exterior `E5` | **$L_Q \ge 2.2250968031$** (`Score = 101.3`), **3D Cube $\mathcal{H}^2(B) > 3.228819467$**, **Pure Exterior $L_{\mathrm{ext}} > 2.669525800$** (interior `> 0.00013196`), clipped tripod `2.5984059766 r`, `3×3` `2.7407340043`, opp-edge `2.3571` (271p + 52-vol HTML Index) | **🏆 `Latest` World Record** |
| **Primary Track (Previous)**<br>[`v0.10-astra-2.2247292490`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.10-astra-2.2247292490) | **745p / 126ch Full Foundation** — Unrestricted planar $B \subset \mathbb{R}^2$ + 3D unit cube | $L_Q \ge 2.2247292490$ (`Score = 101.1`, `557.4B` + `1.115T` spatial double pass) & 3D Cube $\mathcal{H}^2(B) > 3.2263018425$ | **745p / 126ch Foundation** |
| **🏆 Companion #18 (Flagship — Full-Plane 2 Components)**<br>[`companion-two-components-jones-equality-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-two-components-jones-equality-v1.0) | **Full-Plane `≤ 2` Connected Components, Unique Equality & Infinite-Dust Stability** | **Full-plane `≤ 2` components: $\mathcal{H}^1(E) \ge U$ with unique compact equality = Jones**; **infinite-dust stability $L + \frac{3}{2}b \ge U$** (2 compact pieces + arbitrary dust $b$); computer-free $L + b \ge U$ (1 piece + dust); $30^\circ$ projection-window K1; unbounded/non-closed classification $J \setminus \{O\} \subset E, \mathcal{H}^1(E \setminus J) = 0$ | **39p, 18/18 SHA-256 + Dual `twina`/`twinb` (`30,222` records / `15,163` leaves) + `20/20` Negative Controls PASS (`14 s`)** |
| **📚 Companion #17 (667p 18-Volume Grand Finale)**<br>[`companion-anthology-holed-square-18vol-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-18vol-v1.0) | ***The Holed Square* — Complete 18-Volume Anthology (`read/`) + 1-Page Diagram** | Unified cross-linked 667-page / 589-chapter book + 1p diagram (`9 + 2 + 18 + 2 + 9 = 40` vs `48`) + complete `74 MiB` archive bundling all 18 verification kits (`50` outer + `849` nested SHA-256 files + `rebind.py`) | **667p (18 vols), 50 Outer + 849 Nested SHA-256 + 18/18 Kits PASS** |
| **🧭 Companion #16 (Chiral Probe & Exact Flux Solver)**<br>[`companion-chiral-probe-exact-flux-solver-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-chiral-probe-exact-flux-solver-v1.0) | **Collinear $n$-Bubble Chiral Jones Detector, Junction Triangulation & Exact $O(N^4)$ Wall-Disk Solver** — 2 monographs (`row/`, `disklaw/`) | Arbitrary-$n$ collinear chiral Jones detector $f_{E_\pm}(I) = 12|I| - \mathbf{1}_{\{|I|=n\}}(\pm\tau)_+$ (`40` vs `48` at $n=4$); 2-query 3-way junction triangulation (radius `1/2`, exact middle-disk notch `2.526163948…`); **constructive $O(N^4)$ planar dual-graph flux solver** (`700` brute-force cuts, `132/132` exact symbolic agreement); **transcendence-theoretic rational-input differentiability $g'(1) = B_C$** & all-side-length 4-disk theorem | **52p (2 vols), 96/96 SHA-256 + `404` Masks (`< 5e-12`) + `12` Derivative Checks PASS** |
| **📚 Companion #15 (597p 15-Volume Edition)**<br>[`companion-anthology-holed-square-15vol-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-15vol-v1.0) | ***The Holed Square* — Earlier 15-Volume Snapshot** | 597p / 525ch / 15-volume edition (`717` nested SHA-256 files; superseded by 18-volume Companion #17) | **597p (15 vols), 717 SHA-256** |
| **🕸️ Companion #14 (Planar Air Networks & Open Bubbles)**<br>[`companion-open-bubbles-planar-air-networks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-open-bubbles-planar-air-networks-v1.0) | **Open-Bubble Minimal Indistinguishability, Planar Mimicking Networks & $n$-Bubble Synergy** — 2 monographs (`trace/`, `airplanar/`) | Open-bubble inclusion-minimal totally-disconnected indistinguishability + $L+\operatorname{diam}$ witness curve; **exact planar mimicking-network equivalence**; **$n$-bubble Borromean synergy (`524,248` proper subsets, exact $\pi r$ ring drop)**; **Strong Hanani–Tutte planarity of pairwise synergy graphs ($f_{ij} < f_i + f_j$)** + 4-disk square paradox + **sharp $2/3$ $K_5$ distance & non-convexity** | **70p (2 vols), 99/99 SHA-256 + `524,264` Cuts + `8/8` Negative Controls PASS (`< 6 s`)** |
| **🌀 Companion #13 (Air Topology & Curved Paths)**<br>[`companion-air-topology-curved-paths-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-topology-curved-paths-v1.0) | **Swiss-Cheese Air Topology, Curvature Thresholds, Bending Energy & Homotopy Inversion** — 5 monographs (`air/`, `threshold/`, `charge/`, `orient/`, `channel/`) | Totally disconnected near-Jones barriers + 5-peak radial probe; sharp curvature switch $D_E(B)$ + ultrametric law + arbitrary codimension; additive $L^p$ bending energy & atomless Cantor distribution; full-circle directional inverse characterization; **exact prescribed minimal length $T > U$ with $C^\infty$ penetrability & exterior homotopy inversion** | **187p (5 vols), 225/225 SHA-256 + All 5 Kits PASS (`3.33 s`)** |
| **💨 Companion #12 (Air Flux & Decidability)**<br>[`companion-air-flux-decidability-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-flux-decidability-v1.0) | **Bubble Inner Walls, Air-Flux Wall Recognition & Finite-Query Decidability** — 4 monographs (`skin/`, `airflow/`, `watch/`, `joint/`) | Sharp $L \le S \le \frac{\pi}{2}L$ & scale-corrected diameter recovery; `2:1` half-flux support recovery + $\frac{\pi\sqrt{17}}{16}$ length constant + bubble cost $\kappa\sum P \le \Delta + g$; exact finite-query complexity $\lceil(n-k+1)/2\rceil$ & near-optimal infinite-wall undecidability even with exact real flux; **finite-halting exact-flux decidability for finite straight segments + sharp 5-rod 3-state counterexample (`L = 7/2`)** | **164p (4 vols), 198/198 SHA-256 + All 4 Kits PASS (`~37 s`)** |
| **🔷 Companion #11 (Corner Patching & Varifolds)**<br>[`companion-center-square-corners-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-center-square-corners-v1.0) | **Center Square, Four-Corner Patches, `3×3` Middle Square & Exterior Blade Varifolds** (`patches/`) | Exact radial optimum $R(t) = 2\sqrt{2}(1-t)$ for $t \ge 55\%$ full-plane / $48.2\%$ interior + computer-free arbitrary convex polygon theorem; **`3×3` middle square $R_{\mathrm{out}}(1/3) > 1.98861820$ (total `> 2.65528 > U`, upgraded to `> 2.7407340043` in `v0.11`)**; exact thin-gap exterior blade limit (`7.52549`) | **51p / 48ch, 65/65 SHA-256 + Dual `linear_a`/`linear_b` & `verify`/`second` (`320 s`)** |
| **🎯 Companion #10 (Rigidity & Integrality)**<br>[`companion-jones-rigidity-integer-intersections-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-rigidity-integer-intersections-v1.0) | **Jones `6.4°` Rigidity, Dual-Arm Patching & Integer-Intersection Separation** — 4 monographs (`cone/`, `split/`, `duet/`, `axis/`) | **`6.4°` 4-arm cone rigidity** (`434,762` triangles, `12.17M` sextic coeffs, unique Jones equality); **`O(e³)` fractional fog (`M ≤ 13d^{2/3}`) vs `Ω(e²)` real barriers (`M ≤ 22d`)** + directionless photo gap `≥ e/100,000`; **uncapped dual-slanted (`≥ 1.0001×`) & dual-vertical (`≥ (1+10⁻⁸)×`)** external patching | **112p (4 vols), 137 SHA-256 + All 4 Dual/Exact Verifiers + `50/50` Negative Controls PASS (`~221 s`)** |
| **🏆 Companion #9 (Sister SOTA + Equivalence)**<br>[`companion-equilateral-triangle-1.600-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-equilateral-triangle-1.600-v1.0) | **Unrestricted Equilateral Triangle + Jones 3-Way Junction** — Full-plane triangle record & 6-way equivalence | **`b_△ ≥ 1.600036960`** (vs. `1.54` preprint; sharp non-convex angular extremal + square cubic bound $2d^2+\frac{4}{3}d^3$ + clipped tripod $\ge 2.771345 r$); **6-way equivalence: any triangle beats Steiner tree $\iff$ linear savings at Jones junction** + conditional $G \le \frac{9\sqrt{3}}{2}r^2 + O(r^3)$ | **42p + 30p, 53+38 SHA-256 + Dual `-ftrapv` (`687.4M` & `2.095B` nodes, `245 s`) + `11/11` & `110/110` Controls** |
| **🏆 Companion #8 (Pure Exterior Proof II)**<br>[`companion-pure-exterior-2.6671-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-2.6671-v1.0) | **ALL Pure Exterior Barriers $B \cap Q^\circ = \varnothing$ (Projective Checkerboard)** | **$L_{\mathrm{ext}} > 2.6671 > 8/3 > U$** (upgraded to **`> 2.669525800`** in `v0.11` `E5`); mandatory interior length `> 0.000033426747` (now `> 0.000131961025`); leaked measure `M > 0.000037`; multi-hole sharing `106η` / `38.2η` | **45p / 40ch, 55/55 SHA-256 + Dual `-ftrapv` C++17 + `8/8` Mutation Tests (`~101 s`)** |
| **🏆 Companion #7 (Pure Exterior Proof I)**<br>[`companion-pure-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-v1.0) | **ALL Pure Exterior Barriers $B \cap Q^\circ = \varnothing$ (Lipschitz Green's Theorem)** | **$L + 6\,900\,000\,\varepsilon > 2.6431 > U$**; pure exterior $\mathcal{H}^1(B) > 2.6431$; mandatory interior mass $\varepsilon > 6.00 \times 10^{-10}$; simultaneous core $\mathcal{H}^1(F) > 4 \times 10^{-10}$ | **12p + 1p Note, 3 Independent Verifiers (`8.77M` & `8.65M` boxes, `20 s`)** |
| **Companions #1–#6**<br>[`#1`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0) · [`#2`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0) · [`#3`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-boundary-blades-exterior-v1.0) · [`#4`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-shells-ellipses-v1.0) · [`#5`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-chords-overhang-v1.0) · [`#6`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-all-convex-shells-v1.0) | **Early Reverse-Direction Progression** | `#1` Local `d³` junction (`3.964389 d³`); `#2` Anti-fog & trunks ($L \ge 4$, $H \ge 8-3L$); `#3` Boundary blades & disk exteriors (`> 2.76790`); `#4` Convex shells & ellipses (`> 2.71`); `#5` `0.35` trees & half-strips (`> 2.7048`); `#6` ALL convex shells (`> 2.64`, `3,657` nodes) | **All locally verified (`291p` total across 6 volumes)** |

---

## 5. Downloads & Independent Verification

### 🏆 Primary Track (`v0.11-astra-2.2250968031` — `Latest` World Record)

Attached under **Releases → `v0.11-astra-2.2250968031`**:
- `Bidirectional-Synthesis-and-New-Lower-Bounds-271p-v0.11.pdf` (`17.9 MiB`, 271 pages)
- `Bidirectional-Proof-Index-v0.11.html` (`821 KiB`, offline 52-manuscript cross-reference index)
- `Bidirectional-Verification-Kit-v0.11.zip.partaa` – `.partah` (`8` split parts, `330.1 MiB` total, `337` SHA-256 verified files)

```bash
cat Bidirectional-Verification-Kit-v0.11.zip.part* \
  > Bidirectional-Verification-Kit-v0.11.zip

shasum -a 256 Bidirectional-Synthesis-and-New-Lower-Bounds-271p-v0.11.pdf \
  Bidirectional-Proof-Index-v0.11.html \
  Bidirectional-Verification-Kit-v0.11.zip
# Expected 271p PDF SHA-256:  c28b8398d79b8c0e242de1652b0a96f2fff35a118b2b491bdd29ac669ff73ae5
# Expected HTML Index SHA-256: 64d83e32a8b3e99a0ef218327ab8b6a7c660860704587e1bba811a4850bd1ebf
# Expected ZIP SHA-256:       7e9072e25c6d2603aa03f12d5749a45f4fb5371026fd0a2abd09837ede80fcdc

unzip Bidirectional-Verification-Kit-v0.11.zip -d barrier_v011
cd barrier_v011/bridge && shasum -a 256 -c SHA256SUMS
sh core.sh c j e p h m g i    # 3D cube > 3.228819467, E5 > 2.669525800, tripod, 3x3, opp-edge, M4
sh plane.sh small             # U2 -> U2d unconditional 2D endpoints (>= 2.2250968031)
```

### 🏆 Companion #18 (`companion-two-components-jones-equality-v1.0` — Full-Plane 2 Components `= U`)
Attached under **Releases → `companion-two-components-jones-equality-v1.0`**:
- `Two-Connected-Components-and-Jones-Equality-39p-v1.0.pdf` (`3.3 MiB`) + Verification Kit (`3.3 MiB`; `18/18` SHA-256 + `python3 -I verify.py` in `~14 s`).

### 📚 Full 745p Foundation (`v0.10`) & 18-Volume Anthology (`#17`)
- **`v0.10-astra-2.2247292490`:** `Square-Barrier-Monograph-745p-v0.10.pdf` (745p / 126ch) + 21p Addendum + 5-part `217 MiB` kit.
- **`companion-anthology-holed-square-18vol-v1.0`:** `The-Holed-Square-18-Volume-Anthology-667p-v1.0.pdf` + 1p diagram (`40` vs. `48`) + 2-part `74 MiB` kit (`849` nested SHA-256 files).

---

## 6. Roadmap & Citation

- **🏆 Primary Track `v0.11` (`Latest`):** Unconditional 2D **`L_Q ≥ 2.2250968031`** (`Score = 101.3`), unconditional 3D unit cube **`H²(B) > 3.228819467`**, and pure exterior **`L_ext > 2.669525800`** (mandatory interior **`> 0.000131961025`**).
- **🏆 Solved Subproblem — Full-Plane Two-Connected-Component Jones Theorem:** Companion #18 proves $\mathcal{H}^1(E) \ge U$ with unique compact equality = Jones in all of $\mathbb{R}^2$ plus infinite-dust stability $L + \frac{3}{2}b \ge U$.
- **✅ Sister-Problem Record & 18-Volume Companion Library:** Companion #9 (`b_△ ≥ 1.600036960`) and Companion #17 (667p / 18-volume Grand Collected Edition, `849` nested verified files).

### How to Cite
Use GitHub's **"Cite this repository"** button (powered by [`CITATION.cff`](CITATION.cff)) or cite the specific release tag and its exact SHA-256 verification kit.
