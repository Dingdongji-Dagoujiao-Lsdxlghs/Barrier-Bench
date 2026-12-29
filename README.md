# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> **Main Benchmark Track (`v0.9`, 724-Page / 124-Chapter Edition + 119-Page Excerpt, Ongoing):** Research is actively ongoing. The **Astra = 100** unconditional self-contained 2D main anchor stands at **`L_Q ≥ 2.2227660006`** (563 verified files, 3D unit-cube slice transfer **`≥ 3.22330063900144`**), powered by a full-plane `A = 2.225` 32-tangent / 24-direction spatial certificate double-verified across **`557,448,517,312`** (Pass 1) and **`1,114,894,794,752`** (Pass 2, 1.115 trillion) starting region pairs, 5-function periodic angular continuation with 32 per-tangent translations, Ch. 122 double-tangent cubics, and 3-stage segmented adjacent-direction conversion. *(Update: the Gen-1 finale `A = 2.227` double full-plane pass has now completed at **`L_Q ≥ 2.2247292490`** — see [audit log](logs/full-plane-double-audit-2.2247292490.txt) and Section 6; `v0.9` remains `Latest` until the full `2.2247292490` monograph & verification kit are archived.)* A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.
>
> **Reverse-Direction / Structural Companion Track (Section 4 — Strictly Separated from `Astra = 100`):** Three independent peer-reviewable companion monographs exploring the problem **from the opposite / structural direction** (never altering the unconditional lower-bound anchor `v0.9`):
> - [`companion-jones-junction-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0) (72p / 29ch): Local variational geometry around Jones $U = 2.63895843\dots$ — proves **curved 4-component barriers strictly beat 4 straight segments at order $d^3$** by $\left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 \approx 3.964389\,d^3$.
> - [`companion-microshards-trunks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0) (62p / 30ch twin monograph): Anti-fog / micro-shard condensation & connected-trunk theory — proves **pure atomless fog $\ge 4$**, **$H \ge 8 - 3L$** ($L > 8/3$ w/o full curves), universal $\varepsilon$-separation, **unrestricted single trunk $R + 0.88M \ge 1 + \sqrt{3}$**, and **interior two-trunk $R + 0.97M \ge U$**.
> - [`companion-boundary-blades-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-boundary-blades-exterior-v1.0) (37p / 21ch): Boundary blades, eccentric circular shells & unrestricted exterior-of-disk barriers — proves the **exact thin-shell blade spectrum** ($2 + \operatorname{arsinh} 1 \approx 2.88137$, $2 + 2\operatorname{arsinh} 1 \approx 3.76275$, $4$) with **spontaneous chiral locking** under $180^\circ$ symmetry, **concentric circumcircle optimality** among all eccentric circular shells ($1 + \pi/\sqrt{2} \approx 3.22144$), **unrestricted exterior-of-any-enclosing-disk lower bound $> 2.76790 > U$**, far-field asymptotics $E_C(R) = \pi R + 2h + O(R^{-2})$, and **forced circumdisk interior mass $I > 0.00224$** for any barrier with $L \le U$.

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
  2. **Companion Track — Reverse / Structural, Anti-Fog & Exterior Results (Section 4):** Exact local variational theorems around $U = 2.63895843\dots$, micro-shard condensation & trunk+fog theorems, and boundary-blade / eccentric-shell / exterior-of-disk lower bounds.

---

## 2. Main Leaderboard Rules & Scoring Scale (Primary Track: From Below)

**Unconditional Main Leaderboard Rule:**  
Only **100% self-contained, unconditional general lower bounds** for unrestricted planar sets $B \subset \mathbb{R}^2$ with an archived self-contained verification kit qualify for the main anchor. Results relying on external unformalized tables/preprints (such as Youcheng Wang's `2612.08927v1` or Tasso's `2511.12636` v2), restricted subclasses (interior-only, finite component counts, small-spacing local theorems around $U$, trunk + fog models, boundary/exterior shells), or unbundled standalone logs are tracked separately in Sections 3, 4, and 6.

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

### Major Foundations Retained from `v0.1`–`v0.8`
- **Ch. 111 arbitrary opposite-side curve `L ≥ 2.351`, Ch. 113 `43%` two-branch spatial case-split, Ch. 117 ideal-$C$ absorption, & Ch. 118 grid-to-continuum convergence.**
- **Ch. 102–110 parity trilogy (`8/3`, `19/8`, `2.41056` / `2.46337`, Venetian-blinds `= 2.0` impossibility) & Ch. 84–101, 104 (`= 2.63895843…` 3-component exact value, Ch. 87 ordered-path & Ch. 94 corner windows, native 3D $S^2 \times S^2$ bound `> 3.002`).**

---

## 4. Companion Track (Reverse-Direction & Structural Monographs)

> **Strict Track Separation — Do Not Confuse with the Main Leaderboard:**  
> Companion monographs below study the **reverse / structural side** of the unit-square barrier problem—local variational geometry around Jones $U = 2.63895843\dots$, micro-shard limit condensation ($L \ge 4$, $L > 8/3$, $H \ge 8 - 3L$), connected-trunk + dispersed-fog lower bounds, and boundary-blade / eccentric-shell / exterior-of-disk obstructions. **They do NOT modify the unconditional general lower bound $L_Q \ge 2.2227660006$ or the `Barrier-Bench` main leaderboard (`Astra = 100`, `Latest` = `v0.9-astra-2.2227660006`).**

| Track / Release | Direction & Scope | Headline Theorems | Status |
|---|---|---|---|
| **Primary Track (`Latest`)**<br>[`v0.9-astra-2.2227660006`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/v0.9-astra-2.2227660006) | **From Below** — Unrestricted planar sets $B \subset \mathbb{R}^2$ | $L_Q \ge 2.2227660006$ (724p / 124ch, `1.115T`-pair double-verified) | **`Astra = 100` Anchor** |
| **Companion #1**<br>[`companion-jones-junction-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-jones-junction-v1.0) | **From Above** — Closed barriers inside $Q$, 4 separated pieces ($d \downarrow 0$) | $m_{\text{seg}}(d) - m_4(d) = \left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 + O(d^4) \approx 3.964389\,d^3 > 0$; 2nd-arc onset $d_* \approx 0.0047601863\dots$ | **72p / 29ch, 11/11 local PASS** |
| **Companion #2**<br>[`companion-microshards-trunks-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-microshards-trunks-v1.0) | **Anti-Fog / Micro-Shards & Trunks** — Varifold limits & trunk+fog models (in $\mathbb{R}^2$ & $Q$) | Pure fog $L \ge 4$; $H \ge 8 - 3L$ ($L > 8/3$ w/o full curves); $\varepsilon$-separation; unrestricted single trunk $R + 0.88M \ge 1 + \sqrt{3}$; interior two-trunk $R + 0.97M \ge U$ | **62p / 30ch, 5/5 local PASS** |
| **Companion #3**<br>[`companion-boundary-blades-exterior-v1.0`](https://github.com/Dingdongji-Dagoujiao-Lsdxlghs/Barrier-Bench/releases/tag/companion-boundary-blades-exterior-v1.0) | **Boundary Blades & Exterior Shells** — Thin $\partial Q$ shells, eccentric circular shells, & exterior of any enclosing disk | Thin-shell spectrum $2 + \operatorname{arsinh} 1 \approx 2.88137$, $2 + 2\operatorname{arsinh} 1 \approx 3.76275$, $4$ + spontaneous chirality; eccentric circle min $1 + \pi/\sqrt{2} \approx 3.22144$; **any enclosing-disk exterior $> 2.76790 > U$**; $E_C(R) = \pi R + 2h + O(R^{-2})$; forced circumdisk interior mass $I > 0.00224$ | **37p / 21ch, 32/32 SHA-256 + 2/2 local PASS** |

### Companion #1:《Jones 接头与小间距最短屏障》(72p / 29ch, bundled with《四分量屏障定理与 Jones 等号》)
1. **Exact Quadratic Coincidence & Tail-Tilt Effect (Ch. 8–20):** $m_{\text{seg}}(d) = m_4(d) = U + C_* d^2 + o(d^2)$ with $C_* = \frac{\sqrt{2}(2 + 17\sqrt{3})}{24} \approx 1.852906364669\dots$.
2. **Main Cubic Separation Theorem (Ch. 21–25):** For small $d > 0$, the unique optimal 4-component barrier (up to symmetry) has **3 straight segments + 1 curved right arm** beating 4 straight segments by $\left(\frac{17}{36} + \frac{871\sqrt{3}}{432}\right)d^3 + O(d^4) \approx 3.9643894754\,d^3 > 0$.
3. **Branch Continuation & Second-Arc Bifurcation (Ch. 26–28):** 16 Taylor-remainder interval tubes ($10^{-88}$ arithmetic) locate exact first contact $d_* \in [0.00476018632243590820107394832, 0.00476018632243590820107394833]$.

### Companion #2:《微碎片究竟能藏在哪里》+《连通树干与分散材料》(62p / 30ch Twin Monograph)
1. **Self-Contained Single-Line Lemma & Pure-Fog Elimination (Book 1, Ch. 3–4 & 15):** Proves **without independence or external preprints** that every weak varifold limit satisfies $f(\ell) \ge 2$ or $a(\ell) \ge 1$ a.e. $\implies$ pure atomless fog requires **$L \ge 4 > U$**.
2. **Micro-Shard Condensation & Direction-Conflict Theorem (Book 1, Ch. 5–10 & 16):** Using Emanuele Tasso's `arXiv:2511.12636` v2 Theorem 1.4 (explicitly isolating the dependency and bypassing a p. 37 reversed-inequality typo via 0/1 indicator densities), proves **$H \ge 8 - 3L$** (general tangents; $L > 8/3$ w/o full curves; $H > 0.08312$ for $L \le U$) and **$H \ge 4 - L$** (aligned tangents).
3. **Universal $\varepsilon$-Separation & Connected Trunks (Book 1 Ch. 11–13; Book 2 Ch. 1–14):** Any finite-segment barrier can be $\varepsilon$-separated into tiny pairwise-disjoint segments; unrestricted-position single trunk + 2-layer fog satisfies **$R + 0.88M \ge 1 + \sqrt{3}$** (`280,300`/`283,911` states double-verified); interior two-trunk + fog satisfies **$R + 0.97M \ge U$** (`14,829` tree pairs double-verified).

### Companion #3:《贴边叶片与圆外屏障》(37p / 21ch Monograph)
1. **Exact Thin-Shell Blade Spectrum, Cost Curve & Spontaneous Chirality (Ch. 1–9):** Via a self-contained Bang strip-flip two-endpoint lemma and layer-cake integral, proves that any sequence of barriers concentrating on $\partial Q$ (with arbitrary micro-blade orientations, allowed strictly outside $Q$) has exact minimal length **$2 + \operatorname{arsinh} 1 \approx 2.881374$** (unrestricted), **$2 + 2\operatorname{arsinh} 1 \approx 3.762747$** ($180^\circ$ or $90^\circ$ rotational symmetry), and **$4$** (local mirror-angle pairing + $180^\circ$ symmetry; **$3$** without global symmetry), governed by the exact unpaired-budget curve $L_m(A_0) = 2 + m\sinh(a - A_0/m) + A_0$. Equality under $180^\circ$ symmetry **forces spontaneous chiral locking** into a single $C_4$-symmetric handedness. Ch. 9 gives an explicit positive-thickness lower bound (`L_c > 2.644275 > U` at `d = 3.5e-8`, with forced shell-escape mass `M > 1.5269e-7`).
2. **Eccentric Circular Shells, Two-Wheel Kinematics & Blade-Swap Lemma (Ch. 10–15):** For any disk $D(C, R) \supset Q$ with $C \in Q^\circ$ and inradius $h = \frac{1}{2} - \|C\|_\infty$, thin circular shells with free blade angles have exact infimum **$\pi R + 2h$** (vs. $2R(\pi - \arccos(h/R))$ if tangent-aligned), minimized uniquely at the **concentric circumcircle** ($1 + \pi/\sqrt{2} \approx 3.221441$; any center with $|C| \ge 1/2$ forces $\ge \pi\sqrt{5}/2 \approx 3.512407$). Equality classifies all weak limits via a single Lipschitz centerline function $m(\psi)$ obeying the exact piston law **$dL_+ + dL_- = -2\,dd$** regardless of asynchronous wheel speeds. Ch. 13 constructs an explicit physical blade-swap motion preserving full opacity at every instant using **one spare rod** ($+O(1/n)$ length); Ch. 14 analyzes the double-stroke bifurcation threshold **$4b > a$**.
3. **Möbius Half-Twist & Unrestricted Exterior-of-Any-Enclosing-Disk Lower Bound (Ch. 16–21):** Exploiting the Möbius half-twist of the undirected line space $(\theta, p) \sim (\theta+\pi, -p)$, proves that at some angle both strip prices $P_\pm \ge 2a$ hold simultaneously—yielding:
   - **Exact far-field asymptotics** for unrestricted sets outside $D(C, R)$: **$E_C(R) = \pi R + 2h + O(R^{-2})$** (constant term `= 1` for centered $Q$);
   - **All enclosing disks ruled out below Jones:** For *every* disk $D(C, R) \supset Q$ (arbitrary center $C \in \mathbb{R}^2$, materials scattered arbitrarily far outside the disk), **$L > 2.76790 > U$** (8,192-grid outward-rounded exact rational certificate `wheelcert.py`: `> 2.767917137` for $|C| \le 0.09$, `> 2.858360023` for $0.09 \le |C| \le 0.25$, `> 2.8317` for $0.25 \le |C| < 0.5$, `> 3.5124` for $|C| \ge 0.5$; explicitly does *not* cover the 4 lunes between $\partial Q$ and the circumcircle);
   - **Forced circumdisk interior mass & far-field tail bound (Ch. 20):** Any unrestricted planar barrier with $L \le U$ must place at least **$I > 0.0022458$** length strictly inside the circumdisk $|X| < 1/\sqrt{2}$, and obeys $(1 - 1/(\sqrt{2}R)) M_R \le L - 2$.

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

### D. Companion #3 (`companion-boundary-blades-exterior-v1.0`)

Attached under **Releases → `companion-boundary-blades-exterior-v1.0`** (single-file kit, 1.5 MiB):
- `Boundary-Blades-and-Exterior-Shells-37p-v1.0.pdf` (`sha256:00ac3992...`)
- `Boundary-Blades-and-Exterior-Shells-37p-v1.0.html` (`sha256:a4431965...`)
- `Boundary-Blades-and-Exterior-Shells-Verification-Kit-v1.0.zip` (`sha256:821861e4...`)

```bash
unzip Boundary-Blades-and-Exterior-Shells-Verification-Kit-v1.0.zip -d wheel_kit
cd wheel_kit/wheel && python3 replay.py   # Python 3.9+ stdlib only (< 2 sec; 32 SHA-256 + wheelcert + wheeltest)
```

---

## 6. Roadmap

- **Primary Track — Gen-1 Finale (`A = 2.227` → `L_Q ≥ 2.2247292490`, Log Passed):** Both Pass 1 (`557,448,517,312` pairs, `1,873 s`) and Pass 2 (`1,114,894,794,752` pairs, `3,683 s`, depth 35, `0` failures), `2,049`-entry shift audit (`ALL 2049 ENTRIES AGREE`), and `u428` (`+428,000` billionths) Bernstein sharp-peak + 5,984-triple angular checks have all passed ([full verification log](logs/full-plane-double-audit-2.2247292490.txt), `5,735 s` total), closing `46.4%` of the gap from `v0.7` (`2.2028705`) to `2.25`. Promotion from `v0.9` to `v0.10` / `Latest` awaits archival of the complete self-contained monograph and verification kit.
- **Primary Track — Gen-2 Ignition (Breaking `< 2.2473944968` → `2.30+`):** Active multi-sphere + projection-position pricing + Ch. 87/94 ordered-path & corner-window program.
- **Companion Structural Track (In Progress):** Packaging the next exterior-shell & general-convex-shell batch — tangent-aligned convex shell exact min `= 3`, general convex shell swept-area law $dL = 2\,dA/c$, super-polynomial outer truncation $O(R^{-\infty})$, `1/40` square-collar convex shell preliminary `2.639495 > U`, and the all-ellipse family (`8,822` interior-center + `8,210` exterior-center intervals) **`> 2.91`**.
- **Lean 4 Formalization (WIP):** Formalize the problem statement in `Spec.lean` and verify submitted proof terms via `#print axioms`.
