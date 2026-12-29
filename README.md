# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> ### 🏆 Major Solved Sub-Problem (Companion Flagship — Dual-Verified in 29 Seconds)
> **Complete Resolution of the General Convex-Shell Opaque Set Problem ([`companion-all-convex-shells-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-all-convex-shells-v1.0), 34p / 24ch):**  
> **Theorem.** *For every sequence of closed convex sets $K_j \supseteq Q = [0,1]^2$ (arbitrary shape, no smoothness/symmetry/boundedness assumptions, allowed to vary at every step) and finite-length barriers $B_j$ with $\delta_j \downarrow 0$ and $\mathcal{H}^1(\{X \in B_j : \operatorname{dist}(X, \partial K_j) > \delta_j\}) \to 0$,*
> $$\liminf_{j \to \infty} \mathcal{H}^1(B_j) > 2.64 > U = \sqrt{2} + \frac{\sqrt{6}}{2} = 2.6389584337\ldots$$
> *Consequently, there exists a uniform positive-thickness constant $\eta > 0$ such that every barrier $B$ with $\mathcal{H}^1(B) \le 2.64$ and every closed convex set $K \supseteq Q$ satisfy $\mathcal{H}^1(\{X \in B : \operatorname{dist}(X, \partial K) > \eta\}) \ge \eta$.*
>
> **Verification & Honest Scope:** Independently certified across the entire 6D parameter space (`3,657` nodes, `1,817` paid leaves) by two distinct `-ftrapv` C++17 integer verifiers — **Pass A** (planar arrangement sweep: **`2.64054830`** at node `#2648`) and **Pass B** (homogeneous projective triangle clipping + squared bisection: **`2.64054831`** at node `#2648`) — plus **4/4 maliciously corrupted-certificate rejection tests** (`~29 s` total replay via `python3 replay.py`). *Note: This is a computer-assisted proof pending formal human peer review; it completely eliminates all barriers concentrating on any single enclosing convex shell, while the unrestricted full-plane Jones conjecture $L_Q = U$ (allowing interior or multilayer dispersed material) remains open.*

---

> **Main Benchmark Track (`v0.9`, 724-Page / 124-Chapter Edition + 119-Page Excerpt, Ongoing):** The **Astra = 100** unconditional self-contained 2D main anchor stands at **`L_Q ≥ 2.2227660006`** (563 verified files, 3D unit-cube slice transfer **`≥ 3.22330063900144`**), powered by a full-plane `A = 2.225` 32-tangent / 24-direction spatial certificate double-verified across **`557,448,517,312`** (Pass 1) and **`1,114,894,794,752`** (Pass 2, 1.115 trillion) starting region pairs. *(Gen-1 finale `A = 2.227` double pass has completed at **`L_Q ≥ 2.2247292490`** — see [audit log](logs/full-plane-double-audit-2.2247292490.txt) and Section 6; `v0.9` remains `Latest` until the full `2.2247292490` monograph & kit are archived.)* A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.
>
> **Companion Structural Track (Section 4 — Strictly Separated from `Astra = 100`):** Six independent peer-reviewable companion monographs exploring the problem **from the opposite / structural direction** (never altering the unconditional full-plane anchor `v0.9`):
> - **[Flagship / #6] [`companion-all-convex-shells-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-all-convex-shells-v1.0)** (34p / 24ch): **Complete uniform lower bound $B^* > 2.64 > U$ for ALL closed convex shells $K_j \supseteq Q$** + uniform positive-thickness stability $\eta > 0$ (dual integer verifiers `2.64054830` / `2.64054831` + 4/4 mutation rejections).
> - **[#1] [`companion-jones-junction-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0)** (72p / 29ch): Local variational geometry around Jones $U$ — **curved 4-component barriers strictly beat 4 straight segments at order $d^3$** by $\left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 \approx 3.964389\,d^3$.
> - **[#2] [`companion-microshards-trunks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0)** (62p / 30ch twin monograph): Anti-fog / micro-shard condensation & connected-trunk theory — **pure atomless fog $\ge 4$**, **$H \ge 8 - 3L$** ($L > 8/3$ w/o full curves), universal $\varepsilon$-separation, **unrestricted single trunk $R + 0.88M \ge 1 + \sqrt{3}$**, and **interior two-trunk $R + 0.97M \ge U$**.
> - **[#3] [`companion-boundary-blades-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-boundary-blades-exterior-v1.0)** (37p / 21ch): Boundary blades, eccentric circles & exterior-of-disk barriers — **exact thin-shell spectrum** ($2 + \operatorname{arsinh} 1$, $2 + 2\operatorname{arsinh} 1$, $4$) with **spontaneous chiral locking**, **any enclosing-disk exterior $> 2.76790 > U$**, $E_C(R) = \pi R + 2h + O(R^{-2})$, and **forced circumdisk interior mass $I > 0.00224$**.
> - **[#4] [`companion-convex-shells-ellipses-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-shells-ellipses-v1.0)** (48p / 25ch): General convex-shell reduction & full-parameter ellipse exteriors — **exact 1-vector reduction** $B(K,Q) = \min_V \int_{\partial K} |V_s|\,ds$, **tangent-aligned convex shell exact min $= 3$**, **super-polynomial outer truncation** $O_m(R^{-m})$, and **all enclosing ellipses double-verified: thin shell $> 2.91$, entire closed exterior $> 2.71 > U$**.
> - **[#5] [`companion-convex-chords-overhang-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-chords-overhang-v1.0)** (36p / 24ch): Continuous 4-sided convex trees up to `0.35` (`≥ 2.64`, `204,841` nodes), **unbounded width-1 bottom half-strip with arbitrary multilayer shards $> 2.7048 > U$** (exact $= 2 + \operatorname{arsinh} 1$ on 3 edges; two opposite strips $\ge 1 + 2\operatorname{arsinh} 1$), and **6,614 asymmetric convex polygons $\ge 2.84$** (`325.25M` constraints).

---

## 1. Why Barrier-Bench?

Standard AI benchmarks saturate quickly and suffer from training-data contamination. **Barrier-Bench** anchors AI evaluation on a clean, uncontaminated, 110-year-old open problem in geometry (Mazurkiewicz 1916; Bagemihl 1959; Jones 1964):

> **The Unit-Square Opaque Set (Barrier) Problem:**  
> What is the infimum $L_Q = \inf \mathcal{H}^1(B)$ of the 1-dimensional Hausdorff measure (total length) of an **unrestricted** planar set $B \subset \mathbb{R}^2$ (arbitrary fragments, arbitrary orientations, allowed to extend outside the square) that intersects every straight line meeting the unit square $Q = [-1/2, 1/2]^2$?

- **Classical trivial lower bound (Cauchy–Crofton / Jones, 1964):** $L_Q \ge 2.0000000$
- **Best known upper bound (Jones, 1964, 4-segment construction):**  
  $$U = \sqrt{2} + \frac{\sqrt{6}}{2} \approx 2.63895843$$
- **Two Complementary Research Directions (Strictly Separated in This Repo):**
  1. **Primary Benchmark Track — From Below (Sections 2–3):** Push the **unrestricted** general lower bound $L_Q \ge L$ upward from $2.0$ toward $U$. Only this track scores on the `Barrier-Bench` leaderboard (`Latest` release).
  2. **Companion Track — Reverse / Structural, Anti-Fog & Exterior Results (Section 4):** Culminating in the **complete resolution of the general convex-shell opaque set problem ($B^* > 2.64 > U$)**, alongside local variational theorems around $U$, micro-shard condensation & trunk+fog theorems, and exterior-of-disk / exterior-of-ellipse / unbounded half-strip obstructions.

---

## 2. Main Leaderboard Rules & Scoring Scale (Primary Track: From Below)

**Unconditional Main Leaderboard Rule:**  
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ with an archived self-contained verification kit qualify for the main anchor. Results relying on external unformalized tables/preprints (such as Youcheng Wang's `2612.08927v1` or Tasso's `2511.12636` v2), restricted subclasses (interior-only, finite component counts, small-spacing local theorems around $U$, trunk + fog models, convex-shell / exterior barriers), or unbundled standalone logs are tracked separately in Sections 3, 4, and 6.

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
| *Astra Gen-1 Finale (`A=2.227`, Log Verified — Pending Kit)* | *Unconditional (AI, Pending Archival)* | *`2.2247292490`* | *`101.1`* | *Pass 1 (`557.4B`) + Pass 2 (`1.115T`) + `2,049` shift & `u428` angle checks passed ([audit log](logs/full-plane-double-audit-2.2247292490.txt)); awaiting full monograph & kit packaging* |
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

## 4. Companion Track (Reverse-Direction & Structural Monographs)

> **Strict Track Separation — Do Not Confuse with the Main Leaderboard:**  
> Companion monographs below study the **reverse / structural side** of the unit-square barrier problem. **They do NOT modify the unconditional full-plane lower bound $L_Q \ge 2.2227660006$ or the `Barrier-Bench` main leaderboard (`Astra = 100`, `Latest` = `v0.9-astra-2.2227660006`).**

| Track / Release | Direction & Scope | Headline Theorems | Status |
|---|---|---|---|
| **Primary Track (`Latest`)**<br>[`v0.9-astra-2.2227660006`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.9-astra-2.2227660006) | **From Below** — Unrestricted planar sets $B \subset \mathbb{R}^2$ | $L_Q \ge 2.2227660006$ (724p / 124ch, `1.115T`-pair double-verified) | **`Astra = 100` Anchor** |
| **🏆 Companion #6 (Flagship)**<br>[`companion-all-convex-shells-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-all-convex-shells-v1.0) | **ALL Closed Convex Shells $K_j \supseteq Q$** — Arbitrary shape, varying shells, unbounded overhangs & $o(1)$ free material | **Complete Resolution: $\liminf \mathcal{H}^1(B_j) > 2.64 > U$ ($B^* > 2.64$) & uniform positive-thickness stability $\exists \eta > 0$** (`3,657` nodes; Pass A `2.64054830` / Pass B `2.64054831` at `#2648`) | **34p / 24ch, 45/45 SHA-256 + Dual PASS + 4/4 Mutation Tests (`29 s`)** |
| **Companion #1**<br>[`companion-jones-junction-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0) | **From Above** — Closed barriers inside $Q$, 4 separated pieces ($d \downarrow 0$) | $m_{\text{seg}}(d) - m_4(d) = \left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 + O(d^4) \approx 3.964389\,d^3 > 0$; 2nd-arc onset $d_* \approx 0.0047601863\dots$ | **72p / 29ch, 11/11 local PASS** |
| **Companion #2**<br>[`companion-microshards-trunks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0) | **Anti-Fog / Micro-Shards & Trunks** — Varifold limits & trunk+fog models | Pure fog $L \ge 4$; $H \ge 8 - 3L$ ($L > 8/3$ w/o full curves); $\varepsilon$-separation; unrestricted single trunk $R + 0.88M \ge 1 + \sqrt{3}$; interior two-trunk $R + 0.97M \ge U$ | **62p / 30ch, 5/5 local PASS** |
| **Companion #3**<br>[`companion-boundary-blades-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-boundary-blades-exterior-v1.0) | **Boundary Blades & Disk Exteriors** — Thin $\partial Q$ shells, eccentric circles & disk exteriors | Thin-shell spectrum $2 + \operatorname{arsinh} 1$, $2 + 2\operatorname{arsinh} 1$, $4$ + spontaneous chirality; any enclosing-disk exterior $> 2.76790$; $E_C(R) = \pi R + 2h + O(R^{-2})$; circumdisk interior mass $I > 0.00224$ | **37p / 21ch, 32/32 SHA-256 + 2/2 PASS** |
| **Companion #4**<br>[`companion-convex-shells-ellipses-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-shells-ellipses-v1.0) | **General Convex Shells & Ellipse Exteriors** — Arbitrary $K \supset Q$ & all enclosing ellipses | Exact 1-vector reduction $B(K,Q) = \min_V \int_{\partial K} |V_s|\,ds$; tangent-aligned min $= 3$; super-polynomial truncation $O_m(R^{-m})$; all ellipses double-verified: shell $> 2.91$, closed exterior $> 2.71 > U$ | **48p / 25ch, 39/39 SHA-256 + 5/5 PASS** |
| **Companion #5**<br>[`companion-convex-chords-overhang-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-convex-chords-overhang-v1.0) | **Continuous `0.35` Trees & Unbounded Half-Strips** — 4-sided curves, width-1 strips & 6,614 polygons | All $Q \subset K \subset [-0.35, 1.35]^2$: $B \ge 2.64$ (`204,841` nodes); unbounded width-1 strip (multilayer shards) $> 2.7048$ (exact $= 2+\operatorname{arsinh} 1$ on 3 edges; 2 opposite strips $\ge 1+2\operatorname{arsinh} 1$); 6,614 polygons $\ge 2.84$ (`325.25M` constraints) | **36p / 24ch, 58/58 SHA-256 + 9/9 PASS** |

### 🏆 Flagship Companion #6:《任意凸薄壳的统一下界》(34p / 24ch — Complete General Convex-Shell Resolution)
1. **Unrestricted Varying-Shell Limit & Vector-Field Reduction (Ch. 1–6):** Starting from the contradiction assumption $L_0 \le 2.64$, discards $o(1)$ off-shell material (losing $o(1)$ line area via Besicovitch projection), extracts a local weak limit on a closed (possibly unbounded) convex limit hull $K \supseteq Q$ containing no full line, proves every ordinary chord has a responsible finite exit via Bang strip-flipping (Ch. 4) and infinite-ray limits (Ch. 3), and compresses arbitrary direction distributions at each point to a single measurable vector field $V_X$ ($|V_X| \le 1$, Ch. 5).
2. **Coupled 6-Parameter Side-Mass & Midpoint-Height Bounds (Ch. 7–12):** Decomposes $\partial K$ into 4 disjoint open side arcs + 4 corner regions (`SW/SE/NW/NE`). Symmetry reduction ($m_1 \le m_0 \le 0.82$, $m_0 + m_1 > 0.7071$) proves Top and Right arcs can *never* be missing ($H_2, H_3 \in [0, \infty)$), while missing Bottom/Left arcs automatically force $m_2$ or $m_3 \ge 1$ and drop their secondary lower bound to `0`. Whenever a source point fails to cover the straight-across chord, the missed cone is connected and forces an angular-distance bound on the opposite side's total mass $M \ge D(\operatorname{arsinh} t_- + \operatorname{arsinh} t_+)$ — which **strengthens monotonically with height $D = 1 + h$**, constraining the source vector even for arbitrarily high bulges!
3. **68-Window Joint Pricing, Dual Independent Integer Verification & Mutation Testing (Ch. 13–24):** Combines 14 primitive integer directions (68 open projection windows), exact corner de-duplication $\gamma_{ij} = \gamma_i + \gamma_j - 1$, 48-cell pointwise opposite-side pairing, and recursive 6D branch-and-bound (`3,657` nodes, `1,817` paid leaves, `12` empty leaves, max depth `32`, unbounded $H_2, H_3 = \infty$ handled symbolically):
   - **Verifier A (`sailmain.cpp` + `sailgrid.hpp`, planar arrangement sweep, `-ftrapv`):** **`2.64054830`** (tightest at node `#2648`, `0` failures);
   - **Verifier B (`sailclip.py` projective triangle clipping + `sailsecond.cpp` squared-norm bisection, `-ftrapv`):** **`2.64054831`** (`6,460` sectors, `1,869,993` bisections, same tightest node `#2648`);
   - **Negative/Mutation Suite (`sailnegative.py`):** All 4 intentionally corrupted certificates rejected by both A and B (zeroing leaf `#2648` drops both readings identically back to `2.00000000`).
4. **Uniform Positive-Thickness Corollary (Ch. 22):** Proves $\exists \eta > 0$ such that every barrier with $\mathcal{H}^1(B) \le 2.64$ leaves at least $\eta$ length strictly outside the $\eta$-neighborhood of $\partial K$ for *every* closed convex $K \supseteq Q$.

---

## 5. Downloads & Independent Verification

### 🏆 Flagship Companion #6 (`companion-all-convex-shells-v1.0` — 29-Second Dual Replay)

Attached under **Releases → `companion-all-convex-shells-v1.0`**:
- `Uniform-Lower-Bound-for-All-Convex-Thin-Shells-34p-v1.0.pdf` (2.2 MiB, `sha256:14d7b90a…`)
- `Uniform-Lower-Bound-for-All-Convex-Thin-Shells-34p-v1.0.html` (390 KiB, `sha256:63899ed7…`)
- `Uniform-Lower-Bound-for-All-Convex-Thin-Shells-Verification-Kit-v1.0.zip` (1.5 MiB, `sha256:13f882b9…`)

```bash
unzip Uniform-Lower-Bound-for-All-Convex-Thin-Shells-Verification-Kit-v1.0.zip -d sail_kit
cd sail_kit/sail && python3 replay.py   # Python 3.9+ stdlib + C++17 (-ftrapv); ~29 sec (45 SHA-256 + Pass A + Pass B + 4 mutation tests)
```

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

### Companions #1–#5 Quick Verification Commands
- **Companion #1 (`companion-jones-junction-v1.0`):** `cd jones_iris/iris && python3 replay.py --current` (`~1 min`)
- **Companion #2 (`companion-microshards-trunks-v1.0`):** `cd forest_kit/forest && python3 replay.py` (`~16 sec`)
- **Companion #3 (`companion-boundary-blades-exterior-v1.0`):** `cd wheel_kit/wheel && python3 replay.py` (`< 2 sec`)
- **Companion #4 (`companion-convex-shells-ellipses-v1.0`):** `cd carriage_kit/carriage && python3 replay.py` (`~50 sec`)
- **Companion #5 (`companion-convex-chords-overhang-v1.0`):** `cd loomb_kit/loomb && python3 replay.py` (`~3.5 min`, or `quick` `~2 sec`)

---

## 6. Roadmap & Citation

- **✅ Solved Sub-Problem:** Complete uniform lower bound $B^* > 2.64 > U$ across **all** closed convex thin shells $K_j \supseteq Q$ (Companion #6, dual-verified in 29 s).
- **Primary Track — Gen-1 Finale (`A = 2.227` → `L_Q ≥ 2.2247292490`, Log Passed):** Both Pass 1 (`557.4B` pairs) & Pass 2 (`1.115T` pairs, depth 35, `0` failures) + `2,049` shift & `u428` angle checks passed ([full verification log](logs/full-plane-double-audit-2.2247292490.txt), `5,735 s`), closing `46.4%` of the gap from `v0.7` to `2.25`; promotion to `v0.10` / `Latest` awaits full monograph & kit archival.
- **Primary Track — Gen-2 Ignition (Breaking `< 2.2473944968` → `2.30+`):** Active multi-sphere + projection-position pricing + Ch. 87/94 ordered-path & corner-window program.
- **Next Structural Frontiers:** (1) Pure exterior barriers with arbitrary multilayer scattered fragments across all four lunes; (2) Strengthening micro-shard condensation ($H \ge 8 - 3L$) toward finite-component reduction; (3) **Lean 4** formalization (`Spec.lean` + `#print axioms`).

### How to Cite
Use GitHub's **"Cite this repository"** button (powered by [`CITATION.cff`](CITATION.cff)) or cite the specific release tag and its exact SHA-256 verification kit.
