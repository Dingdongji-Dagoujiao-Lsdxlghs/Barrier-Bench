# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> **Main Benchmark Track (`v0.9`, 724-Page / 124-Chapter Edition + 119-Page Excerpt, Ongoing):** Research is actively ongoing. The **Astra = 100** unconditional self-contained 2D main anchor stands at **`L_Q ≥ 2.2227660006`** (563 verified files, 3D unit-cube slice transfer **`≥ 3.22330063900144`**), powered by a full-plane `A = 2.225` 32-tangent / 24-direction spatial certificate double-verified across **`557,448,517,312`** (Pass 1) and **`1,114,894,794,752`** (Pass 2, 1.115 trillion) starting region pairs, 5-function periodic angular continuation with 32 per-tangent translations, Ch. 122 double-tangent cubics, and 3-stage segmented adjacent-direction conversion. A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.
>
> **Reverse-Direction / Structural Companion Track (Section 4 — Strictly Separated from `Astra = 100`):** Two independent peer-reviewable companion monographs exploring the problem **from the opposite / structural direction** (never altering the unconditional lower-bound anchor `v0.9`):
> - [`companion-jones-junction-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0) (72p / 29ch): Local variational geometry around Jones $U = 2.63895843\dots$ — proves **curved 4-component barriers strictly beat 4 straight segments at order $d^3$** by $\left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 \approx 3.964389\,d^3$.
> - [`companion-microshards-trunks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0) (62p / 30ch twin monograph): Anti-fog / micro-shard condensation & connected-trunk theory — proves **pure atomless fog $\ge 4$** (self-contained, no independence), **$H \ge 8 - 3L$** (hence $L > 8/3$ without full curves; $H > 0.08312$ for $L \le U$), universal $\varepsilon$-separation of any finite-segment barrier, **unrestricted-position single trunk + 2-layer fog $R + 0.88M \ge 1 + \sqrt{3}$**, and **interior two-trunk + fog $R + 0.97M \ge U$** (14,829 tree pairs double-verified).

---

## 1. Why Barrier-Bench?

Standard AI benchmarks saturate quickly and suffer from training-data contamination. **Barrier-Bench** anchors AI evaluation on a clean, uncontaminated, century-old open problem in geometry:

> **The Unit-Square Opaque Set (Barrier) Problem:**  
> What is the infimum $L_Q = \inf \mathcal{H}^1(B)$ of the 1-dimensional Hausdorff measure (total length) of an **unrestricted** planar set $B \subset \mathbb{R}^2$ (arbitrary fragments, arbitrary orientations, allowed to extend outside the square) that intersects every straight line meeting the unit square $Q = [-1/2, 1/2]^2$?

- **Classical trivial lower bound (Cauchy–Crofton, 1964):** $L_Q \ge 2.0000000$
- **Best known upper bound (Jones, 1964, 4-segment construction):**  
  $$U = \sqrt{2} + \frac{\sqrt{6}}{2} \approx 2.63895843$$
- **Two Complementary Research Directions (Strictly Separated in This Repo):**
  1. **Primary Benchmark Track — From Below (Sections 2–3):** Push the **unrestricted** general lower bound $L_Q \ge L$ upward from $2.0$ toward $U$. Only this track scores on the `Barrier-Bench` leaderboard (`Latest` release).
  2. **Companion Track — Reverse / Structural & Anti-Fog Results (Section 4):** Exact local variational theorems around $U = 2.63895843\dots$, micro-shard condensation bounds ($L \ge 4$, $L > 8/3$, $H \ge 8 - 3L$), and connected-trunk + dispersed-material theorems.

---

## 2. Main Leaderboard Rules & Scoring Scale (Primary Track: From Below)

**Unconditional Main Leaderboard Rule:**  
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ qualify. Results relying on external unformalized tables/preprints (such as Youcheng Wang's `2612.08927v1` or Tasso's `2511.12636` v2) or restricted subclasses (interior-only, finite component counts, small-spacing local theorems around $U$, trunk + fog models, finite-grid tests) are tracked separately in Sections 3 and 4.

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

1. **New Unconditional General Record `L_Q ≥ 2.2227660006` (Ch. 115 & Ch. 119):** Full-plane `A = 2.225` double verification (`557.4B` & `1.115T` pairs, depth 35, `0` failures) + 5-function periodic angular continuation with 32 per-tangent shifts (`2,049` tagged charges) + 11 Ch. 122 double-tangent cubics + 3-stage segmented adjacent-direction conversion.
2. **Ch. 121《第十七个坐标》:** Exact primal–dual closure across all extra inner-product dimensions ($m = 1 \dots \infty$, saturated by 1 extra coordinate) and all `216,064` position-dependent width coefficients; unified 16D→64D gain in `[0.00000583439, 0.00000583441]`.
3. **Ch. 122《一条三次曲线在两侧相切》 (`horizon/moments.py`):** Exact closed-form moment-optimal cubic upper envelope discovering the double-tangent family (strict improvement on 21/64 sectors).
4. **Ch. 120 §6–8 (`horizon/inertia.py`) & Ch. 116 §9 (`horizon/locked.py`):** Certifies `≥ 8,169` independent upward- and downward-curving directions (`≥ 5,888` inside $Q$) and caps fixed-$D$ re-pricing strictly below **`2.2398928546`** (303 marks).
5. **Standalone 119-Page Executive Excerpt (`Square-Barrier-Excerpt-119p-v0.9.pdf`):** 2-page visual comparison dashboard + complete Ch. 109–124.

### Major Foundations Retained from `v0.1`–`v0.8`
- **Ch. 111 arbitrary opposite-side curve `L ≥ 2.351`, Ch. 113 `43%` two-branch spatial case-split, Ch. 117 ideal-$C$ absorption, & Ch. 118 grid-to-continuum convergence.**
- **Ch. 102–110 parity trilogy (`8/3`, `19/8`, `2.41056` / `2.46337`, Venetian-blinds `= 2.0` impossibility) & Ch. 84–101, 104 (`= 2.63895843…` 3-component exact value, Ch. 87 ordered-path & Ch. 94 corner windows, native 3D $S^2 \times S^2$ bound `> 3.002`).**

---

## 4. Companion Track (Reverse-Direction & Structural Monographs)

> **Strict Track Separation — Do Not Confuse with the Main Leaderboard:**  
> Companion monographs below study the **reverse / structural side** of the unit-square barrier problem—local variational geometry around Jones $U = 2.63895843\dots$, micro-shard limit condensation ($L \ge 4$, $L > 8/3$, $H \ge 8 - 3L$), and connected-trunk + dispersed-fog lower bounds. **They do NOT modify the unconditional general lower bound $L_Q \ge 2.2227660006$ or the `Barrier-Bench` main leaderboard (`Astra = 100`, `Latest` = `v0.9-astra-2.2227660006`).**

| Track / Release | Direction & Scope | Headline Theorems | Status |
|---|---|---|---|
| **Primary Track (`Latest`)**<br>[`v0.9-astra-2.2227660006`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.9-astra-2.2227660006) | **From Below** — Unrestricted planar sets $B \subset \mathbb{R}^2$ | $L_Q \ge 2.2227660006$ (724p / 124ch, `1.115T`-pair double-verified) | **`Astra = 100` Anchor** |
| **Companion #1**<br>[`companion-jones-junction-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0) | **From Above** — Closed barriers inside $Q$, 4 separated pieces ($d \downarrow 0$) | $m_{\text{seg}}(d) - m_4(d) = \left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 + O(d^4) \approx 3.964389\,d^3 > 0$; 2nd-arc onset $d_* \approx 0.0047601863\dots$ | **72p / 29ch, 11/11 local PASS** |
| **Companion #2**<br>[`companion-microshards-trunks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0) | **Anti-Fog / Micro-Shards & Trunks** — Varifold limits & trunk+fog models (in $\mathbb{R}^2$ & $Q$) | Pure fog $L \ge 4$; $H \ge 8 - 3L$ ($L > 8/3$ w/o full curves); $\varepsilon$-separation theorem; unrestricted single trunk $R + 0.88M \ge 1 + \sqrt{3}$; interior two-trunk $R + 0.97M \ge U$ | **62p / 30ch, 5/5 local PASS** |

### Companion #1:《Jones 接头与小间距最短屏障》(72p / 29ch, bundled with《四分量屏障定理与 Jones 等号》)
1. **Exact Quadratic Coincidence & Tail-Tilt Effect (Ch. 8–20):** $m_{\text{seg}}(d) = m_4(d) = U + C_* d^2 + o(d^2)$ with $C_* = \frac{\sqrt{2}(2 + 17\sqrt{3})}{24} \approx 1.852906364669\dots$ (tilting the tail cuts the quadratic coefficient from `2.575802…` down to `1.852906…`).
2. **Main Cubic Separation Theorem (Ch. 21–25):** For sufficiently small $d > 0$, the unique optimal 4-component barrier (up to square symmetry) has **3 straight segments + 1 curved right arm** (two tangents + a radius-$d$ circular arc of length $O(d^2)$ hugging $P_D$), beating 4 straight segments by $\left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 + O(d^4) \approx 3.9643894754\,d^3 > 0$.
3. **Branch Continuation & Second-Arc Bifurcation (Ch. 26–28):** 16 continuous Taylor-remainder interval tubes ($10^{-88}$ fixed-point arithmetic) track the 1-arc branch from $d = 0$ to exact first contact $d_* \in [0.00476018632243590820107394832, 0.00476018632243590820107394833]$, where a second arc locally saves $\approx 0.0001257337161\,(d - d_*)^2$.

### Companion #2:《微碎片究竟能藏在哪里》+《连通树干与分散材料》(62p / 30ch Twin Monograph)
1. **Self-Contained Single-Line Lemma & Pure-Fog Elimination (Book 1, Ch. 3–4 & 15):** Via an area-version Bang plank sign-flip, Alexandrov second differentiability, and $\det T = 1$ variational minimization, proves **without any independence assumption or external preprint** that every weak varifold limit of bounded-length barriers satisfies $f(\ell) \ge 2$ **or** $a(\ell) \ge 1$ a.e. — immediately forcing **$L \ge 4 > U$** whenever no single-depth atom exists ("pure fog").
2. **Micro-Shard Condensation & Direction-Conflict Theorem (Book 1, Ch. 5–10 & 16):** Using Emanuele Tasso's `arXiv:2511.12636` v2 Theorem 1.4 (explicitly isolating the dependency and noting/bypassing a reversed-inequality typo in Tasso's p. 37 truncation set via 0/1 indicator densities), proves that $0 < \rho < 1 \implies G \le \frac{2\rho^2}{1+\rho^2} < \rho$ and hence:
   - **General tangents:** $H \ge 8 - 3L$ (no full-density/aligned curves $\implies L > 8/3 \approx 2.6667 > U$; $L \le U \implies H > 0.08312$, diameter sum $> 0.05289$);
   - **Aligned tangents:** $H \ge 4 - L$ ($L \le U \implies H > 1.36104$, diameter sum $> 0.8661$; $\rho < 1$ everywhere $\implies L \ge 4$).
3. **Universal $\varepsilon$-Separation Theorem (Book 1, Ch. 11–13):** Any finite-segment barrier $B$ can be replaced by pairwise-disjoint, pairwise-non-parallel segments each shorter than $\delta$ with total length $< \mathcal{H}^1(B) + \varepsilon$ (strictly transverse to every line hitting $B$) — proving that ruling out tiny disjoint shards below Jones is equivalent to the full finite-segment Jones conjecture.
4. **Connected Trunks + Dispersed 2-Layer Material (Book 2, Ch. 1–14, Double-Verified):**
   - **1 connected trunk anywhere in $\mathbb{R}^2$ (unrestricted exterior protrusion!):** $R + 0.88M \ge 1 + \sqrt{3} \approx 2.73205$ (40-direction $\mathbb{Z}[\sqrt{3}]$ force table, double-verified across `280,300` / `283,911` states by `woodproof.py` & `woodsecond.py`; 24-direction gives `0.92`; interior-only trunk gives exact hand proof $R + \frac{\sqrt{3}}{2}M \ge 1 + \sqrt{3}$);
   - **$\le 2$ connected trunks inside $Q$:** $R + 0.97M \ge U = 2.63895843\dots$ (19 integer force rows double-verified across all `14,829` tree pairs by `saptest.py` & `sapdirect.py`); plus explicit counterexample & cut-repair bounds for 3–4 trunks.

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
```

### B. Companion #1 (`companion-jones-junction-v1.0`)

Attached under **Releases → `companion-jones-junction-v1.0`** (single-file kit, 45.2 MiB):
- `Jones-Junction-Small-Spacing-Monograph-72p-v1.0.pdf` (`sha256:14451056...`)
- `Jones-Junction-Small-Spacing-Monograph-72p-v1.0.html` (`sha256:234dbf36...`)
- `Jones-Junction-Small-Spacing-Verification-Kit-v1.0.zip` (`sha256:527ff2ec...`)

```bash
unzip Jones-Junction-Small-Spacing-Verification-Kit-v1.0.zip -d jones_iris
cd jones_iris/iris && python3 replay.py --current   # CPython 3.11+ stdlib only (~1 min)
```

### C. Companion #2 (`companion-microshards-trunks-v1.0`)

Attached under **Releases → `companion-microshards-trunks-v1.0`** (single-file kit, 2.4 MiB):
- `Micro-Shards-and-Trunks-Twin-Monograph-62p-v1.0.pdf` (`sha256:128ad97e...`)
- `Micro-Shards-Book1-v1.0.html` (`sha256:be3e479d...`)
- `Connected-Trunks-Book2-v1.0.html` (`sha256:17b6c888...`)
- `Micro-Shards-and-Trunks-Verification-Kit-v1.0.zip` (`sha256:d4be020c...`)

```bash
unzip Micro-Shards-and-Trunks-Verification-Kit-v1.0.zip -d forest_kit
cd forest_kit/forest && python3 replay.py   # CPython 3.11+ stdlib only (~16 sec; 56 SHA-256 + 5 verifiers)
```

---

## 6. Roadmap

- **Primary Track — Gen-1 Finale (`A = 2.227`):** Pass 1 (`557.4B` pairs) passed at base `2.2243017676`; Pass 2 (`1.115T` pairs) finishing to seal the single-center $r=2$ series.
- **Primary Track — Gen-2 Ignition (Breaking `< 2.2473944968` → `2.30+`):** Active multi-sphere + projection-position pricing + Ch. 87/94 ordered-path & corner-window program.
- **Companion Structural Track (In Progress):** Formalize & package tonight's additional verified results — `1/100` Jones spindle calibration (`= 2.63895843…`), exterior gap-patching polar integral (`≥ 1.0045188×` across 16,386 polygons), 1/3-core exterior bound (`2/3 + 1.973224 = 2.639891 > U`), circumcircle mist infimum (`1 + π/√2 ≈ 3.22144`), and counter-rotating boundary shell spectrum (`2 + ln(1+√2) ≈ 2.88137`, `2 + 2ln(1+√2) ≈ 3.76275`, `4`).
- **Lean 4 Formalization (WIP):** Formalize the problem statement in `Spec.lean` and verify submitted proof terms via `#print axioms`.
