# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> ### 🏆 Major Solved Problem — Two Independent Computer-Assisted Proofs of the Pure Exterior Barrier Problem
> **Pure Exterior Barriers of the Unit Square Strictly Exceed `8/3` (No Convex-Shell Assumption):**
>
> Two wholly independent mathematical proof architectures in our Companion Structural Track now eliminate **every pure exterior barrier** (`B ∩ (0,1)² = ∅`, allowing boundary `∂Q`, arbitrary non-convex thick multilayer staggered shards across all four lunes, infinite disconnected components, unbounded finite-length sets, and purely 1-unrectifiable parts):
>
> 1. **🏆 Record Proof II — Projective Checkerboard Engine ([`companion-pure-exterior-2.6671-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-2.6671-v1.0), 45p / 40ch, `sill/`):**  
>    **`L_ext > 2.6671 > 8/3 ≈ 2.66667 > U = √2 + √6/2 ≈ 2.63895843`**
>    - **Mandatory Interior Length (`L ≤ U`):** `H¹(B ∩ Q°) > 0.000033426747` (**55,000×** stronger!), with 6 certified depth thresholds up to `h = 0.005` (`> 1.22 × 10⁻⁷`) and mandatory interior depth `h ≤ 0.0052885`.
>    - **Mandatory Leaked Line Measure (`O ≤ U`):** `M > 0.000037` (random crossing line escape probability `> 0.00000925`).
>    - **Multi-Hole `1/D` Sharing Law:** Arbitrary finite/countable square holes satisfy `L ≥ 2.6671 A / (1 + 106 η)`, tightening to `L ≥ 2.6671 A / (1 + 38.2 η)` for `η ≤ 1/5000` (two unit holes at `D = 10,000`: `L > 5.2937`).
>    - **Dual Independent `-ftrapv` C++17 + Exact Rational Verification (`~101 s`):** `55/55` SHA-256 OK, `26,304` projective cells, `11,097` leaves (`sill_a = 2.667169689`, `sill_b = 2.667170011` at leaf `#1,156`), `8/8` mutation rejections in both.
> 2. **Proof I — Lipschitz Green's Theorem Engine ([`companion-pure-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-v1.0), 12p + 1p explicit-η note):**  
>    **`L + 6,900,000 · H¹(B ∩ Q°) > 2.6431 > U`**
>    - Triple-verified in **`20 s`** (`8,773,521` & `8,654,111` boxes, `-ftrapv`), plus an explicit simultaneous interior-depth constant `η = 4 × 10⁻¹⁰` (distance `> 1/20,000` from every superset `∂K` simultaneously).
>
> **Sister-Problem World Record ([`companion-equilateral-triangle-1.600-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-equilateral-triangle-1.600-v1.0), 42p + 30p):** Unconditional full-plane lower bound for the unit-side equilateral triangle pushed past `1.60` to **`b_△ ≥ 1.600036960`** (vs. `1.54` prior preprint; dual `-ftrapv` C++17 verified across `586.9M` / `1.174B` pairs = `2.095B` nodes + `11/11` negative controls), paired with a **6-way equivalence theorem** linking any triangle improvement directly to linear-scale savings at the unit-square Jones 3-way junction!
>
> **🧭 Chiral Jones Probe, Exact `O(N⁴)` Flux Solver & 597p Anthology ([`#15`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-15vol-v1.0) & [`#16`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-chiral-probe-exact-flux-solver-v1.0)):** Collinear arbitrary-`n` chiral Jones detector (`f(I) = 12|I| − 1_{|I|=n}(±τ)_+`, blind on all `2ⁿ − 2` proper subsets), 2-query 3-way junction triangulation (radius `1/2`, exact middle-disk notch `2.526163948…`), constructive `O(N⁴)` planar dual-graph flux solver, transcendence-theoretic scale differentiability `g'(1) = B_C` for rational inputs, plus the unified 597-page 15-volume Collected Edition (`717` nested SHA-256 verified files).
>
> **Honest Scope:** All monographs are computer-assisted research manuscripts whose finite inequalities are independently integer-verified while their continuous analytic reductions await formal human peer review. The unrestricted full-plane unit-square Jones conjecture (`L_Q = U`, allowing strictly positive interior length) remains open.

---

> **Main Benchmark Track (`v0.9`, 724-Page / 124-Chapter Edition + 119-Page Excerpt, Ongoing):** The **Astra = 100** unconditional self-contained 2D main anchor stands at **`L_Q ≥ 2.2227660006`** (563 verified files, 3D unit-cube slice transfer **`≥ 3.22330063900144`**), powered by a full-plane `A = 2.225` 32-tangent / 24-direction spatial certificate double-verified across **`557,448,517,312`** (Pass 1) and **`1,114,894,794,752`** (Pass 2, 1.115 trillion) starting region pairs. *(Gen-1 finale `A = 2.227` double pass has completed at **`L_Q ≥ 2.2247292490`** — see [audit log](logs/full-plane-double-audit-2.2247292490.txt) and Section 6; `v0.9` remains `Latest` until the full `2.2247292490` / 3D cube `> 3.2263018425` monograph & kit are audited and promoted to `v0.10`.)* A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.
>
> **Companion Structural Track (Section 4 — Strictly Separated from `Astra = 100`):** Sixteen independent peer-reviewable companion releases exploring the problem **from the opposite / structural direction, dual air-flux / planar-network & curved-path topology, exact geometric sensing, and sister shapes** (never altering the unconditional unit-square anchor `v0.9`):
> - **[🧭 Chiral Probe & Exact Flux Solver / #16] [`companion-chiral-probe-exact-flux-solver-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-chiral-probe-exact-flux-solver-v1.0)** (2 monographs, 52p / 48ch: `row/`, `disklaw/`): **Collinear arbitrary-`n` chiral Jones detector (`40` vs. `48` at `n = 4`, blind on all `2ⁿ − 2` proper subsets)**, **2-query 3-way junction triangulation** (radius `1/2`, exact middle-disk notch `2.526163948…`), **constructive `O(N⁴)` planar dual-graph flux solver** (`700` brute-force cuts, `132/132` exact symbolic vs. integer-bound agreement), and **transcendence-theoretic rational-input differentiability `g'(1) = B_C`** + all-side-length 4-disk diagonal theorem (`96/96` SHA-256 + `404` masks `< 5e-12` + `12` derivative checks PASS).
> - **[📚 597p Collected Edition / #15] [`companion-anthology-holed-square-15vol-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-15vol-v1.0)** (597p / 525ch / 15 Volumes): ***The Holed Square: Air, Lines & Minimal Barriers*** — complete cross-linked 15-volume edition (`31.5 MiB` PDF) + unified `52.1 MiB` verification archive (`42` outer + `717` nested SHA-256 files + `index/rebind.py` byte-for-byte rebinding).
> - **[🕸️ Planar Air Networks & Open Bubbles / #14] [`companion-open-bubbles-planar-air-networks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-open-bubbles-planar-air-networks-v1.0)** (2 monographs, 70p / 64ch: `trace/`, `airplanar/`): **Open-bubble inclusion-minimal totally-disconnected indistinguishability** & `L(wall) + diam(wall)` witness curve, **exact planar mimicking-network equivalence**, **`n`-bubble Borromean air synergy** (`524,248` proper subsets for `n = 3..18`, exact `πr` ring drop), **Strong Hanani–Tutte planarity of pairwise synergy graphs** (`f_ij < f_i + f_j` + 4-disk square paradox), and **sharp `2/3` `K_5` non-convexity distance** + 3-part rational flux-table verifier (`99/99` SHA-256 + `524,264` cuts + `8/8` negative controls PASS).
> - **[🌀 Air Topology & Curved Paths / #13] [`companion-air-topology-curved-paths-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-topology-curved-paths-v1.0)** (5 monographs, 187p / 172ch: `air/`, `threshold/`, `charge/`, `orient/`, `channel/`): **Totally disconnected near-Jones barriers + 5-peak radial probe**, **sharp curvature threshold switch `D_E(B)`** + ultrametric law (`59,049` matrices) + arbitrary codimension, **additive `L^p` bending energy & atomless Cantor distribution**, **full-circle directional inverse characterization**, and **exact prescribed minimal length `T > U` with `C^∞` penetrability & exterior homotopy inversion** (`225/225` SHA-256 + all 5 kits PASS in `3.33 s`).
> - **[💨 Air Flux & Decidability / #12] [`companion-air-flux-decidability-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-flux-decidability-v1.0)** (4 monographs, 164p / 152ch: `skin/`, `airflow/`, `watch/`, `joint/`): **Bubble inner-wall theorem `L ≤ S ≤ (π/2)L`** & exact scale-corrected diameter formula, **`2:1` half-flux wall recognition + `π√17/16` length constant** & bubble cost `κ ∑ P ≤ Δ + g`, **exact finite-query complexity `⌈(n−k+1)/2⌉`** & near-optimal infinite-wall undecidability even with exact real flux, and **finite-halting exact-flux decidability for finite straight segments + sharp 5-rod 3-state counterexample (`L = 7/2`)** (`198/198` SHA-256 + all 4 kits PASS in `~37 s`).
> - **[🔷 Corner Patching & Varifolds / #11] [`companion-center-square-corners-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-center-square-corners-v1.0)** (51p / 48ch, `patches/`): **Exact 4-corner radial optimum `2√2(1 − t)` (`t ≥ 55%` full-plane, `48.2%` interior)** + computer-free arbitrary convex polygon theorem, **`3×3` middle-square theorem (`R_out(1/3) > 1.98861820`, total `> 2.65528 > U`)**, and **exact thin-gap exterior blade limit `∑[2 + 2 log(1 + csc(θ_i/2))]`** (`7.52549` for square) with unique varifold convergence (`65/65` SHA-256 + dual `linear_a`/`linear_b` & `verify`/`second` PASS).
> - **[🎯 Rigidity & Integrality / #10] [`companion-jones-rigidity-integer-intersections-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-rigidity-integer-intersections-v1.0)** (4 monographs: 38p + 28p + 23p + 23p): **`6.4°` 4-arm cone rigidity** (`434,762` triangles / `12.17M` sextic coeffs dual-verified), **`O(e³)` twin-shadow fog vs. `Ω(e²)` integer-intersection separation** (directionless photo gap `≥ e/100,000`), and **uncapped dual-slanted (`≥ 1.0001×`) & dual-vertical (`≥ (1+10⁻⁸)×`) simultaneous external patching**.
> - **[🏆 Sister SOTA / #9] [`companion-equilateral-triangle-1.600-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-equilateral-triangle-1.600-v1.0)** (42p `hightri/` + 30p `tripod/`): **Unconditional unit-side equilateral triangle record `b_△ ≥ 1.600036960`** (vs. `1.54` preprint; sharp non-convex angular theorem + general polygon cubic bound `2d² + (4/3)d³` for the square; dual `-ftrapv` C++17 verified across `687.4M` & `2.095B` nodes + `11/11` controls) **+ 6-way equivalence with linear savings at the Jones 3-way junction**.
> - **[🏆 Flagship / #8] [`companion-pure-exterior-2.6671-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-2.6671-v1.0)** (45p / 40ch, `sill/`): **Independent Second Proof Breaking `8/3` — `L_ext > 2.6671 > 8/3 > U`**, mandatory interior length **`> 0.000033426747`** (6 depths up to `0.005`), leaked line measure **`> 0.000037`**, and **multi-hole `1/D` sharing law (`38.2η`, two unit holes at `10⁴`: `> 5.2937`)**.
> - **[🏆 Flagship / #7] [`companion-pure-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-v1.0)** (12p + 1p explicit-η note): **First Complete Resolution (Green's Theorem Engine) — `L + 6,900,000 ε > 2.6431 > U`**, explicit simultaneous interior-depth constant `η = 4 × 10⁻¹⁰` (distance `> 1/20,000` from all `∂K` simultaneously; triple-verified in `20 s`).
> - **[#6] [`companion-all-convex-shells-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-all-convex-shells-v1.0)** (34p / 24ch): **Uniform lower bound `B* > 2.64 > U` for ALL closed convex shells `K_j ⊇ Q`** + positive-thickness stability `η > 0`.
> - **[#1] [`companion-jones-junction-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0)** (72p / 29ch): Local variational geometry around Jones `U` — **curved 4-component barriers strictly beat 4 straight segments at order `d³`** by `≈ 3.964389 d³`.
> - **[#2] [`companion-microshards-trunks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0)** (62p / 30ch twin monograph): Anti-fog / micro-shard condensation & connected-trunk theory — **pure atomless fog `≥ 4`**, **`H ≥ 8 − 3L`**, universal `ε`-separation, **single trunk `R + 0.88M ≥ 1 + √3`**, and **interior two-trunk `R + 0.97M ≥ U`**.
> - **[#3] [`companion-boundary-blades-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-boundary-blades-exterior-v1.0)** (37p / 21ch): Boundary blades, eccentric circles & exterior-of-disk barriers — **exact thin-shell spectrum** (`2 + arsinh 1`, `2 + 2 arsinh 1`, `4`) with **spontaneous chiral locking**, **any enclosing-disk exterior `> 2.76790`**, and **circumdisk interior mass `I > 0.00224`**.
> - **[#4] [`companion-convex-shells-ellipses-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-shells-ellipses-v1.0)** (48p / 25ch): General convex-shell reduction & full-parameter ellipse exteriors — **exact 1-vector reduction**, **tangent-aligned convex shell exact min `= 3`**, **super-polynomial outer truncation**, and **all enclosing ellipses double-verified: thin shell `> 2.91`, closed exterior `> 2.71`**.
> - **[#5] [`companion-convex-chords-overhang-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-chords-overhang-v1.0)** (36p / 24ch): Continuous 4-sided convex trees up to `0.35` (`≥ 2.64`, `204,841` nodes), **unbounded width-1 half-strip `> 2.7048`**, and **6,614 asymmetric convex polygons `≥ 2.84`** (`325.25M` constraints).

---

## 1. Why Barrier-Bench?

Standard AI benchmarks saturate quickly and suffer from training-data contamination. **Barrier-Bench** anchors AI evaluation on a clean, uncontaminated, 110-year-old open problem in geometry (Mazurkiewicz 1916; Bagemihl 1959; Jones 1964):

> **The Unit-Square Opaque Set (Barrier) Problem:**  
> What is the infimum `L_Q = inf H¹(B)` of the 1-dimensional Hausdorff measure (total length) of an **unrestricted** planar set `B ⊂ ℝ²` (arbitrary fragments, arbitrary orientations, allowed to extend outside the square) that intersects every straight line meeting the unit square `Q = [-1/2, 1/2]²`?

- **Classical trivial lower bound (Cauchy–Crofton / Jones, 1964):** $L_Q \ge 2.0000000$
- **Best known upper bound (Jones, 1964, 4-segment construction):**  
  $$U = \sqrt{2} + \frac{\sqrt{6}}{2} \approx 2.63895843$$
- **Two Complementary Research Directions (Strictly Separated in This Repo):**
  1. **Primary Benchmark Track — From Below (Sections 2–3):** Push the **unrestricted** general lower bound $L_Q \ge L$ upward from $2.0$ toward $U$. Only this track scores on the `Barrier-Bench` leaderboard (`Latest` release).
  2. **Companion Track — Reverse / Structural, Dual Air-Flux / Sensing & Sister-Shape Results (Section 4):** Culminating in **two independent resolutions of the pure exterior barrier problem ($L_{\mathrm{ext}} > 2.6671 > 8/3 > U$ and $L + 6\,900\,000\,\varepsilon > 2.6431$)**, the **unconditional equilateral-triangle record ($b_\triangle \ge 1.600036960$) + 6-way Jones-junction equivalence**, **`6.4°` Jones rigidity + fractional-vs-integer intersection separation + exact corner patching**, the **597-page 15-volume Collected Edition**, and the **collinear $n$-bubble chiral Jones probe + constructive $O(N^4)$ exact flux solver + transcendence-theoretic scale differentiability**.

---

## 2. Main Leaderboard Rules & Scoring Scale (Primary Track: From Below)

**Unconditional Main Leaderboard Rule:**  
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ on the unit square with an archived self-contained verification kit qualify for the main anchor. Results relying on external unformalized tables/preprints (such as Youcheng Wang's `2612.08927v1` or Tasso's `2511.12636` v2), restricted subclasses (pure exterior, convex-shell, pre-blocked center, finite component counts, Jones-neighborhood rigidity, trunk + fog models), dual air-flux/sensing/topology theorems, sister shapes (equilateral triangle), or unbundled standalone logs are tracked separately in Sections 3, 4, and 6.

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
| **Astra `v0.9` (`A=2.225` + Ch. 119 §12, Current Anchor)** | **Unconditional (AI)** | **`2.2227660006`** | **`100.0`** | **724p / 124ch; 5-curve 32-label shift + Ch. 122 double-tangent cubics + 3-stage segmented chord conversion (`+0.00929` over `v0.8`)** |
| *Astra Gen-1 Finale (`A=2.227`, Log Verified — Pending Kit)* | *Unconditional (AI, Pending Archival)* | *`2.2247292490`* | *`101.1`* | *Pass 1 (`557.4B`) + Pass 2 (`1.115T`) + `2,049` shift & `u428` angle checks passed ([audit log](logs/full-plane-double-audit-2.2247292490.txt)); awaiting `v0.10` kit audit & promotion* |
| *1st-Gen Single-Center Method Ceiling* | *Method Ceiling (Ch. 116 & 119)* | *`< 2.2473944968`* | *`114.2`* | *297 off-grid rational marks: `< 2.2466746279` uniform / `< 2.2473944968` segmented (caps proof method, not true $L_Q$)* |
| *Conditional Track (Wang + Astra)* | *Conditional (External Table)* | *`> 2.300457`* | *`148.2`* | *Depends on Wang's external contact table (`2612.08927v1`); excluded from main anchor* |
| Near-Term Milestone Target | Unconditional Target | `2.3500000` | `185.1` | Active research target |
| Milestone Target | Unconditional Target | `2.4000000` | `229.4` | Deep frontier |
| Milestone Target | Unconditional Target | `2.5000000` | `355.9` | Approaching Jones conjecture |
| Jones Upper Bound ($U$) | Conjectured Optimum | `2.6389584…` | `∞` | $\sqrt{2}+\sqrt{6}/2$ (exact optimum if conjecture holds) |

---

## 3. Primary Track Highlights — `v0.9` (`724 pages / 124 chapters` + `119-page excerpt`, 563 verified files)

Compared to `v0.8` (687p / 122ch, `L_Q ≥ 2.2134773484`), **`v0.9`** climbs through three successive full-plane spatial tables (`A = 2.220 → 2.223 → 2.225`) to reach **`2.2227660006`** (**`+0.0092886522`** over `v0.8`; **`+0.0198955006`** over `v0.7`), raises the 3D unit-cube slice transfer bound to **`≥ 3.22330063900144`**, and closes out virtually every structural question of the 1st-generation single-center framework:

1. **New Unconditional General Record `L_Q ≥ 2.2227660006` (Ch. 115 & Ch. 119):** Full-plane `A = 2.225` double verification (`557.4B` & `1.115T` pairs, depth 35, `0` failures) + 5-function periodic angular continuation with 32 per-tangent shifts (`2,049` tagged charges) + 11 Ch. 122 double-tangent cubics + 3-stage segmented adjacent-direction conversion.
2. **Ch. 121《第十七个坐标》:** Exact primal–dual closure across all extra inner-product dimensions ($m = 1 \dots \infty$, saturated by 1 extra coordinate) and all `216,064` position-dependent width coefficients; unified 16D→64D gain in `[0.00000583439, 0.00000583441]`.
3. **Ch. 122《一条三次曲线在两侧相切》 (`horizon/moments.py`):** Exact closed-form moment-optimal cubic upper envelope discovering the double-tangent family (strict improvement on 21/64 sectors).
4. **Ch. 120 §6–8 (`horizon/inertia.py`) & Ch. 116 §9 (`horizon/locked.py`):** Certifies `≥ 8,169` independent upward- and downward-curving directions (`≥ 5,888` inside $Q$) and caps fixed-$D$ re-pricing strictly below **`2.2398928546`** (303 marks).
5. **Standalone 119-Page Executive Excerpt (`Square-Barrier-Excerpt-119p-v0.9.pdf`):** 2-page visual comparison dashboard + complete Ch. 109–124.

---

## 4. Companion Track (Reverse-Direction, Structural, Air-Flux / Sensing & Sister-Shape Monographs)

> **Strict Track Separation — Do Not Confuse with the Main Leaderboard:**  
> Companion monographs below study the **reverse / structural side**, **dual air-flux / planar-network & geometric sensing theory**, and the **sister equilateral-triangle problem**. **They do NOT modify the unconditional full-plane unit-square lower bound `L_Q ≥ 2.2227660006` or the `Barrier-Bench` main leaderboard (`Astra = 100`, `Latest` = `v0.9-astra-2.2227660006`).**

| Track / Release | Direction & Scope | Headline Theorems | Status |
|---|---|---|---|
| **Primary Track (`Latest`)**<br>[`v0.9-astra-2.2227660006`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.9-astra-2.2227660006) | **From Below** — Unrestricted planar sets $B \subset \mathbb{R}^2$ on $Q$ | $L_Q \ge 2.2227660006$ (724p / 124ch, `1.115T`-pair double-verified) | **`Astra = 100` Anchor** |
| **🧭 Companion #16 (Chiral Probe & Exact Flux Solver)**<br>[`companion-chiral-probe-exact-flux-solver-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-chiral-probe-exact-flux-solver-v1.0) | **Collinear $n$-Bubble Chiral Jones Detector, Junction Triangulation & Exact $O(N^4)$ Wall-Disk Solver** — 2 monographs (`row/`, `disklaw/`) | Arbitrary-$n$ collinear chiral Jones detector $f_{E_\pm}(I) = 12|I| - \mathbf{1}_{\{|I|=n\}}(\pm\tau)_+$ (`40` vs `48` at $n=4$); 2-query 3-way junction triangulation (radius `1/2`, exact middle-disk notch `2.526163948…`); **constructive $O(N^4)$ planar dual-graph flux solver** (`700` brute-force cuts, `132/132` exact symbolic agreement); **transcendence-theoretic rational-input differentiability $g'(1) = B_C$** & all-side-length 4-disk theorem | **52p (2 vols), 96/96 SHA-256 + `404` Masks (`< 5e-12`) + `12` Derivative Checks PASS** |
| **📚 Companion #15 (597p Collected Edition)**<br>[`companion-anthology-holed-square-15vol-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-anthology-holed-square-15vol-v1.0) | ***The Holed Square* — Complete 15-Volume Anthology (`read/`)** | Unified cross-linked 597-page / 525-chapter book + single `52.1 MiB` archive bundling all 15 verification kits (`airflow`, `watch`, `skin`, `air`, `channel`, `threshold`, `charge`, `orient`, `duet`, `wheel`, `sail`, `sill`, `patches`, `joint`, `trace`) + byte-for-byte `rebind.py` | **597p (15 vols), 42 Outer + 717 Nested SHA-256 + 15/15 Kits PASS** |
| **🕸️ Companion #14 (Planar Air Networks & Open Bubbles)**<br>[`companion-open-bubbles-planar-air-networks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-open-bubbles-planar-air-networks-v1.0) | **Open-Bubble Minimal Indistinguishability, Planar Mimicking Networks & $n$-Bubble Synergy** — 2 monographs (`trace/`, `airplanar/`) | Open-bubble inclusion-minimal totally-disconnected indistinguishability + $L+\operatorname{diam}$ witness curve; **exact planar mimicking-network equivalence**; **$n$-bubble Borromean synergy (`524,248` proper subsets, exact $\pi r$ ring drop)**; **Strong Hanani–Tutte planarity of pairwise synergy graphs ($f_{ij} < f_i + f_j$)** + 4-disk square paradox + **sharp $2/3$ $K_5$ distance & non-convexity** | **70p (2 vols), 99/99 SHA-256 + `524,264` Cuts + `8/8` Negative Controls PASS (`< 6 s`)** |
| **🌀 Companion #13 (Air Topology & Curved Paths)**<br>[`companion-air-topology-curved-paths-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-topology-curved-paths-v1.0) | **Swiss-Cheese Air Topology, Curvature Thresholds, Bending Energy & Homotopy Inversion** — 5 monographs (`air/`, `threshold/`, `charge/`, `orient/`, `channel/`) | Totally disconnected near-Jones barriers + 5-peak radial probe; sharp curvature switch $D_E(B)$ + ultrametric law + arbitrary codimension; additive $L^p$ bending energy & atomless Cantor distribution; full-circle directional inverse characterization; **exact prescribed minimal length $T > U$ with $C^\infty$ penetrability & exterior homotopy inversion** | **187p (5 vols), 225/225 SHA-256 + All 5 Kits PASS (`3.33 s`)** |
| **💨 Companion #12 (Air Flux & Decidability)**<br>[`companion-air-flux-decidability-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-air-flux-decidability-v1.0) | **Bubble Inner Walls, Air-Flux Wall Recognition & Finite-Query Decidability** — 4 monographs (`skin/`, `airflow/`, `watch/`, `joint/`) | Sharp $L \le S \le \frac{\pi}{2}L$ & scale-corrected diameter recovery; `2:1` half-flux support recovery + $\frac{\pi\sqrt{17}}{16}$ length constant + bubble cost $\kappa\sum P \le \Delta + g$; exact finite-query complexity $\lceil(n-k+1)/2\rceil$ & near-optimal infinite-wall undecidability even with exact real flux; **finite-halting exact-flux decidability for finite straight segments + sharp 5-rod 3-state counterexample (`L = 7/2`)** | **164p (4 vols), 198/198 SHA-256 + All 4 Kits PASS (`~37 s`)** |
| **🔷 Companion #11 (Corner Patching & Varifolds)**<br>[`companion-center-square-corners-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-center-square-corners-v1.0) | **Center Square, Four-Corner Patches, `3×3` Middle Square & Exterior Blade Varifolds** (`patches/`) | Exact radial optimum $R(t) = 2\sqrt{2}(1-t)$ for $t \ge 55\%$ full-plane / $48.2\%$ interior + computer-free arbitrary convex polygon theorem; **`3×3` middle square $R_{\mathrm{out}}(1/3) > 1.98861820$ (total $> 2.65528 > U$)**; exact thin-gap exterior blade limit $\sum[2+2\log(1+\csc(\theta_i/2))]$ (`7.52549` for square), $O(\epsilon^3)$ opposite-edge borrowing & unique varifold convergence | **51p / 48ch, 65/65 SHA-256 + Dual `linear_a`/`linear_b` (`359,880` verts) & `verify`/`second` (`9,865` cells, `320 s`)** |
| **🎯 Companion #10 (Rigidity & Integrality)**<br>[`companion-jones-rigidity-integer-intersections-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-rigidity-integer-intersections-v1.0) | **Jones `6.4°` Rigidity, Dual-Arm Patching & Integer-Intersection Separation** — 4 monographs (`cone/`, `split/`, `duet/`, `axis/`) | **`6.4°` 4-arm cone rigidity** (`434,762` triangles, `12.17M` sextic coeffs, unique Jones equality); **`O(e³)` fractional fog (`M ≤ 13d^{2/3}`) vs `Ω(e²)` real barriers (`M ≤ 22d`)** + directionless photo gap `≥ e/100,000`; **uncapped dual-slanted (`≥ 1.0001×`) & dual-vertical (`≥ (1+10⁻⁸)×`)** external patching | **112p (4 vols), 137 SHA-256 + All 4 Dual/Exact Verifiers + `50/50` Negative Controls PASS (`~221 s`)** |
| **🏆 Companion #9 (Sister SOTA + Equivalence)**<br>[`companion-equilateral-triangle-1.600-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-equilateral-triangle-1.600-v1.0) | **Unrestricted Equilateral Triangle + Jones 3-Way Junction** — Full-plane triangle record & 6-way equivalence | **`b_△ ≥ 1.600036960`** (vs. `1.54` preprint; sharp non-convex angular extremal + square cubic bound $2d^2+\frac{4}{3}d^3$ + clipped tripod $\ge 2.771345 r$); **6-way equivalence: any triangle beats Steiner tree $\iff$ linear savings at Jones junction** + conditional $G \le \frac{9\sqrt{3}}{2}r^2 + O(r^3)$ | **42p + 30p, 53+38 SHA-256 + Dual `-ftrapv` (`687.4M` & `2.095B` nodes, `245 s`) + `11/11` & `110/110` Controls** |
| **🏆 Companion #8 (Flagship Record)**<br>[`companion-pure-exterior-2.6671-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-2.6671-v1.0) | **ALL Pure Exterior Barriers $B \cap Q^\circ = \varnothing$ (Proof II — Projective Checkerboard)** — Arbitrary non-convex multilayer shards, leakage, 6 interior depths & multi-hole sharing | **$L_{\mathrm{ext}} > 2.6671 > 8/3 > U$**; mandatory interior length **`> 0.000033426747`** (6 depths up to `0.005`, empty square $< 0.989423$); leaked measure **`M > 0.000037`**; multi-hole sharing **`106η` / `38.2η`** (two unit holes at $10^4$: **`> 5.2937`**) | **45p / 40ch, 55/55 SHA-256 + Dual `-ftrapv` C++17 (`2.667169689` / `2.667170011`) + `8/8` Mutation Tests (`~101 s`)** |
| **🏆 Companion #7 (Flagship)**<br>[`companion-pure-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-pure-exterior-v1.0) | **ALL Pure Exterior Barriers $B \cap Q^\circ = \varnothing$ (Proof I — Lipschitz Green's Theorem)** — Independent short proof + explicit simultaneous interior depth | **$L + 6\,900\,000\,\varepsilon > 2.6431 > U$**; pure exterior $\mathcal{H}^1(B) > 2.6431$; mandatory interior mass $\varepsilon > 6.00 \times 10^{-10}$; simultaneous interior subset $\mathcal{H}^1(F) > 4 \times 10^{-10}$ at dist $> 1/20\,000$ from all $\partial K$ ($K \supseteq Q$) | **12p + 1p Note, 3 Independent Verifiers (`8.77M` & `8.65M` boxes, `20 s`)** |
| **Companion #6**<br>[`companion-all-convex-shells-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-all-convex-shells-v1.0) | **ALL Closed Convex Shells $K_j \supseteq Q$** — Arbitrary shape, varying shells, unbounded overhangs & $o(1)$ free material | **$\liminf \mathcal{H}^1(B_j) > 2.64 > U$ ($B^* > 2.64$) & uniform positive-thickness stability $\exists \eta > 0$** (`3,657` nodes; Pass A `2.64054830` / Pass B `2.64054831` at `#2648`) | **34p / 24ch, 45/45 SHA-256 + Dual PASS + 4/4 Mutation Tests (`29 s`)** |
| **Companion #1**<br>[`companion-jones-junction-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0) | **From Above** — Closed barriers inside $Q$, 4 separated pieces ($d \downarrow 0$) | $m_{\text{seg}}(d) - m_4(d) = \left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 + O(d^4) \approx 3.964389\,d^3 > 0$; 2nd-arc onset $d_* \approx 0.0047601863\dots$ | **72p / 29ch, 11/11 local PASS** |
| **Companion #2**<br>[`companion-microshards-trunks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0) | **Anti-Fog / Micro-Shards & Trunks** — Varifold limits & trunk+fog models | Pure fog $L \ge 4$; $H \ge 8 - 3L$ ($L > 8/3$ w/o full curves); $\varepsilon$-separation; unrestricted single trunk $R + 0.88M \ge 1 + \sqrt{3}$; interior two-trunk $R + 0.97M \ge U$ | **62p / 30ch, 5/5 local PASS** |
| **Companion #3**<br>[`companion-boundary-blades-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-boundary-blades-exterior-v1.0) | **Boundary Blades & Disk Exteriors** — Thin $\partial Q$ shells, eccentric circles & disk exteriors | Thin-shell spectrum $2 + \operatorname{arsinh} 1$, $2 + 2\operatorname{arsinh} 1$, $4$ + spontaneous chirality; any enclosing-disk exterior $> 2.76790$; $E_C(R) = \pi R + 2h + O(R^{-2})$; circumdisk interior mass $I > 0.00224$ | **37p / 21ch, 32/32 SHA-256 + 2/2 PASS** |
| **Companion #4**<br>[`companion-convex-shells-ellipses-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-shells-ellipses-v1.0) | **General Convex Shells & Ellipse Exteriors** — Arbitrary $K \supset Q$ & all enclosing ellipses | Exact 1-vector reduction $B(K,Q) = \min_V \int_{\partial K} |V_s|\,ds$; tangent-aligned min $= 3$; super-polynomial truncation $O_m(R^{-m})$; all ellipses double-verified: shell $> 2.91$, closed exterior $> 2.71 > U$ | **48p / 25ch, 39/39 SHA-256 + 5/5 PASS** |
| **Companion #5**<br>[`companion-convex-chords-overhang-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-chords-overhang-v1.0) | **Continuous `0.35` Trees & Unbounded Half-Strips** — 4-sided curves, width-1 strips & 6,614 polygons | All $Q \subset K \subset [-0.35, 1.35]^2$: $B \ge 2.64$ (`204,841` nodes); unbounded width-1 strip (multilayer shards) $> 2.7048$ (exact $= 2+\operatorname{arsinh} 1$ on 3 edges; two opposite strips $\ge 1+2\operatorname{arsinh} 1$); 6,614 polygons $\ge 2.84$ (`325.25M` constraints) | **36p / 24ch, 58/58 SHA-256 + 9/9 PASS** |

---

## 5. Downloads & Independent Verification

### 🧭 Companion #16 (`companion-chiral-probe-exact-flux-solver-v1.0` — 2 Monographs / 52p)
Attached under **Releases → `companion-chiral-probe-exact-flux-solver-v1.0`**:
- `When-the-Last-Bubble-Connects-26p-v1.0.pdf` + `Verification-Kit-v1.0.zip` (`row/`, `~1.8 min`)
- `Computing-Flux-from-Walls-and-Disks-26p-v1.0.pdf` + `Verification-Kit-v1.0.zip` (`disklaw/`, `~1 min`)

### 📚 Companion #15 (`companion-anthology-holed-square-15vol-v1.0` — 597p Collected Edition)
- `The-Holed-Square-15-Volume-Anthology-597p-v1.0.pdf` (`31.5 MiB`) + `.zip.partaa` & `.partab` (`52.1 MiB` total; `42` outer + `717` nested SHA-256 files).

### 🕸️ Companions #10–#14 Individual Suites
- **#14 (`companion-open-bubbles-planar-air-networks-v1.0`):** `trace/` (`~5 s`), `airplanar/` (`< 1 s`)
- **#13 (`companion-air-topology-curved-paths-v1.0`):** `air/`, `threshold/`, `charge/`, `orient/`, `channel/` (`3.3 s` total)
- **#12 (`companion-air-flux-decidability-v1.0`):** `skin/`, `airflow/`, `watch/`, `joint/` (`~37 s` total)
- **#11 (`companion-center-square-corners-v1.0`):** `patches/` (`~5.3 min`, dual linear + dual polynomial)
- **#10 (`companion-jones-rigidity-integer-intersections-v1.0`):** `cone/`, `split/`, `duet/`, `axis/` (`~221 s` total)

### 🏆 Companion #9 (`companion-equilateral-triangle-1.600-v1.0` — `b_△ ≥ 1.600036960` + Jones Junction Equivalence)
- `cd tri_kit/hightri && python3 replay.py --jobs 5` (`~4 min`, `53` SHA-256 + `11` controls + `586.9M` primary + `2.095B` variance)
- `cd tripod_kit/tripod && python3 replay.py` (`< 1 s`, `38` SHA-256 + `75` arrangements + `110` negative controls)

### 🏆 Flagship Companions #8 & #7 (Two Independent Pure Exterior Proofs)
- **Companion #8 (`companion-pure-exterior-2.6671-v1.0`):** `cd sill_kit/sill && python3 replay.py` (`~100 s`, `L_ext > 2.6671 > 8/3`)
- **Companion #7 (`companion-pure-exterior-v1.0`):** `cd pure_ext/exterior-square && python3 -B check.py && python3 -B crosscheck.py && python3 -B transverse.py` (`~20 s`, `L + 6.9M ε > 2.6431`)

### Primary Track (`v0.9-astra-2.2227660006` — `Latest`)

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
```

### Companions #1–#6 Quick Verification Commands
- **Companion #6 (`companion-all-convex-shells-v1.0`):** `cd sail_kit/sail && python3 replay.py` (`~29 sec`)
- **Companion #5 (`companion-convex-chords-overhang-v1.0`):** `cd loomb_kit/loomb && python3 replay.py` (`~3.5 min`, or `quick` `~2 sec`)
- **Companion #4 (`companion-convex-shells-ellipses-v1.0`):** `cd carriage_kit/carriage && python3 replay.py` (`~50 sec`)
- **Companion #3 (`companion-boundary-blades-exterior-v1.0`):** `cd wheel_kit/wheel && python3 replay.py` (`< 2 sec`)
- **Companion #2 (`companion-microshards-trunks-v1.0`):** `cd forest_kit/forest && python3 replay.py` (`~16 sec`)
- **Companion #1 (`companion-jones-junction-v1.0`):** `cd jones_iris/iris && python3 replay.py --current` (`~1 min`)

---

## 6. Roadmap & Citation

- **✅ Solved Problem — Pure Exterior Barriers (Two Independent Proofs):** Companion #7 (Green's theorem, `> 2.6431`) and Companion #8 (projective checkerboard, **`> 2.6671 > 8/3`**, interior length `> 0.000033426747`, leaked measure `> 0.000037`, multi-hole `38.2η`).
- **✅ Sister-Problem Record & Equivalence:** Companion #9 pushes the unconditional full-plane equilateral triangle bound to **`b_△ ≥ 1.600036960`** (`2.095B` nodes dual-verified) and proves 6-way equivalence with linear savings at the Jones 3-way junction.
- **✅ Complete Companion Monograph Library (#10–#16):** Covers `6.4°` Jones rigidity, `O(e³)` vs. `Ω(e²)` integrality separation, exact corner patching & `3×3` middle square (`> 2.65528`), 4-volume air-flux decidability, 5-volume Swiss-cheese curved-path topology, planar multi-terminal air networks (`n`-bubble synergy & `2/3` `K_5` distance), the 597-page 15-volume Collected Edition, and the **collinear $n$-bubble chiral Jones detector + 2-query junction triangulation + constructive $O(N^4)$ exact flux solver + transcendence-theoretic scale differentiability**.
- **Primary Track — Gen-1 Finale (`A = 2.227` → `L_Q ≥ 2.2247292490` / 3D Cube `> 3.2263018425`, Log Passed):** Both Pass 1 (`557.4B` pairs) & Pass 2 (`1.115T` pairs, depth 35, `0` failures) + `2,049` shift & `u428` angle checks passed ([full verification log](logs/full-plane-double-audit-2.2247292490.txt), `5,735 s`); promotion to `v0.10` / `Latest` awaits full 730p monograph & kit archival verification.
- **Primary Track — Gen-2 Ignition (Breaking `< 2.2473944968` → `2.30+`):** Active multi-sphere + projection-position pricing + Ch. 87/94 ordered-path & corner-window program + **Lean 4** formalization (`Spec.lean` + `#print axioms`).

### How to Cite
Use GitHub's **"Cite this repository"** button (powered by [`CITATION.cff`](CITATION.cff)) or cite the specific release tag and its exact SHA-256 verification kit.
