# Barrier-Bench

**Measuring Absolute AI Research Capability via the Century-Old Unit-Square Opaque Set Problem**

> **Status (`v0.9`, 724-Page / 124-Chapter Edition + 119-Page Excerpt, Ongoing):** Research is actively ongoing. The **Astra = 100** unconditional self-contained 2D main anchor has surged another **`+0.0092886522`** (`+0.0198955006` over `v0.7`, closing **42.2%** of the gap from `v0.7` to `2.25`!) to **`L_Q ≥ 2.2227660006`** (563 verified files, 3D unit-cube slice transfer **`≥ 3.22330063900144`**), powered by a brand-new `A = 2.225` full-plane 32-tangent / 24-direction spatial certificate double-verified across **`557,448,517,312`** (Pass 1) and **`1,114,894,794,752`** (Pass 2, 1.115 trillion) starting region pairs, 5-function periodic angular continuation with 32 per-tangent translations (`2,049` tagged charges cross-checked by two independent C++ readers), 11 Ch. 122 double-tangent cubics, and 3-stage segmented adjacent-direction conversion. Also adds **Ch. 121《第十七个坐标》**, **Ch. 122《一条三次曲线在两侧相切》**, exact `≥ 8,169`-dimensional upward-curvature inertia verification (`horizon/inertia.py`), and a standalone **119-page executive excerpt PDF**. A machine-checked **Lean 4** verification harness (`Spec.lean` + `#print axioms`) is planned as work in progress.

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

## 3. What's New in `v0.9` (`724 pages / 124 chapters` + `119-page excerpt`, 563 verified files)

Compared to `v0.8` (687p / 122ch, `L_Q ≥ 2.2134773484`), **`v0.9`** climbs through three successive full-plane spatial tables (`A = 2.220 → 2.223 → 2.225`) to reach **`2.2227660006`** (**`+0.0092886522`** over `v0.8`; **`+0.0198955006`** over `v0.7`), raises the 3D unit-cube slice transfer bound to **`≥ 3.22330063900144`**, and closes out virtually every structural question of the 1st-generation single-center framework:

1. **New Unconditional General Record `L_Q ≥ 2.2227660006` (Ch. 115 & Ch. 119)**
   - **Full-Plane `A = 2.225` Double Verification (Ch. 115):** Certifies `A = 2.225` (`κA ≥ 2.2223041908`) across the entire plane (10,484 interior triangles + 1,182 unbounded exterior vertices, max bisection depth `35`) with two independent C++20 exact-integer verifiers:
     - Pass 1 (`horizon/verify.cpp`): **`557,448,517,312`** starting region pairs, `failure = 0`, `limit = 0`;
     - Pass 2 (`horizon/audit.cpp`): **`1,114,894,794,752`** (1.115 trillion) ordered pairs, `failed = 0`.
   - **5-Function Angular Continuation + 32 Per-Tangent Translations (Ch. 119 §5):** Raises $A = 2.225 \to B = 2.2254566$ (`2.2227602376`) using 5 complete periodic angular functions, 11 Ch. 122 double-tangent cubics, and 32 per-tangent shift vectors (`2,049` tagged charges cross-checked identically by `horizon/radius.cpp` & `horizon/shiftaudit.cpp`, flipping the matched-budget control from `-29,360` FAIL to `+3,113` PASS).
   - **Adjacent-Direction Fine Conversion & 3-Stage Segmentation (Ch. 119 §10–12):** Refines polyline conversion per adjacent direction (`2.2227644724`) and segments unpadded total price across 3 exact integer stages (`step01.json`–`step03.json`), reaching **`L_Q ≥ 2.2227660006`** (3D cube transfer **`≥ 3.22330063900144`**), while proving via `horizon/fold.py` (10 folded chains, primal = dual exact match) that segmented conversion only nudges the 297-mark 1st-gen ceiling from `2.2466746279` to **`2.2473944968`**.
   - **Exact Same-Table Continuation Ceilings (Ch. 119 §7–9):** Certifies via `horizon/limit.py` & `horizon/witness.cpp` that on this frozen `A = 2.225` spatial table, continuation cannot reach `2.22560815` (`κB < 2.2229116040`), and via a single self-pair witness (`vertex 1749, label 1`) bounds arbitrary appended inner-product dimensions at `< 2.226448`.

2. **Ch. 121《第十七个坐标》 — Exact Primal–Dual Closure on Dimension & Width Pricing**
   - On the fixed 16D `unpaid` base table (`margin = 264 / 2²¹`), proves **exact global optima** across all extra dimensions $m \ge 1$ and all `216,064` position-dependent non-negative width coefficients:
     - Extra inner-product dimensions alone ($m = 1 \dots \infty$): **`8993/33 = 272.515151… / 2²¹`** — saturated by **1 extra coordinate** (the 17th!), proved sharp by **2 marks**;
     - All `216,064` width coefficients alone: **`275.843829… / 2²¹`** — attained by 95 non-zeros, proved sharp by **18 dual pairs**;
     - Both combined: **`276.999635… / 2²¹`** (`+0.0000062` total!), still needing only **1 extra coordinate** on 7 non-zero rows.
   - Unified shared-fee 16D/32D/64D rational bisection (`horizon/equate.py`) pins the 16D→64D critical price gain inside `[0.00000583439, 0.00000583441]`.

3. **Ch. 122《一条三次曲线在两侧相切》 — Exact Moment-Optimal Cubic Upper Envelope (`horizon/moments.py`)**
   - Derives the closed-form optimal cubic upper bound $U(x) \ge (x-t)_{+}^2(x+2t)$ given three moments $(p, q, r)$, discovering the previously missed **double-tangent family** touching both sides of the cutoff $t$; certifies strict improvement on 21 of 64 sectors (`2.50403438 × 10⁻⁶` total savings, locally `CUBIC OPTIMUM VERIFIED`).

4. **Ch. 120 §6–8 High-Rank Non-Convexity Theorem (`horizon/inertia.py`) & Ch. 116 §9 Fixed-$D$ Ceiling (`horizon/locked.py`)**
   - Integer-verifies **`≥ 8,169` independent upward-curving AND `≥ 8,169` downward-curving directions** (`≥ 5,888` inside $Q$) even after fixing all 32 tangent ratios and all 408 projection hats (`BOTH SIGNS VERIFIED`), plus an explicit midpoint curvature lower bound for any $k$ chosen linear statistics—closing off low-dimensional global concavification.
   - Certifies via 303 rational marks (`horizon/threshold.json`) that freezing the `A = 2.225` angle matrix $(D, d)$ caps arbitrary spatial re-pricing & infinite-dimensional inner products strictly below **`2.2398928546`**.

5. **Standalone 119-Page Executive Excerpt (`Square-Barrier-Excerpt-119p-v0.9.pdf`)**
   - Opens with a 2-page visual comparison dashboard (Ch. 111 `2.351`, full-plane `2.2227660006`, `< 2.2473944968` ceiling, and 16D/32D/64D controlled ablations), followed by complete Ch. 109–124.

### Major Foundations Retained from `v0.1`–`v0.8`
- **Ch. 111 arbitrary opposite-side curve `L ≥ 2.351` (`16,768` binary & `31,637` ternary boxes), Ch. 113 `43%` two-branch spatial case-split, Ch. 117 ideal-$C$ absorption & `0 vs 1/4` pricing gap, & Ch. 118 norm-free grid-to-continuum convergence theorem.**
- **Ch. 102–110 parity trilogy (`8/3` zero interior odd pts, `19/8 = 2.375` for `≤ 3`, `2.41056` / `2.46337` concentric 4 pts, Venetian-blinds `= 2.0` impossibility, `> 1.347 × 10⁻⁷` pairing budget).**
- **Ch. 84–101, 104: exact 3-component `= 2.63895843…`, 4-side contact/rubber-band trilogy, `1/4` multi-layer mist leakage, Ch. 87 ordered-path & Ch. 94 20 moving corner windows refuting `2.362`, & native 3D $S^2 \times S^2$ unit-cube bound `> 3.002`.**

---

## 4. Downloads & Independent Verification

All `v0.9` release artifacts are attached under **Releases → `v0.9-astra-2.2227660006`**:

- `Square-Barrier-Monograph-724p-v0.9.pdf` (Full 724 pages, 124 chapters, 28.8 MiB)
- `Square-Barrier-Excerpt-119p-v0.9.pdf` (Executive 119-page excerpt covering visual dashboard + Ch. 109–124, 6.5 MiB)
- `Square-Barrier-Sources-and-Verification-Kit-724p-v0.9.zip.partaa` – `.partao` (15 split parts, 14 × 45 MiB + 1 × 7.9 MiB = 638 MiB total)

### Reassemble & Verify Checksums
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
cd barrier_v09
shasum -a 256 -c SHA256SUMS
```

### Run Key `v0.9` Verifiers (Python 3.11+ & C++20)
```bash
# 1. Ch. 115 angular 5,984-coeff check (2.2223041908) & complete Ch. 119/122 pipeline (2.2227660006)
python3 -IB reproduce.py horizon-angle
python3 -IB reproduce.py continue-price

# 2. Ch. 116 exact 1st-gen ceilings (< 2.2466746279, < 2.2398928546) & Ch. 120 8,169-dim inertia
python3 -IB reproduce.py ceiling
python3 -IB reproduce.py inertia

# 3. Ch. 111 opposite-side curve >= 2.351, Ch. 113–114 & 121 matched finite-grid closures
python3 -IB reproduce.py arch
python3 -IB reproduce.py matched --jobs 4

# 4. Full-plane A=2.225 Pass 1 (557.4B pairs) & Pass 2 (1.115T pairs) — multi-hour C++20 runs
python3 -IB -u reproduce.py horizon --jobs 4
python3 -IB -u reproduce.py horizon-audit --jobs 4
```

*(Local audit note: All **563/563** `SHA256SUMS` entries, `horizon/inertia.py` [`8,169` upward & downward directions], `horizon/moments.py` [Ch. 122 cubic optimum], `horizon/fold.py` [10-chain exact ceiling `2.2473944968`], `horizon/locked.py` [303-mark `< 2.2398928546`], `horizon/sector.py`, and the complete `continue-price` chain [`horizon/layout.py` reproducing `plane.layout` & `plane.raw` SHA-256 bit-for-bit, `horizon/radius.cpp` & `horizon/shiftaudit.cpp` matching all `2,049` tagged charges identically with `-ftrapv`, `horizon/retune.py`, `horizon/chordcheck.py` single & 3-stage `steps` certifying **`2.2227660006`**, and `horizon/limit.py` + `horizon/witness.cpp`] ran and passed locally. Full-plane C++ sweeps `horizon/verify.cpp` [`557.4B` pairs] and `horizon/audit.cpp` [`1.115T` pairs] were source-audited, compiled cleanly with `-std=c++20 -O3 -ftrapv`, and cross-checked against shipped logs and regenerated binary table hashes.)*

---

## 5. Roadmap

- **Generation-1 Final Polish (`A = 2.227`):** Ongoing full-plane verification (~`2.2248+`), completing the single-center $r=2$ series.
- **Generation-2 Ignition (Breaking `< 2.2473944968` → `2.30+`):** Targeting `horizon/interior.json` (297 off-grid marks) with multi-center / shifted-radius spheres, spatial center-of-mass symmetry breaking, oscillatory ray-phase kernels ($e^{i\omega t}$), and Ch. 87/94 ordered-path & corner-window constraints.
- **Lean 4 Formalization (WIP):** Formalize the problem statement in `Spec.lean` and verify submitted proof terms via `#print axioms`.
