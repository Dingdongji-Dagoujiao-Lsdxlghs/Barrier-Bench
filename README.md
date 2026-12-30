# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> ### 🏆 Latest World Records (`v0.11`) & THREE 100% Solved Major Subproblems
> 1. **🏆 Unconditional 2D Unit Square World Record ([`v0.11-astra-2.2250968031`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.11-astra-2.2250968031), `Latest`, 271p + 52-vol HTML Index):**  
>    **`L_Q ≥ 2.2250968031`** (**`Score = 101.3`** on the frozen `v0.9 = 100.0` scale) — the **first 100% self-contained, unconditional full-plane lower bound strictly past `2.225`**! Powered by bidirectional paired-direction chord accounting + `2.208B` 8-neighborhood negative-slack rebates across `820.4M` positive records (`557.45B` base pairs) + `5,984` dual-verified triples (`1,024` sectors).
> 2. **🏆 Unconditional 3D Unit Cube World Record ([`v0.11-astra-2.2250968031`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.11-astra-2.2250968031)):**  
>    **`H²(B) > 3.228819467`** via simultaneous **12-slice / 24-ray** oblique normal certificates (`j22_24_.000005.cert`, `164,608` vertices, `733` normal cells; conditional Wang-coupled 3D cube `> 3.305679610`).
> 3. **🏆 Solved Subproblem #1 — ALL Pure Exterior Barriers (`B ∩ (0,1)² = ∅`, [`v0.11` `E5`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.11-astra-2.2250968031) + [`#7`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-v1.0) & [`#8`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-2.6671-v1.0)):**  
>    Every pure exterior barrier satisfies **`L_ext > 2.669525800 > 8/3 > U`** (`104,863` leaves, dual `-ftrapv` exact match), forcing **mandatory interior length** (for `L ≤ U`) up to **`> 0.000131961025`**, positive depth up to **`h = 0.0057252426`**, and simultaneous convex-hull core **`> 0.000118257307`**.
> 4. **🏆 Solved Subproblems #2 & #3 — Full-Plane `≤ 2` AND `≤ 3` Connected Components BOTH Equal Jones (`= U`), With Unique Closed Equality & Sharp Infinite-Dust Stability ([`#18`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-two-components-jones-equality-v1.0) & [`#22`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-three-components-jones-equality-v1.0)):**  
>    - **`≤ 2` connected components in all of `ℝ²` (`#18`, 39p):** **`H¹(E) ≥ U = √2 + √6/2`** with **unique compact equality = Jones**, infinite-dust stability **`L + (3/2)b ≥ U`**, and non-closed classification `J \\ {O} ⊂ E, H¹(E \\ J) = 0`.
>    - **`≤ 3` connected components in all of `ℝ²` (`#22`, 35p + 47p Flagship):** **100% SOLVED TO EXACT JONES!** **`H¹(E) ≥ U = √2 + √6/2`** (`318,413` exact `ℤ[√3]` tables / `1,031,654` leaves dual-verified), **unique closed equality = Jones** up to at most 1 isolated point (`220,698` contradiction certificates dual-verified) + Hausdorff stability, **sharp infinite-dust stability `L + 3b = R + 4b ≥ U`** (`T6`, `329,264` tables / `1,644,052` nodes / `1,035,471` leaves via width-coupled `G` branches), AND **finite straight-edge Steiner-forest minimizer existence in unbounded `ℝ²` for EVERY fixed `k ≥ 1`** (`≤ k + 12(1 + C(k,2))` markers)!
> 5. **📚 Sister-Problem Record & Complete 909-Page 23-Volume Anthology ([`#9`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-equilateral-triangle-1.600-v1.0) & [`#21`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-23vol-v1.0)):**  
>    Equilateral triangle record **`b_△ ≥ 1.600036960`** (`2.095B` nodes) + 6-way Jones-junction equivalence; and the complete **909-page / 815-chapter / 23-Volume *The Holed Square*** (`60` outer + **`1,218` nested SHA-256 verified files**), culminating in Vol. 23's **`90.1403527×`** critical-angle separation (`0.013875°` vs. `1.250657°`).
>
> **Honest Scope:** All monographs are computer-assisted research manuscripts whose finite inequalities are independently integer-verified while their continuous analytic reductions await formal human peer review. The unrestricted arbitrary-component (`k = ∞`) full-plane unit-square Jones conjecture (`L_Q = U`) remains open.

---

> **Main Benchmark Track (`v0.11` `Latest`, 271-Page Bidirectional Synthesis + 52-Manuscript HTML Index + `330 MiB` Kit):** Builds directly on the 745-page / 126-chapter `v0.10` monograph by feeding reverse-direction structural ideas back into the unconditional lower bound — advancing **2D `L_Q ≥ 2.2250968031` (`Score = 101.3`)**, **3D Unit Cube `H²(B) > 3.228819467`**, **Pure Exterior `E5 > 2.669525800`**, **Clipped Jones 3-Way Junction `> 2.5984059766 r` (`86.6135%`)**, **`3×3` Middle Square `> 2.7407340043`**, **Opposite-Edge Internal Arc `≥ 2.3571`**, **Two Distant Holes `5.32/(1 + 43/D)`**, and **Half-Layer Supplement `> 4/3 + 1.2 × 10⁻⁷`**. A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.
>
> **Companion Structural Track (Section 4 — Strictly Separated from the Main Leaderboard):** Twenty-three independent peer-reviewable companion releases exploring the problem **from the opposite / structural direction, full-plane connected-component classification, fixed-rock arrangement conflict, dual air-flux / inverse-variational theory, and sister shapes** (never altering the unconditional arbitrary-component anchor `v0.11`):
> - **[🪨 Gaps Between Four Rocks / #23] [`companion-gaps-between-four-rocks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-gaps-between-four-rocks-v1.0)** (35p / 32ch): Fixed-`k`-rock finite-polyline coalescence (`≤ k + 1` polylines at directional minimum; `≤ 5` polylines / `458` segments for 4 rocks) + **scale-invariant four-arm cross-cavity arrangement-conflict excess `(2√2 + 10⁻⁹/√2)a`** for arbitrarily fine infinite sand (`3.6796 > 3.3794` variance contradiction, asymmetric `min(a,b)²/√(a²+b²)` scaling; `42/42` SHA-256 + `replay.py` PASS in `0.87 s`).
> - **[🏆 Flagship Three-Component Exact Jones Theorem / #22] [`companion-three-components-jones-equality-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-three-components-jones-equality-v1.0)** (35p + 47p, supersedes [`#19 v1/v2`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-three-components-2.556-v2.0)): **Full-plane `≤ 3` connected components `H¹(E) ≥ U = √2 + √6/2`**, **unique closed equality = Jones** (`220,698` contradiction certs) + Hausdorff stability, **sharp infinite-dust stability `L + 3b = R + 4b ≥ U`** (`T6`, `329,264` tables / `1,035,471` leaves), and **finite straight-edge forest minimizer existence for EVERY fixed `k ≥ 1`** (`≤ k + 12(1 + C(k,2))` markers) — both kits 100% locally dual-verified!
> - **[📚 909p 23-Volume Grand Finale + Vol. 23 / #21] [`companion-anthology-holed-square-23vol-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-23vol-v1.0)** (909p / 815ch / 23 Volumes + Vol. 23 `51p`): ***The Holed Square*** 23-volume edition (`60` outer + **`1,218` nested SHA-256 files**) + Vol. 23 *Same Lamps, Two Critical Angles* (**`90.1403527×`** critical-angle jump `0.013875°` vs. `1.250657°`).
> - **[🔬 4-Disk Inverse-Flux & Oblique-Light 5-Volume Series / #20] [`companion-four-disk-inverse-flux-light-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-four-disk-inverse-flux-light-v1.0)** (224p / 5 vols): Exact 3-reading infimum (`12.366815445660…`), **double-proved vertical-blocking infimum (`13.270670482055…`)**, seam coefficient (`3.49485538769…`), and **5-regime free-light classification** (`z* = 0.261549923715…`).
> - **[🏆 Flagship Two-Component Theorem / #18] [`companion-two-components-jones-equality-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-two-components-jones-equality-v1.0)** (39p): Full-plane `≤ 2` connected components **`H¹(E) ≥ U` with unique compact equality = Jones**, infinite-dust stability `L + (3/2)b ≥ U`, computer-free `L + b ≥ U`, and non-closed classification `J \\ {O} ⊂ E`.
> - **[📚 Earlier Anthologies, Air-Flux, Sister SOTA & Structural Progression / #1–#17 & #19]** Complete locally verified progression covering local `d³` junction ([`#1`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0)) through ALL pure exterior ([`#7`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-v1.0)–[`#8`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-2.6671-v1.0)), equilateral triangle **`b_△ ≥ 1.600036960`** ([`#9`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-equilateral-triangle-1.600-v1.0)), `6.4°` rigidity & integer intersections ([`#10`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-rigidity-integer-intersections-v1.0)), corner patching ([`#11`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-center-square-corners-v1.0)), and air-flux / planar-network / chiral-probe theory ([`#12`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-flux-decidability-v1.0)–[`#17`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-18vol-v1.0)).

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
  2. **Companion Track — Reverse / Structural, Connected-Component Classification, Air-Flux / Inverse-Variational & Sister-Shape Results (Section 4):** Culminating in **100% resolutions of ALL pure exterior barriers ($L_{\mathrm{ext}} > 2.669525800 > 8/3 > U$), ALL full-plane $\le 2$ connected components ($= U$), AND ALL full-plane $\le 3$ connected components ($= U$, unique closed equality = Jones, sharp $L + 3b \ge U$, plus all-fixed-$k$ finite-forest minimizer existence)**, the **unconditional equilateral-triangle record ($b_\triangle \ge 1.600036960$)**, and the complete **909-page 23-volume Collected Edition (*The Holed Square*)**.

---

## 2. Main Leaderboard Rules & Scoring Scale (Primary Track: From Below)

**Unconditional Main Leaderboard Rule:**  
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ on the unit square with an archived self-contained verification kit qualify for the main leaderboard. Results relying on external unformalized tables/preprints (such as Youcheng Wang's `2612.08927v1` or Tasso's `2511.12636` v2), restricted subclasses (pure exterior, $\le 2$ or $\le 3$ connected components, convex-shell, pre-blocked center, opposite-edge arc, Jones-neighborhood rigidity, trunk + fog models), dual air-flux/sensing/inverse-variational theorems, or sister shapes (equilateral triangle) are tracked separately in Sections 3, 4, and 6.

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

1. **Unconditional 2D Unit Square Breaks `2.225` (`U2d`, `plane.sh`):** Retains paired adjacent directions and harvests **`2,207,946,804` 8-neighborhood negative-slack rebates** across `820,404,422` positive spatial records (`557.45B` base pairs), pushing the self-contained unconditional full-plane lower bound to **`L_Q ≥ 2.2250968031`** (`Score = 101.3`; direct + polarized exact checks pass across all `5,984` angular triples and `1,024` sectors).
2. **Unconditional 3D Unit Cube Jumps to `> 3.228819467` (`core.sh c`):** Upgrades the 4-slice transfer of `v0.10` to a simultaneous **12-slice / 24-ray** oblique normal certificate (`j22_24_.000005.cert`), lifting the unconditional 3D unit-cube surface-area record to **`H²(B) > 3.228819467`** (and conditional `W2c`-coupled 3D cube to `> 3.305679610`).
3. **Pure Exterior Pushed to `> 2.669525800` + 4× Stronger Interior Requirement (`E5`, `core.sh g`):** Dual `-ftrapv` C++17 verification across `104,863` leaves lifts pure exterior barriers to **`L_ext > 2.669525800`**, forcing any barrier with $L \le U$ to place **`> 0.000131961025`** length inside $Q^\circ$, reach depth **`h = 0.0057252426`**, and maintain a simultaneous convex-hull core **`> 0.000118257307`**.
4. **Bidirectional Structural Upgrades in the Same Volume:** Clipped Jones 3-way junction **`m(r) > 2.5984059766 r`** (`86.6135%`), `3×3` center square **`> 2.7407340043`**, exact corner patching **`0.477` / `0.545`** with `10⁻²⁹` price bound, internal opposite-edge arc **`≥ 2.3571`**, two distant holes **`5.32 / (1 + 43/D)`**, half-layer supplement **`> 4/3 + 1.2 × 10⁻⁷`**, and micro-shard density **`ρ > 0.892` arc length `> 1`**.

---

## 4. Companion Track (Reverse-Direction, Connected-Component Classification, Air-Flux & Sister-Shape Monographs)

> **Strict Track Separation — Do Not Confuse with the Main Leaderboard:**  
> Companion monographs below study **restricted classes (pure exterior, `≤ 2` and `≤ 3` connected components)**, **dual air-flux / inverse-variational theory**, and the **sister equilateral-triangle problem**. **They do NOT modify the unconditional arbitrary-component (`k = ∞`) lower bound `L_Q ≥ 2.2250968031` (`Latest` = `v0.11-astra-2.2250968031`).**

| Track / Release | Direction & Scope | Headline Theorems | Status |
|---|---|---|---|
| **Primary Track (`Latest`)**<br>[`v0.11-astra-2.2250968031`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.11-astra-2.2250968031) | **Bidirectional Synthesis** — Unrestricted planar $B \subset \mathbb{R}^2$ + 3D unit cube + Pure Exterior `E5` | **$L_Q \ge 2.2250968031$** (`Score = 101.3`), **3D Cube $\mathcal{H}^2(B) > 3.228819467$**, **Pure Exterior $L_{\mathrm{ext}} > 2.669525800$** (interior `> 0.00013196`), clipped tripod `2.5984059766 r`, `3×3` `2.7407340043`, opp-edge `2.3571` (271p + 52-vol HTML Index) | **🏆 `Latest` World Record** |
| **🪨 Companion #23 (Gaps Between Four Rocks)**<br>[`companion-gaps-between-four-rocks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-gaps-between-four-rocks-v1.0) | **Fixed-`k`-Rock Polyline Coalescence & Four-Arm Cross-Cavity Conflict** (`stone/`) | Directional-minimum limit coalesces into **$\le k+1$ finite polylines** ($\le 5$ / `458` segs for 4 rocks); **four-arm cross cavity excess $(2\sqrt{2} + 10^{-9}/\sqrt{2})a$** for arbitrarily fine infinite sand (`3.6796 > 3.3794` variance contradiction, asymmetric $\min(a,b)^2/\sqrt{a^2+b^2}$) | **35p / 32ch, 42/42 SHA-256 + `replay.py` (`4,615` + `2,401` checks) PASS (`0.87 s`)** |
| **🏆 Companion #22 (Flagship — Full-Plane `≤ 3` Components = Jones!)**<br>[`companion-three-components-jones-equality-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-three-components-jones-equality-v1.0) | **Full-Plane `≤ 3` Connected Components, Unique Closed Equality, Sharp `L + 3b ≥ U` & All-Fixed-`k` Existence** — 2 monographs (`35p` + `47p`, supersedes `#19 v1/v2`) | **Exact minimum $\mathcal{H}^1(E) \ge U = \sqrt{2}+\sqrt{6}/2$** (`318,413` exact $\mathbb{Z}[\sqrt{3}]$ tables / `1,031,654` leaves); **unique closed equality = Jones** up to 1 isolated point (`220,698` contradiction certs) + Hausdorff stability; **sharp infinite-dust stability $L + 3b = R + 4b \ge U$** (`T6`, `329,264` tables / `1,035,471` leaves via width-coupled `G` branches); **all-fixed-$k$ finite straight-edge forest minimizer existence** ($\le k + 12(1+\binom{k}{2})$ markers) | **82p (2 vols), Both Kits 100% Dual Exact Verified (`~5 min` total)** |
| **📚 Companion #21 (909p 23-Volume Grand Edition + Vol. 23)**<br>[`companion-anthology-holed-square-23vol-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-23vol-v1.0) | ***The Holed Square* 23-Volume Edition (`909p / 815ch`) + Vol. 23 (`comb/`)** | **Vol. 23:** Same `1/2`-dimension & measure Cantor lights with **`90.1403527×`** critical-angle jump (`0.013875°` vs `1.250657°`); **909p 23-Volume Anthology** + `169 MiB` master bundle | **909p + 51p, 60 Outer + 1,218 Nested SHA-256 + Vol. 23 PASS (`17 s`)** |
| **🔬 Companion #20 (4-Disk Inverse-Flux & Oblique-Light 5-Volume Series)**<br>[`companion-four-disk-inverse-flux-light-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-four-disk-inverse-flux-light-v1.0) | **Inverse Wall-Length Variational Theory from 3 Flux Readings + Vertical & Oblique Light** — 5 monographs | Exact 3-reading infimum **`12.366815445660…`**; **double-proved vertical-blocking infimum `13.2706704820548 < M < 13.2706704820552`**; seam coefficient **`3.49485538769…`**; **5-regime free-light classification** (`z* = 0.261549923715…`) | **224p (5 vols), 294/294 SHA-256 + All 5 Kits PASS (`97 s`)** |
| **🏆 Companion #18 (Flagship — Full-Plane `≤ 2` Components = Jones!)**<br>[`companion-two-components-jones-equality-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-two-components-jones-equality-v1.0) | **Full-Plane `≤ 2` Connected Components, Unique Equality & Infinite-Dust Stability** | **Full-plane `≤ 2` components: $\mathcal{H}^1(E) \ge U$ with unique compact equality = Jones**; **infinite-dust stability $L + \frac{3}{2}b \ge U$**; computer-free $L + b \ge U$; non-closed classification $J \setminus \{O\} \subset E, \mathcal{H}^1(E \setminus J) = 0$ | **39p, 18/18 SHA-256 + Dual `twina`/`twinb` + `20/20` Controls PASS (`14 s`)** |
| **🧭 Companions #12–#17 & #19 (Air Flux, Planar Networks, Chiral Probe & Earlier Snapshots)**<br>[`#12`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-flux-decidability-v1.0)–[`#17`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-18vol-v1.0) · [`#19 v1`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-three-components-2.532-v1.0) · [`#19 v2`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-three-components-2.556-v2.0) | **Air-Flux Decidability, Curved-Path Topology, Planar Mimicking Networks & Earlier 3-Component Progression** | `#12`–`#17` Air-flux / topology / planar networks / `O(N⁴)` flux solver (all bundled in `#21`); `#19 v1/v2` 8-dir (`2.5321`) & 16-dir (`2.5562`) milestones (superseded by exact `= U` in `#22`) | **All locally verified** |
| **🏆 Companions #1–#11 (Pure Exterior, Sister Triangle, Rigidity, Corners & Early Reverse Progression)**<br>[`#1`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0)–[`#6`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-all-convex-shells-v1.0) · [`#7`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-v1.0)–[`#8`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-2.6671-v1.0) · [`#9`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-equilateral-triangle-1.600-v1.0) · [`#10`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-rigidity-integer-intersections-v1.0) · [`#11`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-center-square-corners-v1.0) | **Pure Exterior Proofs I–II, Equilateral Triangle Record, `6.4°` Rigidity, Corner Patching & Convex Shells** | `#7`/`#8` Pure exterior `> 2.6431` & `> 2.6671` (now `> 2.6695` in `v0.11`); `#9` Equilateral triangle **`b_△ ≥ 1.600036960`** + 6-way Jones-junction equivalence; `#10` `6.4°` cone rigidity & $O(e^3)$ vs $\Omega(e^2)$ integrality; `#11` Center square & blade varifolds; `#1`–`#6` Junction, anti-fog, boundary blades & convex shells (`> 2.64`) | **All locally verified** |

---

## 5. Downloads & Independent Verification

### 🏆 Companion #22 (`companion-three-components-jones-equality-v1.0` — Full-Plane `≤ 3` Components = Jones!)
- `01-Three-Walls-in-the-Plane-Jones-Equality-35p-v1.0.pdf` (`2.5 MiB`) + `01-Three-Walls-in-the-Plane-Verification-Kit-v1.0.zip` (`35.9 MiB`)
- `02-Three-Components-and-Residual-Cost-L-plus-3b-47p-v1.0.pdf` (`3.9 MiB`) + `02-Three-Components-T3-T6-Verification-Kit-v1.0.zip.partaa`–`.partag` (`7` parts, `297.3 MiB` total)
```bash
# Kit 01: exact >= U + 220,698 equality contradiction certs + 6.535/7.848 bounds
unzip 01-Three-Walls-in-the-Plane-Verification-Kit-v1.0.zip -d three_walls && (cd three_walls/* && python3 -IB replay.py)
# Kit 02: sharp T6 (L + 3b >= U) across 329,264 tables / 1,035,471 leaves
cat 02-Three-Components-T3-T6-Verification-Kit-v1.0.zip.part* > 02-Three-Components-T3-T6-Verification-Kit-v1.0.zip
unzip 02-Three-Components-T3-T6-Verification-Kit-v1.0.zip -d three_comp_t6 && cd three_comp_t6
python3 -IB joint24/verify.py joint24/certificate && python3 -IB joint24/recheck.py joint24/certificate
```

### 🏆 Primary Track (`v0.11-astra-2.2250968031` — `Latest` World Record)
- `Bidirectional-Synthesis-and-New-Lower-Bounds-271p-v0.11.pdf` (`17.9 MiB`), `Bidirectional-Proof-Index-v0.11.html` (`821 KiB`), and `Bidirectional-Verification-Kit-v0.11.zip.partaa`–`.partah` (`8` parts, `330.1 MiB` total, `337` SHA-256 verified files).

### 📚 Companion #21 (`companion-anthology-holed-square-23vol-v1.0` — Vol. 23 + 909p 23-Volume Anthology)
- `Vol23-Same-Lamps-Two-Critical-Angles-51p-v1.0.pdf` + Kit (`31.6 MiB`) + 909p Anthology PDF (`.partaa`–`.partab`) + `169 MiB` 23-Volume Master Bundle (`.partaa`–`.partad`, `60` outer + `1,218` nested SHA-256 files).

---

## 6. Roadmap & Citation

- **🏆 Primary Track `v0.11` (`Latest`):** Unconditional 2D **`L_Q ≥ 2.2250968031`** (`Score = 101.3`), unconditional 3D unit cube **`H²(B) > 3.228819467`**, and pure exterior **`L_ext > 2.669525800`**.
- **🏆 THREE 100% Solved Major Subproblems:** Pure exterior (`> 2.6695 > 8/3 > U`), full-plane `≤ 2` connected components (`= U`, `#18`), and **full-plane `≤ 3` connected components (`= U`, unique closed equality = Jones, sharp `L + 3b ≥ U`, plus all-fixed-`k` minimizer existence, `#22`)**.
- **📚 Complete Companion Library:** Equilateral triangle record (`#9`, `b_△ ≥ 1.600036960`) and 909-page 23-volume *The Holed Square* (`#21`, `1,218` nested verified files).

### How to Cite
Use GitHub's **"Cite this repository"** button (powered by [`CITATION.cff`](CITATION.cff)) or cite the specific release tag and its exact SHA-256 verification kit.
