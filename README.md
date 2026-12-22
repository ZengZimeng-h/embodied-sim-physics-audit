# Runtime Physical Realism Audit of Embodied Simulation Benchmarks

Advancing policy evaluation and Sim2Real transfer in embodied simulation places high demands on physical accuracy. Before optimizing contact fidelity, a foundational prerequisite is ensuring that the underlying physical parameters themselves lie within realistic bounds. Across open-source benchmarks, effective density, rotational inertia, surface friction, and robot actuation limits are four parameters that frequently deviate from physical reality. We conduct a solver-level runtime audit of 15 open-source embodied simulation benchmarks and outline actionable engineering safeguards.

**[Open the interactive report](https://zengzimeng-h.github.io/embodied-sim-physics-audit/)** · [Download the offline HTML](https://github.com/ZengZimeng-h/embodied-sim-physics-audit/raw/refs/heads/main/report.html)

Watch synchronized replays in slow motion, adjust the physics parameters, and filter the audit tables in your browser.

### Physics tests

<table>
<tr>
<td width="50%" valign="top">

**Density** · LIBERO skillet<br>Equal-mass impact · ρ = 100 kg/m³

https://github.com/user-attachments/assets/6f0b56ed-a88e-4c54-9aa2-060c908b921e

</td>
<td width="50%" valign="top">

**Inertia** · RoboTwin 2.0 alarm clock<br>Off-center impact · I = 7.31 mL²

https://github.com/user-attachments/assets/d4335449-998f-4591-9b7c-7ad4e7ed8532

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Friction** · robomimic claw hammer<br>Ramp test · μ = 4.0 vs. 0.50

https://github.com/user-attachments/assets/a70ae302-ea61-46ad-8ebd-b97e6acf33e3

</td>
<td width="50%" valign="top">

**Torque** · LIBERO Panda wrist<br>J5 load test · ±80 vs. ±12 N·m

https://github.com/user-attachments/assets/00324979-2165-45f8-8c55-0a7ff6f03097

</td>
</tr>
</table>

**Watch all 32 videos** · [Trajectory replays](#replays) · [Steel ball impacts](#impacts) · [Off-center impacts](#rotation) · [Ramp tests](#ramps)

[Benchmark results](#results) · [Density](#density) · [Inertia](#inertia) · [Friction](#friction) · [Actuation](#actuation) · [Recommendations](#recommendations) · [Limitations](#limitations)

| Finding | Benchmarks | Audit result |
| --- | --- | --- |
| Low Effective Asset Density | **13 / 15** | Below physical lower bound (28.2% of assets) |
| Inertia Exceeding Physical Bound | **10 / 15** | Assets 7/15 · Robots 8/15 · 3 violate triangle inequality |
| Elevated Surface Friction | **7 / 15** | Sliding μ ≥ 3 (1.2%) · incl. material binding gaps |
| Actuator / Joint Limits Above Hardware | **13 / 15** | Benchmarked against datasheets & conservative bounds |

- **Engines** — Isaac Sim / PhysX · MuJoCo · SAPIEN · PyBullet · CoppeliaSim / Bullet
- **Method** — Direct solver-runtime readback
- **Robot Coverage** — Supported robots across all 15 benchmarks
- **Scope** — December 2026 repository snapshots

## Background and audit method

Due to the throughput limits, hardware costs, and safety risks of real-world evaluation, embodied AI research relies heavily on physics simulation benchmarks. When policies exhibit performance drops during Sim2Real transfer, discussions typically focus on visual domain gaps, sensor noise, or contact solver approximations—often assuming that the underlying physical parameters configured in the simulator already satisfy basic real-world constraints.

Figure 1 illustrates what happens when this assumption breaks down: in tasks sensitive to contact dynamics, unrealistic parameters alter both isolated physical responses (Fig. 1A) and closed-loop trajectory outcomes when only a single parameter is restored to a realistic range (Fig. 1B → 1C). To map these parameter deviations systematically, we initialize each benchmark in its native physics engine and read back the effective runtime parameters of interactive assets and robot embodiments directly from the solver (Table 1).

**Figure 1 · Controlled Physics Tests (A) and Single-Parameter Trajectory Replays (B / C) Across Four Parameter Classes**

Columns show native assets and public demonstrations from LIBERO, RoboTwin 2.0, robomimic, and RoboCasa365. **B** and **C** replay the exact same action sequence, differing only in restoring the single target parameter to a realistic physical range.

| Parameter | Benchmark | A · Physics test | B → C · Single-parameter replay |
| --- | --- | --- | --- |
| Effective Density | LIBERO | 50 g skillet knocked away by equal-mass bead | Adjusted to 359 g: original lift deviates |
| Rotational Inertia | RoboTwin 2.0 | High-inertia clock barely rotates on impact | Restored inertia causes pose deflection |
| Surface Friction | robomimic | μ = 4.0 hammer holds until 62° tilt | Handle at μ = 0.50 slips during handover |
| Joint Torque | LIBERO / RoboCasa | ±80 N·m wrist holds overloaded cantilever | Restored ±12 N·m saturates & deviates |

<a name="replays"></a>

### Single-parameter trajectory replays

<table>
<tr><th width="50%">B · Original parameters</th><th width="50%">C · Adjusted parameters</th></tr>
<tr>
<td width="50%" valign="top">

**LIBERO · Lift the skillet**<br>m = 50 g

https://github.com/user-attachments/assets/9307c716-18ba-4e7a-bbd9-553c16f3cc7a

</td>
<td width="50%" valign="top">

**LIBERO · Lift the skillet**<br>m = 359 g

https://github.com/user-attachments/assets/fd297cb1-c754-45dd-9414-59b1eea751f5

</td>
</tr>
<tr>
<td width="50%" valign="top">

**RoboTwin 2.0 · Empty the bin**<br>I = 2.80 mL²

https://github.com/user-attachments/assets/dbbeac8e-651c-41b6-b1d3-ab467c121432

</td>
<td width="50%" valign="top">

**RoboTwin 2.0 · Empty the bin**<br>I = 0.13 mL²

https://github.com/user-attachments/assets/fc9f742e-14e7-4640-8add-dbd77cf80f9a

</td>
</tr>
<tr>
<td width="50%" valign="top">

**robomimic · Pass the hammer**<br>μ = 4.0

https://github.com/user-attachments/assets/9d4dd099-beaf-4e1c-8d69-df57e6e394d9

</td>
<td width="50%" valign="top">

**robomimic · Pass the hammer**<br>μ = 0.50

https://github.com/user-attachments/assets/eb8a2158-2df9-455d-a86a-08697940a1bb

</td>
</tr>
<tr>
<td width="50%" valign="top">

**RoboCasa365 · Turn on the oven**<br>τ₅ = ±80 N·m

https://github.com/user-attachments/assets/6466a60d-ae36-4f4d-bead-b293adf12142

</td>
<td width="50%" valign="top">

**RoboCasa365 · Turn on the oven**<br>τ₅ = ±12 N·m

https://github.com/user-attachments/assets/450ceabe-ec84-4327-be84-b0fb665140b4

</td>
</tr>
</table>

<details>
<summary>View the 12 experiments and their reference conditions</summary>

**A · LIBERO · Skillet vs. Equal-Mass Steel Ball**

- Runtime — ρ = 100 kg/m³ (m = 50 g)
- Reference — Real metal cookware \~2,700–7,800 kg/m³ (\~359 g+ at this size)
- Observation — At 50 g (ρ = 100 kg/m³), the skillet is knocked away by a tiny steel ball (7,850 kg/m³) of identical mass.

**A · RoboTwin 2.0 · Alarm Clock Off-Center Impact**

- Runtime — I_max = 7.31 mL²
- Reference — Bounding-box physical upper bound ≤ 0.75 mL² (geometry-consistent \~0.13–0.17 mL²)
- Observation — Left: native inertia (7.31 mL²) suppresses rotation under off-center impact. Right: recomputing geometry-consistent inertia restores natural rotation.

**A · robomimic · Claw Hammer Ramp Slide Comparison**

- Runtime — Native hammer handle friction μ = 4.0
- Reference — Typical wood/metal tool μ = 0.50 (slip angle 26.6°)
- Observation — Same hammer on a 5°/s tilting ramp: native μ = 4.0 holds until \~62° (left), while μ = 0.50 slides naturally at 29.1° (right).

**A · LIBERO · Panda J5 External Torque Test**

- Runtime — Simulated Panda J5 limit ±80 N·m (6.67× hardware max)
- Reference — Franka Panda official hardware datasheet max torque ±12 N·m
- Observation — Under an identical −26 N·m external load, ±80 N·m holds the cantilever upright (left, 3.0° peak deflection), whereas restoring ±12 N·m causes it to drop (right, 108.9°).

**B · LIBERO · Lift Skillet onto Rack**

- Runtime — Native m = 50 g (ρ = 100 kg/m³)
- Reference — Control: identical public demonstration actions
- Observation — With native m = 50 g, replaying the public demonstration smoothly lifts and places the skillet onto the rack.

**B · RoboTwin 2.0 · Dump Desktop Trashbin**

- Runtime — Native 063_tabletrashbin I = 2.80 mL² (m = 10 g)
- Reference — Control: identical public demonstration actions
- Observation — High native inertia (2.80 mL²) damps angular acceleration during contact and pouring; the demonstration completes as recorded.

**B · robomimic · Bimanual Hammer Handover**

- Runtime — Native TwoArmTransport demo_1 handle μ = 4.0
- Reference — Control: identical public demonstration actions
- Observation — Under native μ = 4.0, the left arm lifts the hammer, hands it off mid-air to the right arm, and places it into the bin.

**B · RoboCasa365 · Turn On Toaster Oven**

- Runtime — Native Panda J5 τ₅ = ±80 N·m (TurnOnToasterOven EP80)
- Reference — Measured demo peak 39.43 N·m (3.29× hardware max)
- Observation — With ±80 N·m allowed, wrist J5 sustains a 39.43 N·m peak load and turns the timer knob to 1.89 rad (108.3°).

**C · LIBERO · Lift Skillet onto Rack**

- Runtime — Single-parameter adjustment: m = 50 g → 359 g
- Reference — Action trajectory and all other parameters unchanged
- Observation — Keeping actions identical and updating only the skillet mass to a realistic 359 g, the original trajectory fails to lift and seat it stably.

**C · RoboTwin 2.0 · Dump Desktop Trashbin**

- Runtime — Single-parameter adjustment: I = 2.80 → 0.13 mL²
- Reference — Mass, geometry, and actions unchanged (all 3 replays deviate)
- Observation — Restoring geometry-consistent inertia (0.13 mL²) yields realistic angular deflection upon contact, causing the original trajectory to miss the target.

**C · robomimic · Bimanual Hammer Handover**

- Runtime — Single-parameter adjustment: handle μ = 4.0 → 0.50
- Reference — Action sequence and all other parameters unchanged
- Observation — Lowering only the handle friction to a realistic μ = 0.50 causes the hammer to slip out of the gripper during mid-air handover and fall.

**C · RoboCasa365 · Turn On Toaster Oven**

- Runtime — Single-parameter adjustment: Panda J5 τ₅ = ±80 → ±12 N·m
- Reference — Franka Panda datasheet J5 max torque (actions & other params unchanged)
- Observation — Restoring J5 to the hardware max ±12 N·m causes torque saturation at peak load; the trajectory deviates and the knob stays at 0.00 rad.

</details>

<a name="results"></a>

## Runtime Physics Parameter Audit Across 15 Open-Source Benchmarks

**Table 1** · Cells report flagged items / total audited assets (or robot configurations) across effective density, inertia triangle inequality, inertia bounding-box upper bound, elevated sliding friction (μ ≥ 3), and robot joint/torque exceedance.

### Interactive assets

| Benchmark / engine | Low density | I₁ + I₂ &lt; I₃ | I<sub>max</sub> &gt; mL² | Friction μ ≥ 3 |
| --- | --- | --- | --- | --- |
| **RoboTwin 2.0**<br>SAPIEN 3.0 | **419** / 500 (84%) | 0 / 500 | **377** / 500 (75%) | 0 / 500 |
| **RoboCasa365**<br>MuJoCo 3.3.7 | **404** / 587 (69%) | 0 / 587 | 0 / 587 | **30** / 600 (5.0%) |
| **MolmoSpaces**<br>MuJoCo 3.5.0 | **207** / 1,443 (14%) | 0 / 1,443 | 0 / 1,443 | 0 / 1,443 |
| **RoboDojo**<br>Isaac 5.1 / OpenUSD | **8** / 503 (1.6%) | 0 / 503 | **11** / 503 (2.2%) | **1** / 504 (0.2%) |
| **PackLab**<br>PyBullet 3.2.7 | **85** / 500 (17%) | 0 / 500 | 0 / 500 | 0 / 500 |
| **BEHAVIOR-1K**<br>Isaac 6.0 / PhysX | **33** / 243 (14%) | 0 / 243 | 0 / 243 | 0 / 243 |
| **ManiSkill3**<br>SAPIEN 3.0.0b1 | **2** / 186 (1.1%) | 0 / 186 | 0 / 186 | **2** / 187 (1.1%) |
| **RLBench**<br>CoppeliaSim / Bullet | **20** / 176 (11%) | **29** / 176 (16%) | **3** / 176 (1.7%) | 0 / 176 |
| **RoboLab**<br>Isaac 6.0 / PhysX | 0 / 143 | 0 / 143 | 0 / 143 | **15** / 143 (10%) |
| **LIBERO**<br>MuJoCo 2.3.2 | **25** / 30 (83%) | 0 / 30 | **3** / 30 (10%) | 0 / 33 |
| **LIBERO-plus**<br>MuJoCo 2.3.2 | **25** / 43 (58%) | 0 / 43 | **3** / 43 (7.0%) | 0 / 46 |
| **MimicGen**<br>MuJoCo 2.3.2 | **20** / 37 (54%) | 0 / 37 | **4** / 37 (11%) | **2** / 43 (4.7%) |
| **SIMPLER**<br>SAPIEN 2.2.2 | 0 / 30 | 0 / 30 | 0 / 30 | 0 / 30 |
| **robomimic**<br>MuJoCo 3.3.7 | **5** / 14 (36%) | 0 / 14 | 0 / 14 | **1** / 14 (7.1%) |
| **G1 Factory**<br>Isaac 6.0 / PhysX | **1** / 6 (17%) | 0 / 6 | **1** / 6 (17%) | **2** / 6 (33%) |
| **Total** | **1,254** / 4,441 (28.2%) | **29** / 4,441 (0.7%) | **402** / 4,441 (9.1%) | **53** / 4,468 (1.2%) |
| Benchmarks flagged | 13 / 15 | 1 / 15 | 7 / 15 | 7 / 15 |

### Robots and joints

| Benchmark | Low link density | I₁ + I₂ &lt; I₃ | I<sub>max</sub> &gt; mL² | Joint & torque limits |
| --- | --- | --- | --- | --- |
| **RoboTwin 2.0** | 0 / 5 | 0 / 5 | **2** / 5 | **5** / 5 (100%) |
| **RoboCasa365** | 0 / 21 | 0 / 21 | **6** / 21 | **16** / 21 (76%) |
| **MolmoSpaces** | 0 / 4 | 0 / 4 | 0 / 4 | 0 / 1 |
| **RoboDojo** | 0 / 2 | 0 / 2 | 0 / 2 | **1** / 2 (50%) |
| **PackLab** | — | — | — | No robot |
| **BEHAVIOR-1K** | **1** / 15 | **1** / 15 | 0 / 15 | **5** / 14 (36%) |
| **ManiSkill3** | 0 / 21 | **3** / 21 | **5** / 21 | **20** / 20 (100%) |
| **RLBench** | 0 / 5 | 0 / 5 | **5** / 5 | **3** / 5 (60%) |
| **RoboLab** | 0 / 2 | 0 / 2 | 0 / 2 | **1** / 2 (50%) |
| **LIBERO** | 0 / 1 | 0 / 1 | **1** / 1 | **1** / 1 (100%) |
| **LIBERO-plus** | 0 / 1 | 0 / 1 | **1** / 1 | **1** / 1 (100%) |
| **MimicGen** | 0 / 4 | 0 / 4 | **2** / 4 | **1** / 4 (25%) |
| **SIMPLER** | 0 / 2 | 0 / 2 | 0 / 2 | **2** / 2 (100%) |
| **robomimic** | 0 / 1 | 0 / 1 | **1** / 1 | **1** / 1 (100%) |
| **G1 Factory** | 0 / 1 | 0 / 1 | 0 / 1 | **1** / 1 (100%) |

### Detailed audit by benchmark

<details>
<summary>RoboTwin 2.0 · Tabletop · SAPIEN 3.0 · 5 robots</summary>

**Audit Scope & Key Findings**

Covers 500 tabletop dynamic assets (native SAPIEN 3.0 PhysX readback). Default import assigns mass=0.01 kg without rescaling inertia, leaving 83.8% underweight and 75.4% above the inertia bound (including all 29 articulated objects); all 466 static background surfaces have normal friction.

**Effective Density Breakdown (Dynamic Assets: 500)**

- **Clearly below physical lower bound:** 419 / 500 (83.8%)
- **Feasible empty / light if filled:** 44 items (incl. filled upper bound 92.6%)
- **Plausibly light or hollow:** 1 item

**Robots & Joints Summary**

- **Supported Robots:** 5 robots
- **Body Checks:** Low density 0/5 · Triangle ineq. 0/5 · Inertia scale 2/5 · Friction 0/5
- **Joint & Torque Limits:** 5/5 physical exceeded

**Robot Rigid-Body Readback**

Density: all 5 robots pass after merging rigidly welded fixed-joint groups (Aloha base_link/box1_Link weld to 132.4 kg inertial_link + 3.74 kg box2_Link = 137.8 kg). Inertia scale (2/5): ur5-wsg WSG-50 gripper links set I=1.0 kg·m² (exceeding mL² by thousands of times; base link 28–39×); Aloha 6 rotating wheels exceed mL² by 71.7–125.2×. Triangle inequality and friction are normal.

**Joint Limits & Actuator Torques**

All 5 official robots exceed limits (incl. UR5-WSG & Franka Panda): runtime loader does not pass force_limit, leaving torque unbounded (+inf); ARX-X5 / Aloha set ±573° and 100 N·m (wrist DM-J4310 peak 7.0 N·m; public demo twists J6 to −359.3°); PiPER J3 allows backward folding; UR5 wrist 100 vs 28 N·m.

**Readback Scope & Cross-View**

All 5 official robots read back in native SAPIEN 3.0.0b1

</details>

<details>
<summary>RoboCasa365 · Room-Scale · MuJoCo 3.3.7 · 21 robots</summary>

**Audit Scope & Key Findings**

Samples 500 graspable objects and 100 articulated kitchen fixtures (13 fixed fixtures have no dynamic mass and enter friction only, giving 600 friction items) via MuJoCo 3.3.7. Uniform density=100 makes 68.8% underweight; all 30 elevated-friction items come from articulated fixtures (up to μ=100), while walls/floors are 0.

**Effective Density Breakdown (Dynamic Assets: 587)**

- **Clearly below physical lower bound:** 404 / 587 (68.8%)
- **Feasible empty / light if filled:** 51 item (incl. filled upper bound 77.5%)
- **Plausibly light or hollow:** 57 items

**Robots & Joints Summary**

- **Supported Robots:** 21 robots
- **Body Checks:** Low density 0/21 · Triangle ineq. 0/21 · Inertia scale 6/21 · Friction 0/21
- **Joint & Torque Limits:** 16/21 exceeded

**Robot Rigid-Body Readback**

Density: all 21 robots pass (Baxter 351 g hollow wrist shell and Unitree B1 29.5 kg chassis are physically realistic). Inertia scale (6/21): PR2 6 arm roll links (up to 69.3×), Sawyer 2 gripper fingers (66.6×), Panda/Omron 8 arm/finger links (up to 62.9×), TIAGo 14 groups (up to 32.1×), YuMi 12 arm links (up to 12.6×), SpotArm wrist link (1.57×). Triangle inequality and friction are normal.

**Joint Limits & Actuator Torques**

16/21 robots exceed actuator/joint limits: Fourier GR-1 (all 32 joints, whole-body peak ≤300 N·m) and Unitree H1 (10 leg joints, knee peak 360 N·m) are set to ±20,000 N·m (≥55–66.7×); Panda J5 ±80 vs 12 N·m; Jaco, YuMi, Z1, ARX-X5 also exceed hardware limits (TIAGo has left/right mirror inconsistency; Kinova3 J5 32 N·m is within 34 N·m datasheet peak and excluded).

**Readback Scope & Cross-View**

All 21 robosuite-ecosystem robots read back in native MuJoCo 3.3.7

</details>

<details>
<summary>MolmoSpaces · Room-Scale · MuJoCo 3.5.0 · 4 robots</summary>

**Audit Scope & Key Findings**

Covers 528 household/office dynamic and articulated CAD categories (1,443 items, excluding static walls/floors). Inertia and friction pass completely (including all 4,028 static surfaces); 14.3% are clearly underweight, with 91 containers feasible empty but light if filled.

**Effective Density Breakdown (Dynamic Assets: 1,443)**

- **Clearly below physical lower bound:** 207 / 1,443 (14.3%)
- **Feasible empty / light if filled:** 91 item (incl. filled upper bound 20.7%)
- **Plausibly light or hollow:** 76 items

**Robots & Joints Summary**

- **Supported Robots:** 4 robots
- **Body Checks:** Low density 0/4 · Triangle ineq. 0/4 · Inertia scale 0/4 · Friction 0/4
- **Joint & Torque Limits:** 0/1 physical exceeded

**Robot Rigid-Body Readback**

All 4 official evaluation configurations read back in MuJoCo 3.5.0 pass density, triangle inequality, inertia scale, and friction (0/4 flagged).

**Joint Limits & Actuator Torques**

Franka FR3 joint limits and max torques match the official hardware datasheet (0/1 exceeded; the other 3 are floating-gripper variants with no physical counterpart).

**Readback Scope & Cross-View**

All 4 official configurations read back in native MuJoCo 3.5.0

</details>

<details>
<summary>RoboDojo · Room-Scale · Isaac 5.1 / OpenUSD · 2 robots</summary>

**Audit Scope & Key Findings**

Comprises 296 live Isaac Sim 5.1 objects (295 dynamic + 1 static) and 208 OpenUSD-parsed assets. Density is mostly well-calibrated (only 8 explicitly light assets, e.g., 150 g bottle, 209 g toaster); all 11 inertia exceedances occur in live-loaded dynamic objects; in the initial snapshot, 1 asset declared μ=10,000 in its material layer (unbound to collider, so solver applied 0.50). **Aligned with RoboDojo Verified v1.1 (2026-12-01):** upstream added pre-reset `strongerThanDescendants` physics material binding in `rigid.py / articulation.py`, fixed default rigid static/dynamic friction from 0.6/1.5 to 0.5/0.5, and proportionally scales diagonal inertia when clamping mass to [0.05, 0.5] kg; however, the dimensionless ratio q = I<sub>max</sub>/(mL²) of USD assets with oversized authored inertia remains unchanged under uniform scaling.

**Effective Density Breakdown (Dynamic Assets: 503)**

- **Clearly below physical lower bound:** 8 / 503 (1.6%)
- **Feasible empty / light if filled:** 6 items (incl. filled upper bound 2.8%)
- **Plausibly light or hollow:** 23 items

**Robots & Joints Summary**

- **Supported Robots:** 2 robots
- **Body Checks:** Low density 0/2 · Triangle ineq. 0/2 · Inertia scale 0/2 · Friction 0/2
- **Joint & Torque Limits:** 1/2 physical exceeded

**Robot Rigid-Body Readback**

Both ARX-X5 and Franka Panda read back in Isaac Sim 5.1 pass density, triangle inequality, inertia scale, and friction (0/2 flagged).

**Joint Limits & Actuator Torques**

1/2 robots exceeded: across 100 official layouts, ARX-X5 sets J1–J5 to ±573° (above ±180° single-turn bound) and all joints to 100 N·m (wrist DM-J4310 peak 7.0 N·m, ≥14.3×); verified against RoboDojo Verified v1.1 (Dec 2026), both `x5.py` (100 N·m) and `X5A.urdf` (±573°) remain unchanged; Franka Panda in 4 layouts matches hardware specs.

**Readback Scope & Cross-View**

ARX-X5 + Panda read back in native Isaac Sim 5.1

</details>

<details>
<summary>PackLab · 3D Packing · PyBullet 3.2.7 · No robot</summary>

**Audit Scope & Key Findings**

500 deduplicated packing boxes uniformly assigned mass=1.0 kg. Checked against a single-wall corrugated empty-box shell lower bound (0.70 kg/m² × surface area): 85 items (17.0%) are lighter than an empty shell, and 302 (60.4%) are feasible empty but light as loaded parcels; inertia and friction are normal.

**Effective Density Breakdown (Dynamic Assets: 500)**

- **Clearly below physical lower bound:** 85 / 500 (17.0%)
- **Feasible empty / light if filled:** 302 items (incl. filled upper bound 77.4%)
- **Plausibly light or hollow:** 64 items

**Robots & Joints Summary**

This benchmark is a 3D bin-packing environment with no robot embodiment or joints.

**Robot Rigid-Body Readback**

High-level 3D bin-packing environment that places boxes directly and settles them under gravity in PyBullet; no robot arm or gripper URDF is instantiated.

**Joint Limits & Actuator Torques**

Total articulated robot joints = 0; joint limits and actuators do not apply.

**Readback Scope & Cross-View**

Native PyBullet 3.2.7 scene readback (no robot embodiment)

</details>

<details>
<summary>BEHAVIOR-1K · Room-Scale · Isaac 6.0 / PhysX · 15 robots</summary>

**Audit Scope & Key Findings**

Covers 243 unique real dynamic objects across all 194 unencrypted public task configs (excluding collider-free semantic trigger links). Structural link inertia and friction are within normal bounds (0/962 building surfaces flagged); 33 items (13.6%) are clearly underweight (e.g., heavily scaled cabinets and glass doors).

**Effective Density Breakdown (Dynamic Assets: 243)**

- **Clearly below physical lower bound:** 33 / 243 (13.6%)
- **Feasible empty / light if filled:** 24 items (incl. filled upper bound 23.5%)
- **Plausibly light or hollow:** 44 items

**Robots & Joints Summary**

- **Supported Robots:** 15 robots
- **Body Checks:** Low density 1/15 · Triangle ineq. 1/15 · Inertia scale 0/15 · Friction 0/15
- **Joint & Torque Limits:** 5/14 physical exceeded

**Robot Rigid-Body Readback**

Density: LoCoBot drive wheels wheel_left/right_link (80 cm³ at 10 g, ρ = 124.7–126.1 kg/m³) are clearly underweight (TIAGo fixed column welds to 48 kg base and passes; 0.66 kg hollow head shell is realistic). Triangle inequality: 6 movable TIAGo links (arm_left/right_1_link and 4 gripper fingers) violate I1+I2≥I3 and persist in PhysX. Inertia scale and friction are normal.

**Joint Limits & Actuator Torques**

5/14 physical robots exceed limits (1 additional BehaviorRobot is a virtual VR avatar): UR5e wrist 100 vs 28 N·m and velocity 100 vs 3.14 rad/s; Stretch 12 wrist/head/gripper axes hardcoded to 100 N·m (servo stall 1.5–4.1 N·m); R1, A1, and TIAGo also flagged.

**Readback Scope & Cross-View**

All 15 exported robot USDs read back in native Isaac Sim 6.0 / PhysX

</details>

<details>
<summary>ManiSkill3 · Multi-Task · SAPIEN 3.0.0b1 · 21 robots</summary>

**Audit Scope & Key Findings**

Instantiates 36 manipulation environments plus public YCB (78), BridgeV2 Real2Sim (6), and ReplicaCAD/MS-HAB (80) pools (187 unique interactive assets: 186 dynamic + 1 fixed turntable). Two scaled furniture parts are clearly underweight; PushT T-block (μ=3.0) and TriFinger RotateCube (μ=5.0) reach the friction threshold (0/108 static surfaces flagged).

**Effective Density Breakdown (Dynamic Assets: 186)**

- **Clearly below physical lower bound:** 2 / 186 (1.1%)
- **Feasible empty / light if filled:** 4 items (incl. filled upper bound 3.2%)
- **Plausibly light or hollow:** 3 items

**Robots & Joints Summary**

- **Supported Robots:** 21 robots
- **Body Checks:** Low density 0/21 · Triangle ineq. 3/21 · Inertia scale 5/21 · Friction 0/21
- **Joint & Torque Limits:** 20/20 physical exceeded

**Robot Rigid-Body Readback**

Density: all 21 configurations pass (Fetch welded lift column 11.12 kg and Ability Hand 5.5 g silicone fingertips are realistic); all friction ≤2.0. Triangle inequality (3/21): Fetch gripper fingers, xArm6 link2/3, and 10 Allegro Hand phalanges. Inertia scale (5/21): xArm7 Ability Hand 5 links (up to 25.3×), Allegro (16.2×), Fetch gripper (6.96×), WidowX 250S gripper (2.46×), Panda link1 (2.33×).

**Joint Limits & Actuator Torques**

All 20 physical robots exceed limits (1 DMControl Humanoid is virtual): 8 physical robots (UR10e, WidowX 250S, Google Robot, Go2, Stompy, etc.) leave force_limit at 10¹⁰–3.4×10³⁸ N·m (unbounded); Panda, SO-100 (stall 2.94 N·m), Koch (0.52–1.5 N·m), G1, H1 set 100 N·m; xArm7 sets 500 N·m (wrist bound ≤35 N·m, ≥14.3×); Allegro sets 50 vs 0.70 N·m (71.4×).

**Readback Scope & Cross-View**

All 21 registered embodiments read back in native SAPIEN 3.0.0b1 (CPU PhysX)

</details>

<details>
<summary>RLBench · Tabletop · CoppeliaSim / Bullet · 5 robots</summary>

**Audit Scope & Key Findings**

Loads all 106 official tasks and deduplicates at the part level (176 unique dynamic parts). The only benchmark flagged for asset-level triangle-inequality violations (29 items, 16.5%, across 27+ tasks); 20 items are clearly underweight and 3 exceed the inertia bound; friction is normal.

**Effective Density Breakdown (Dynamic Assets: 176)**

- **Clearly below physical lower bound:** 20 / 176 (11.4%)
- **Feasible empty / light if filled:** 0 items (incl. filled upper bound 11.4%)
- **Plausibly light or hollow:** 1 item

**Robots & Joints Summary**

- **Supported Robots:** 5 robots
- **Body Checks:** Low density 0/5 · Triangle ineq. 0/5 · Inertia scale 5/5 · Friction 0/5
- **Joint & Torque Limits:** 3/5 physical exceeded

**Robot Rigid-Body Readback**

Density, triangle inequality, and friction pass (0/5). Inertia scale (5/5, 31/80 movable links): Panda 10/12 links (fingers 100×, link1–7 1.4–8.0×), Mico (up to 10.2×), Jaco (up to 10.2×), UR5 (up to 4.1×), Sawyer 8 links (up to 2.7×).

**Joint Limits & Actuator Torques**

3/5 robots flagged: UR5 sets all 6 joints to 160 N·m (wrist max 28 N·m, 5.71×); Jaco and Mico gripper initial targets reach 7.75–104.72 rad (far beyond model finger limits [0, 1.047] rad, internal model inconsistency); Panda and Sawyer match hardware specs.

**Readback Scope & Cross-View**

All 5 official .ttm models read back in native CoppeliaSim 4.1.0

</details>

<details>
<summary>RoboLab · Tabletop · Isaac 6.0 / PhysX · 2 robots</summary>

**Audit Scope & Key Findings**

Covers 143 unique assets across 47 official task scenes. Density and rotational inertia pass completely (only 5 empty/filled boundary cases, 0 clearly underweight); 15 items (10.5%) have elevated surface friction (up to μ=10).

**Effective Density Breakdown (Dynamic Assets: 143)**

- **Clearly below physical lower bound:** 0 / 143 (0.0%)
- **Feasible empty / light if filled:** 5 items (incl. filled upper bound 3.5%)
- **Plausibly light or hollow:** 2 items

**Robots & Joints Summary**

- **Supported Robots:** 2 robots
- **Body Checks:** Low density 0/2 · Triangle ineq. 0/2 · Inertia scale 0/2 · Friction 0/2
- **Joint & Torque Limits:** 1/2 physical exceeded

**Robot Rigid-Body Readback**

Both DROID/Panda and Kinova Gen3 pass all four rigid-body metrics (Kinova bracelet_collision_box rigidly welds via PhysicsFixedJoint to 0.50 kg bracelet_link + gripper base, totaling 2.17 kg and 0.05 mL²).

**Joint Limits & Actuator Torques**

1/2 robots flagged: readback across 47 official scenes detects 49 instances where Franka Panda J4 initial drive targets fall outside physical limits [−176°, −4°]; Kinova Gen3 limits are normal.

**Readback Scope & Cross-View**

DROID/Panda + Kinova read back in native Isaac Sim 6.0

</details>

<details>
<summary>LIBERO · Tabletop · MuJoCo 2.3.2 · 1 robot</summary>

**Audit Scope & Key Findings**

Full task suite contains 30 unique dynamic objects and 3 static interactive structures (33 for friction). Uniform default density=100 leaves 25/30 (83.3%) cookware and food items clearly underweight (only an empty basket is plausibly light); 3 exceed the inertia bound; triangle inequality and friction are normal.

**Effective Density Breakdown (Dynamic Assets: 30)**

- **Clearly below physical lower bound:** 25 / 30 (83.3%)
- **Feasible empty / light if filled:** 0 items (incl. filled upper bound 83.3%)
- **Plausibly light or hollow:** 1 item

**Robots & Joints Summary**

- **Supported Robots:** 1 robot
- **Body Checks:** Low density 0/1 · Triangle ineq. 0/1 · Inertia scale 1/1 · Friction 0/1
- **Joint & Torque Limits:** 1/1 physical exceeded

**Robot Rigid-Body Readback**

Uses 1 Franka Panda embodiment: density, triangle inequality, and friction pass; 7 links exceed the mL² inertia bound (left/rightfinger 45.7×, link1/3/4/6/7 1.01–4.09×, inherited from upstream robosuite).

**Joint Limits & Actuator Torques**

1/1 robot exceeded: inherits shared robosuite Panda MJCF with wrist J5 torque limit ±80 N·m (6.67× hardware datasheet max ±12 N·m).

**Readback Scope & Cross-View**

Franka Panda read back in native MuJoCo 2.3.2

</details>

<details>
<summary>LIBERO-plus · Tabletop · MuJoCo 2.3.2 · 1 robot</summary>

**Audit Scope & Key Findings**

Extends LIBERO to 43 unique dynamic objects and 3 static structures (46 for friction). Retaining default density=100 leaves 25/43 (58.1%) clearly underweight; 3 exceed the inertia bound; triangle inequality and friction are normal.

**Effective Density Breakdown (Dynamic Assets: 43)**

- **Clearly below physical lower bound:** 25 / 43 (58.1%)
- **Feasible empty / light if filled:** 0 items (incl. filled upper bound 58.1%)
- **Plausibly light or hollow:** 1 item

**Robots & Joints Summary**

- **Supported Robots:** 1 robot
- **Body Checks:** Low density 0/1 · Triangle ineq. 0/1 · Inertia scale 1/1 · Friction 0/1
- **Joint & Torque Limits:** 1/1 physical exceeded

**Robot Rigid-Body Readback**

Shares the same Franka Panda embodiment as LIBERO: density, triangle inequality, and friction pass; 7 links exceed the mL² bound (left/rightfinger 45.7×, link1/3/4/6/7 1.01–4.09×).

**Joint Limits & Actuator Torques**

1/1 robot exceeded: Panda wrist J5 torque limit set to ±80 N·m (6.67× hardware datasheet max ±12 N·m).

**Readback Scope & Cross-View**

Franka Panda read back in native MuJoCo 2.3.2

</details>

<details>
<summary>MimicGen · Tabletop · MuJoCo 2.3.2 · 4 robots</summary>

**Audit Scope & Key Findings**

Full manipulation suite contains 37 unique dynamic objects and 6 fixed structures (43 for friction). 20/37 (54.1%) are clearly underweight (including 12 ceramic mugs at 2–13 g); 4 exceed the inertia bound; 2 hammer assets randomize friction up to μ=3.0–4.5.

**Effective Density Breakdown (Dynamic Assets: 37)**

- **Clearly below physical lower bound:** 20 / 37 (54.1%)
- **Feasible empty / light if filled:** 3 items (incl. filled upper bound 62.2%)
- **Plausibly light or hollow:** 2 items

**Robots & Joints Summary**

- **Supported Robots:** 4 robots
- **Body Checks:** Low density 0/4 · Triangle ineq. 0/4 · Inertia scale 2/4 · Friction 0/4
- **Joint & Torque Limits:** 1/4 physical exceeded

**Robot Rigid-Body Readback**

All 4 robots pass density, triangle inequality, and friction; 2/4 exceed inertia scale (Sawyer 2 gripper fingers 66.6×; Panda 7 arm/finger links up to 45.7×); IIWA and UR5e pass completely.

**Joint Limits & Actuator Torques**

1/4 robots exceeded: Panda wrist J5 torque limit set to ±80 N·m (6.67× hardware datasheet max ±12 N·m).

**Readback Scope & Cross-View**

Panda / IIWA / UR5e / Sawyer read back in native MuJoCo 2.3.2

</details>

<details>
<summary>SIMPLER · Tabletop · SAPIEN 2.2.2 · 2 robots</summary>

**Audit Scope & Key Findings**

Includes 29 graspable objects and 1 articulated kitchen cabinet. All four asset rigid-body metrics pass (sponge, cabinet, and opened empty cans are realistic; 2 plastic bottles are feasible empty / light if filled; 0/67 static surfaces flagged). Deviations occur at the robot actuator layer.

**Effective Density Breakdown (Dynamic Assets: 30)**

- **Clearly below physical lower bound:** 0 / 30 (0.0%)
- **Feasible empty / light if filled:** 2 items (incl. filled upper bound 6.7%)
- **Plausibly light or hollow:** 9 items

**Robots & Joints Summary**

- **Supported Robots:** 2 robots
- **Body Checks:** Low density 0/2 · Triangle ineq. 0/2 · Inertia scale 0/2 · Friction 0/2
- **Joint & Torque Limits:** 2/2 physical exceeded

**Robot Rigid-Body Readback**

Both Google Robot and WidowX read back in SAPIEN 2.2.2 pass density, triangle inequality, inertia scale, and friction (0/2 flagged).

**Joint Limits & Actuator Torques**

2/2 robots flagged for target exceedance / internal inconsistency: 16 gripper targets exceed hardware stroke (e.g., WidowX left_finger [0.015, 0.037] m) and 438 actuator capacities exceed bundled model limits (WidowX servo stall 1.5–4.1 N·m; Google Robot has no public datasheet, classified as internal inconsistency).

**Readback Scope & Cross-View**

Google Robot + WidowX read back in native SAPIEN 2.2.2

</details>

<details>
<summary>robomimic · Tabletop · MuJoCo 3.3.7 · 1 robot</summary>

**Audit Scope & Key Findings**

Covers all 5 official tasks (Lift, Can, Square, Transport, ToolHang), yielding 14 unique dynamic assets after deduplicating 2 identical Transport bins. 5/14 (35.7%) are clearly underweight (4.1 g bread, 20.8 g milk carton, 15.8–19.4 g nuts, 45–57 g hammer); the Transport hammer handle has μ=4.0 (0/42 static surfaces flagged).

**Effective Density Breakdown (Dynamic Assets: 14)**

- **Clearly below physical lower bound:** 5 / 14 (35.7%)
- **Feasible empty / light if filled:** 1 item (16 g aluminum can; upper bound 42.9%)
- **Plausibly light or hollow:** 1 item (67.5 g cereal box)

**Robots & Joints Summary**

- **Supported Robots:** 1 (Franka Panda single/bimanual)
- **Body Checks:** Low density 0/1 · Triangle ineq. 0/1 · Inertia scale 1/1 · Friction 0/1
- **Joint & Torque Limits:** 1/1 physical exceeded

**Robot Rigid-Body Readback**

Single-arm and bimanual tasks share the robosuite Franka Panda embodiment: density, triangle inequality, and friction pass (finger pad μ=2.0); 7 dynamic rigid-body groups exceed the mL² bound (left/rightfinger 45.7×, link1/3/4/6 & link7+hand 4.09×).

**Joint Limits & Actuator Torques**

1/1 robot exceeded: Panda wrist J5 torque limit set to ±80 N·m (6.67× hardware datasheet max ±12 N·m).

**Readback Scope & Cross-View**

Franka Panda (single-arm + Transport bimanual) read back in native MuJoCo 3.3.7

</details>

<details>
<summary>G1 Factory · Humanoid Factory · Isaac 6.0 / PhysX · 1 robot</summary>

**Audit Scope & Key Findings**

Covers 6 unique dynamic industrial assembly objects (19 movable links: shelving cart, console, power drill, bins). The 1.53 m steel cart is set to 1.0 kg; 3 console sub-links exceed the inertia bound; 2 corrugated boxes have μ=5.

**Effective Density Breakdown (Dynamic Assets: 6)**

- **Clearly below physical lower bound:** 1 / 6 (16.7%)
- **Feasible empty / light if filled:** 1 item (incl. filled upper bound 33.3%)
- **Plausibly light or hollow:** 0 items

**Robots & Joints Summary**

- **Supported Robots:** 1 robot
- **Body Checks:** Low density 0/1 · Triangle ineq. 0/1 · Inertia scale 0/1 · Friction 0/1
- **Joint & Torque Limits:** 1/1 physical exceeded

**Robot Rigid-Body Readback**

Unitree G1 passes all four rigid-body metrics (1 g pelvis_contour_link and logo_link rigidly weld via PhysicsFixedJoint to 3.81 kg pelvis and torso; merged rigid-body groups are realistic).

**Joint Limits & Actuator Torques**

1/1 robot flagged for internal model inconsistency: across 2 official whole-body controller (WBC) configs, 28 joint torque capacities exceed the bundled Unitree G1 asset limits (datasheet knee peak 90/120 N·m, arm payload 2–3 kg).

**Readback Scope & Cross-View**

Unitree G1 (2 WBC configs) read back in native Isaac Sim 6.0

</details>

<a name="density"></a>

## Low Effective Density: Mass Decoupled from Geometry

Mass is the most fundamental parameter in rigid-body dynamics: it directly governs gravitational load, required grasping force, friction resistance during pushing, and momentum transfer upon collision. When simulated objects are markedly underweight, contact manipulation and force-control difficulty diverge from real-world physics.

Because plausible absolute mass varies widely with object size, we normalize mass by 3D geometric volume into **effective density (ρ = m / V)** to enable cross-category comparison. Common solid materials such as wood, plastic, ceramic, and metal have densities of 500–8,000 kg/m³, yet a single density cutoff can misclassify empty cups, cardboard boxes, or sponges.

We therefore apply a two-stage audit: first screening dynamic objects with runtime effective density ρ &lt; 200 kg/m³ (or non-watertight meshes), then reviewing each item by category and dimensions into three tiers: clearly below the physical lower bound (lighter than the minimum solid material weight or thinnest hollow shell), feasible empty / light if filled, and plausibly light or hollow. Counting only the first tier, 13 benchmarks (28.2% of dynamic assets) still exhibit underweight assets.

### Global Default Density Fallback

When 3D meshes lack mass metadata, loaders assign a low uniform default density (e.g., 50 or 100 kg/m³), making cookware, tableware, and food items systematically underweight.

### Geometry Scaling Decoupled from Mass

Assets are rescaled during scene assembly while mass retains its pre-scaled value instead of scaling cubically with volume (s³).

### Uniform Fixed-Mass Templates

Objects of vastly different sizes share a single nominal mass (e.g., 10 g or 1.0 kg); the larger the object, the further its effective density drifts from real materials.

### Effective Density Scale Comparison: Volume vs. Equal-Mass Steel Ball (7,850 kg/m³)

In the [interactive report](https://github.com/ZengZimeng-h/embodied-sim-physics-audit/raw/refs/heads/main/report.html), select an audited asset or drag the density slider to compare its visual volume against a solid steel ball of identical mass.

**RoboTwin Hardcover Book** has ρ = **5.8 kg/m³**—under a quarter of packing foam (\~25 kg/m³). An equal-mass steel ball is only **11%** as wide, exchanging comparable momentum on impact and knocking the full-sized book away.

**Equal-Mass Steel Ball Impact Test (Figure 2):** On a low-friction tabletop (μ = 0.1), each asset undergoes a gentle head-on collision with a solid steel ball (7,850 kg/m³) of identical mass. Because the asset effective density is orders of magnitude too low, a tiny steel bead knocks away a hardcover book, claw hammer, dumbbell, stockpot, or even slides a 1.53 m industrial steel cart.

**Figure 2 · Cross-Engine Equal-Mass Steel Ball Impact Tests (Tabletop μ = 0.1)**

Eight rigid-body assets (ρ = 5.77–100 kg/m³) across G1 Factory (Isaac), LIBERO & RoboCasa365 (MuJoCo), and RoboTwin 2.0 (SAPIEN) are visibly displaced or toppled by an equal-mass steel ball.

<a name="impacts"></a>

<table>
<tr>
<td width="50%" valign="top">

**G1 Factory · 1.53m Steel Shelving Cart**<br>ρ = 29.8 kg/m³ · 1 kg Ball = Cart

https://github.com/user-attachments/assets/738f326a-b3cc-4a6d-b71d-8f37ce06dfc0

</td>
<td width="50%" valign="top">

**LIBERO · White Ceramic Bowl**<br>ρ = 100 kg/m³ · 2.1g Bead = Bowl

https://github.com/user-attachments/assets/88ec7a1e-b9cb-407c-9806-a55a14acc1da

</td>
</tr>
<tr>
<td width="50%" valign="top">

**RoboCasa365 · Stainless Stockpot**<br>ρ = 100 kg/m³ · 257g Ball = Pot

https://github.com/user-attachments/assets/fb9de78f-599e-40dc-98e4-e674bd7f5233

</td>
<td width="50%" valign="top">

**RoboCasa365 · Metal Kettle**<br>ρ = 100 kg/m³ · 228g Ball = Kettle

https://github.com/user-attachments/assets/ebece6b6-0c43-49bb-aa45-593a0858e145

</td>
</tr>
<tr>
<td width="50%" valign="top">

**RoboTwin 2.0 · Claw Hammer**<br>ρ = 7.35 kg/m³ · 1.0g Bead = Hammer

https://github.com/user-attachments/assets/b399e9df-fc9f-4579-9c74-64f4a9cbe746

</td>
<td width="50%" valign="top">

**LIBERO · Blue-and-White Bowl**<br>ρ = 100 kg/m³ · 5.6g Ball = Bowl

https://github.com/user-attachments/assets/2c6787df-5115-4d56-879a-a7424e33fa6b

</td>
</tr>
<tr>
<td width="50%" valign="top">

**RoboTwin 2.0 · Hardcover Book**<br>ρ = 5.77 kg/m³ · 10g Bead = Book

https://github.com/user-attachments/assets/d11f0aec-ac41-46c3-aa06-4579ee91c92d

</td>
<td width="50%" valign="top">

**RoboTwin 2.0 · Dumbbell**<br>ρ = 17.3 kg/m³ · 10g Bead = Dumbbell

https://github.com/user-attachments/assets/23f39e18-8704-475e-b8dc-662503632b2a

</td>
</tr>
</table>

<details>
<summary>View the 8 experiments and their reference conditions</summary>

**G1 Factory · 1.53m Steel Shelving Cart · Isaac**

- Runtime — m = 1.000 kg, volume 33.5 L (1.53 m tall), ρ = 29.8 kg/m³
- Reference — Real industrial steel shelving cart \~15–45 kg (15–45× lighter)
- Observation — The 1.53 m steel cart weighs only 1.0 kg in simulation and is slid 2.16 m by an equal-mass 6.24 cm steel ball.

**LIBERO · White Ceramic Bowl · MuJoCo**

- Runtime — m = 2.09 g, ρ = 100 kg/m³ (default density)
- Reference — Real small ceramic bowl \~100–200 g (50–95× lighter)
- Observation — Default robosuite density=100 kg/m³ makes this 8.5 cm ceramic bowl weigh 2.09 g; an equal-mass 0.80 cm steel bead knocks it away.

**RoboCasa365 · Stainless Stockpot · MuJoCo**

- Runtime — Pot053 (scale=0.8): m = 256.55 g, ρ = 100 kg/m³
- Reference — Real large stainless stockpot \~1.5–4.0 kg empty (6–15× lighter)
- Observation — At default density=100 kg/m³, this 32 cm metal pot weighs 256.6 g and is knocked 41.4 cm by an equal-mass 3.97 cm steel ball.

**RoboCasa365 · Metal Kettle · MuJoCo**

- Runtime — Kettle004: m = 228.32 g, ρ = 100 kg/m³
- Reference — Real stainless kettle \~600–1,500 g empty (3–7× lighter)
- Observation — The 20 cm metal kettle weighs 228.3 g and slides 33.5 cm upon impact with an equal-mass 3.82 cm steel ball.

**RoboTwin 2.0 · Claw Hammer · SAPIEN**

- Runtime — 020_hammer (beat_block_hammer runtime m = 1.0 g), ρ = 7.35 kg/m³
- Reference — Real steel-head claw hammer \~400–600 g (400–600× lighter)
- Observation — Configured at 0.001 kg (1.0 g) in beat_block_hammer, the entire hammer weighs the same as a 0.62 cm steel bead and bounces away on impact.

**LIBERO · Blue-and-White Bowl · MuJoCo**

- Runtime — ρ = 100 kg/m³, m = 5.6 g
- Reference — Real porcelain density \~2,200–2,500 kg/m³
- Observation — Default density=100 leaves the bowl at 5.6 g, sliding far upon gentle contact.

**RoboTwin 2.0 · Hardcover Book · SAPIEN**

- Runtime — 043_book (model_id=0): m = 10.0 g, ρ = 5.77 kg/m³
- Reference — Real hardcover book \~700–900 kg/m³ (\~1.2–1.5 kg, 120–150× lighter)
- Observation — Default mass=10.0 g gives this 21.5 cm hardcover book ρ = 5.77 kg/m³ (&lt;1/4 of packing foam); an equal-mass 1.34 cm steel bead knocks it 91.6 cm.

**RoboTwin 2.0 · Dumbbell · SAPIEN**

- Runtime — 052_dumbbell (model_id=4): m = 10.0 g, ρ = 17.27 kg/m³
- Reference — Real 19 cm dumbbell \~1,000–3,000 g (100–300× lighter)
- Observation — This 19.4 cm dumbbell weighs only 10 g in simulation and is visibly displaced by an equal-mass 1.34 cm steel bead.

</details>

<a name="inertia"></a>

## Rotational Inertia: Violating Rigid-Body Constraints & Scale Bounds

Rotational inertia determines how strongly an object resists angular acceleration. Although physics engines allow configuring inertia independently of mass to model non-uniform objects, any valid 3D rigid body must still obey two fundamental physical constraints: the **principal-inertia triangle inequality** and the **bounding-box mass-distribution upper bound**. When inertia exceeds these bounds, angular acceleration during off-center pushes, grasps, and tipping is artificially damped, masking pose-control sensitivity.

### Unvalidated Hand-Entered Diagonal Inertia

Heuristic diagonal inertia values entered during authoring or format conversion lack triangle-inequality validation, allowing non-physical tensors into the solver.

### Mass Overridden Without Recomputing Inertia

Task wrappers override object mass at initialization without updating the inertia tensor, leaving lightened objects with oversized legacy inertia.

### Assembly & Scaling Without mL² Rescaling

After welding multi-part assemblies or rescaling meshes, inertia is not rescaled by mass and length squared (mL²), pushing the effective radius of gyration far outside the geometry.

### Diagram 1 · Principal Inertia Triangle Inequality

In the center-of-mass frame, any positive-density 3D rigid body must satisfy I<sub>1</sub> + I<sub>2</sub> ≥ I<sub>3</sub> (where I<sub>3</sub> is the largest principal moment).

I₁ = ∫(y² + z²) dm, &nbsp; I₂ = ∫(x² + z²) dm, &nbsp; I₃ = ∫(x² + y²) dm

**I₁ + I₂ − I₃ = 2∫z² dm ≥ 0**

Whenever the largest principal moment exceeds the sum of the other two, at least one axis has ∫z² dm &lt; 0, requiring negative mass—physically impossible for any real 3D body.

Invalid tensor: I₁/I₃ + I₂/I₃ = 0.67 &lt; 1.00 → violates triangle inequality (requires 2∫z²dm &lt; 0)

### Diagram 2 · Inertia Scale Bound & Invisible Flywheel (q = I<sub>max</sub> / mL²)

With L as the longest bounding-box edge, the 3D theoretical maximum is 0.75 mL²; this audit uses a conservative cutoff q ≤ 1.0.

**Solid cube** · q = 0.17 &nbsp; **Solid sphere** · q = 0.10 &nbsp; **All mass at opposite box corners** · q = 0.75

By the parallel-axis theorem, any rigid body enclosed in a bounding box of max side L satisfies I<sub>max</sub> ≤ 0.75 mL². Exceeding mL² behaves as if an invisible giant flywheel were bolted outside the object.

q = 10.65 mL²: effective radius of gyration r_g = 3.26 L, far outside its geometry; angular acceleration is damped 66.6×.

**Zero-Gravity Off-Center Impact Comparison (Figure 3):** Across 10 benchmarks (7 in assets, 8 in robots) exhibiting I<sub>max</sub> &gt; mL², we strike each asset off-center in zero gravity (removing floor friction and tipping). In every tile, **left** keeps native inertia while **right** keeps mass and geometry identical and recomputes geometry-consistent inertia.

**Figure 3 · Zero-Gravity Off-Center Impact Comparison (Left: Native; Right: Geometry-Consistent)**

An off-center impact on a real rigid body induces both translation and rotation. Across 8 assets in SAPIEN, MuJoCo, and Isaac Sim 5.1, native inertia exceeds the bound by 1.5–22×, suppressing rotation (left), while geometry-consistent inertia restores natural coupling (right).

<a name="rotation"></a>

<table>
<tr>
<td width="50%" valign="top">

**RoboTwin 2.0 · Kettle**<br>I = 10.65 mL² vs. 0.16 mL²

https://github.com/user-attachments/assets/17342efc-41e4-4bbb-8cbc-1b1ddcd41c0e

</td>
<td width="50%" valign="top">

**RoboTwin 2.0 · Hardcover Book**<br>I = 21.86 mL² vs. 0.13 mL²

https://github.com/user-attachments/assets/c7a34049-3407-4972-99e5-d4b0fce82289

</td>
</tr>
<tr>
<td width="50%" valign="top">

**RoboTwin 2.0 · Dumbbell**<br>I = 8.36 mL² vs. 0.10 mL²

https://github.com/user-attachments/assets/4685e452-b290-4a87-a263-2b024dbd024f

</td>
<td width="50%" valign="top">

**RoboDojo · Grasp Basket**<br>I = 1.48 mL² vs. 0.12 mL²

https://github.com/user-attachments/assets/3dc39e43-7852-40ca-9e98-01108177087d

</td>
</tr>
<tr>
<td width="50%" valign="top">

**RoboTwin 2.0 · Claw Hammer (1 g)**<br>I = 14.47 mL² vs. 0.13 mL²

https://github.com/user-attachments/assets/634d4023-6627-4043-8bfb-38d527ec9816

</td>
<td width="50%" valign="top">

**LIBERO · Stove**<br>I = 9.23 mL² vs. 0.17 mL²

https://github.com/user-attachments/assets/5b25b7ee-627d-43d7-abcf-514d734d7993

</td>
</tr>
<tr>
<td width="50%" valign="top">

**LIBERO · Dark Wooden Cabinet**<br>I = 5.07 mL² vs. 0.15 mL²

https://github.com/user-attachments/assets/50ef19c6-857a-4186-84a9-361100dacf94

</td>
<td width="50%" valign="top">

**RoboDojo · 3D Number Block**<br>I = 1.68 mL² vs. 0.13 mL²

https://github.com/user-attachments/assets/11466ac9-32ca-466f-b71f-27fb9397a0cb

</td>
</tr>
</table>

<details>
<summary>View the 8 experiments and their reference conditions</summary>

**RoboTwin 2.0 · Kettle · SAPIEN**

- Runtime — Native I = 10.65 mL² (10.7× bound)
- Reference — Geometry-consistent I = 0.16 mL²
- Observation — Under zero-gravity off-center impact, the native kettle (left) translates almost rigidly without spinning; restoring consistent inertia (right) produces clear rotation.

**RoboTwin 2.0 · Hardcover Book · SAPIEN**

- Runtime — Native I = 21.86 mL² (21.9× bound)
- Reference — Geometry-consistent I = 0.13 mL²
- Observation — Overriding mass to 10 g without updating inertia yields r_g = 4.68× book length, producing near-zero rotation on impact.

**RoboTwin 2.0 · Dumbbell · SAPIEN**

- Runtime — 052_dumbbell (id=4, m = 10 g): native I = 8.36 mL²
- Reference — Geometry-consistent I = 0.10 mL²
- Observation — Native inertia far exceeds 0.75 mL² (left: 0.07 rad/s); restoring consistent inertia yields natural spin (right: 2.88 rad/s).

**RoboDojo · Grasp Basket · Isaac Sim 5.1**

- Runtime — basket_grasp/00002 (m = 0.100 kg, L = 0.36 m): native I = 1.48 mL²
- Reference — Geometry-consistent I = 0.12 mL²
- Observation — Using the Isaac Sim 5.1 runtime tensor I = [0.00944, 0.01603, 0.01915] kg·m², the native basket barely spins (0.10 rad/s) vs. 1.07 rad/s on the right.

**RoboTwin 2.0 · Claw Hammer (1 g) · SAPIEN**

- Runtime — 020_hammer (id=0, task m = 1.0 g): native I = 14.47 mL²
- Reference — Geometry-consistent I = 0.13 mL²
- Observation — At task runtime mass 1.0 g, inertia reaches 14.47 mL²: off-center impact gives 0.05 rad/s (left) vs. 0.75 rad/s (right).

**LIBERO · Stove · MuJoCo**

- Runtime — Whole-assembly I = 9.23 mL² (single-link readback 29.79 mL²)
- Reference — Geometry-consistent I = 0.17 mL²
- Observation — Composite assembly inertia was not rescaled by mL² during scaling/welding, causing excessive rotational resistance.

**LIBERO · Dark Wooden Cabinet · MuJoCo**

- Runtime — Whole-assembly I = 5.07 mL² (drawer-link readback 6.74 mL²)
- Reference — Geometry-consistent I = 0.15 mL²
- Observation — Native inertia makes the cabinet sluggish under off-center impact (left); consistent inertia restores natural translation-rotation coupling (right).

**RoboDojo · 3D Number Block · Isaac Sim 5.1**

- Runtime — number/00006 (m = 1.0 kg, L = 4.9 cm): hardcoded I = diag(0.004), q = 1.68 mL²
- Reference — Geometry-consistent I = 0.13 mL²
- Observation — A 4.9 cm block with hardcoded 0.004 kg·m² inertia (1.68× bound) rotates at only 0.02 rad/s (left) vs. 0.28 rad/s (right).

</details>

<a name="friction"></a>

## Surface Friction: Elevated Coefficients & Material Binding Gaps

Surface friction strongly governs grasping and contact dynamics. Typical dry solid-on-solid friction lies in 0.2–1.0; while high-friction gripper pads and modest solver compensation are reasonable, setting μ ≥ 2 or μ ≥ 3 warrants caution. At μ ≥ 3, the theoretical slip angle exceeds 71°, causing objects on a tilting ramp to tip over their leading edge before sliding—rarely seen in everyday rigid objects.

### Elevated Friction Shifts Grasp Stability Boundaries

High friction upper bounds (μ = 3–5, or even 10–100) allow objects to stick under low grip force or off-center grasps, potentially masking contact-stability and force-control limits.

### Gap Between Declared Material & Solver Collider

In layered scene formats such as USD, assets may bind visual materials without physics materials—or declare extreme friction (e.g., μ = 10,000 in an earlier RoboDojo snapshot) on a material prim unbound to the collider, causing the solver to silently fall back to 0.50 (note: RoboDojo Verified v1.1 subsequently resolved rigid-body material binding gaps via explicit pre-reset binding and uniform 0.5/0.5 default friction).

### Ramp Mechanics Simulator: Why High-Friction Objects Tip Before Sliding

In the [interactive report](https://github.com/ZengZimeng-h/embodied-sim-physics-audit/raw/refs/heads/main/report.html), adjust friction μ and aspect ratio h/w to see whether the slip angle arctan(μ) or tipping angle arctan(w/h) triggers first.

Because μ = **5.00** exceeds w/h = **2.08**, the slip angle (**78.7°**) exceeds the tipping angle (**64.4°**)—the base stays stuck and the object tips forward over its leading edge.

**5°/s Tilting Ramp Test (Figure 4):** We load four native high-friction assets (μ = 3.0–5.0) from G1 Factory (Isaac / PhysX), robomimic (MuJoCo), and ManiSkill3 (SAPIEN 3 / PhysX) and tilt a ramp at 5°/s to measure the exact angle where static friction breaks or tipping occurs.

**Figure 4 · 5°/s Tilting Ramp Tests for Four Native High-Friction Assets**

All four high-friction assets (G1 Factory box μ = 5.0, robomimic hammer μ = 4.0, ManiSkill3 PushT T-block μ = 3.0, and RotateCube μ<sub>s</sub> = 5.0) stay adhered up to 47°–63°; the box and cube tip before sliding, while the hammer and T-block hold until \~62° and 59.8°.

<a name="ramps"></a>

<table>
<tr>
<td width="50%" valign="top">

**G1 Factory · Long Corrugated Box**<br>μ = 5.0 · Tips at 63.4°

https://github.com/user-attachments/assets/057b7677-fc2d-4285-9524-94d907bc6661

</td>
<td width="50%" valign="top">

**robomimic · Wooden Claw Hammer**<br>μ = 4.0 · Slides at 62°

https://github.com/user-attachments/assets/0cc838cd-6cc0-4410-87a0-ff7449ee29e2

</td>
</tr>
<tr>
<td width="50%" valign="top">

**ManiSkill3 · PushT Red T-Block**<br>μ = 3.0 · Slides at 59.8°

https://github.com/user-attachments/assets/215ebb75-0d76-4c55-beca-894b6553bd01

</td>
<td width="50%" valign="top">

**ManiSkill3 · Red Cube**<br>μ = 5.0 · Tips at 47.0°

https://github.com/user-attachments/assets/fbf360e5-69f2-4253-bdee-b12868471c4f

</td>
</tr>
</table>

<details>
<summary>View the 4 experiments and their reference conditions</summary>

**G1 Factory · Long Corrugated Box · Isaac / PhysX**

- Runtime — longbox_a08.obj: m = 0.5434 kg, μ = 5.0
- Reference — Typical corrugated cardboard μ ≈ 0.35–0.50 (slip angle 19°–27°)
- Observation — At runtime m = 0.5434 kg and μ = 5.0, the box tips over its leading edge at 63.4° without ever sliding.

**robomimic · Wooden Claw Hammer · MuJoCo**

- Runtime — TwoArmTransport HammerObject: m = 44.71 g, L = 22.0 cm, μ = 4.0
- Reference — Typical wood/metal tool μ ≈ 0.30–0.50 (slip angle 17°–27°)
- Observation — In robomimic TwoArmTransport, the procedural hammer handle has μ = 4.0 and holds on the ramp until \~62°.

**ManiSkill3 · PushT Red T-Block · SAPIEN**

- Runtime — PushT-v1 Tee (20×20×4 cm): μ = 3.0
- Reference — Typical wood/plastic slider μ ≈ 0.25–0.50 (slip angle 14°–27°)
- Observation — ManiSkill3 PushT-v1 sets both static and dynamic friction of the procedural T-block to μ = 3.0; it holds until 59.8°.

**ManiSkill3 · Red Cube · SAPIEN**

- Runtime — RotateCube (6.5 cm): μₛ = 5.0, μd = 3.0
- Reference — Typical plastic/wood block μ ≈ 0.30–0.50 (slip angle 17°–27°)
- Observation — In ManiSkill3 RotateCube, static friction μₛ = 5.0 keeps the base stuck until the 6.5 cm cube tips forward at 47.0°.

</details>

<a name="actuation"></a>

## Actuators & Joint Limits: Boundary Gaps Between Hardware and Simulation

Joint angle ranges and actuator torque limits directly govern whether simulated trajectories can be safely executed on physical hardware. In kinematic planning, teleoperation data collection, or position control, developers often retain template placeholders or relax torque bounds to avoid saturation. For contact-rich manipulation and Sim2Real transfer, however, overly relaxed limits allow policies to enter unreachable poses or exert forces beyond hardware capacity. To avoid mistaking upstream URDF / ROS / SDK placeholders for physical specs, this chapter applies a strict **hardware-datasheet-first, conservative physical fallback** three-tier standard (Table 2).

### Over-Relaxed Joint Angle Limits

Some robot models widen joint ranges several times beyond mechanical hard stops or cable-routing bounds, allowing trajectories that cannot execute on real hardware.

### Excessive Actuator Torque Limits

Shared robot templates or controller configs raise actuator effort limits multiple times above real peak/stall torque, enabling high-load actions impossible on hardware.

### Out-of-Bounds Initial Targets & Internal Inconsistency

Initial drive targets may fall outside joint hard stops, or controller capacities may exceed bundled model limits. While slight gripper over-travel is sometimes used for closing preload, out-of-bounds main-arm targets, 10×+ gripper overshoot, or asymmetric left/right arm limits cause initial constraint forces to deviate from physical expectations.

### Hardware Audit Standard (Zero Reliance on URDF / ROS / SDK Simulation Files)

- **Hardware Datasheets First:** Torques use manufacturer-published **maximum / peak torque** or physical motor/servo **peak / stall torque** (rather than stricter continuous ratings); joint angles and gripper strokes come directly from hardware manuals.
- **Conservative Fallback (Most Permissive Physical Upper Bound when Undisclosed):** If only whole-body peak torque is published, we apply that peak as a permissive upper bound for all joints (e.g., GR-1 ≤ 300 N·m). If only payload m<sub>load</sub> is published, we apply a permissive wrist upper bound τ<sub>wrist</sub> ≤ 10·m<sub>load</sub> N·m (0.25 m lever arm × 4g overload—verified 1.2–2.5× above real Panda, UR5e, UR10e, and Kinova Gen3 peaks; e.g., PiPER ≤ 15 N·m, xArm 7 ≤ 35 N·m). For internally routed non-slip-ring joints without a published stop table, we apply a permissive single-turn bound ≤ ±180° (e.g., ARX X5).
- **Internal Model Inconsistency Separated:** Initial targets outside a model’s own limits (e.g., RLBench Jaco/Mico grippers), asymmetric left/right arm limits (TIAGo), or controller-vs-asset capacity mismatches without public datasheets (Google Robot, G1 WBC) are tagged separately as “Internal Inconsistency” rather than datasheet exceedance.

### Figure 5A · ARX X5 Wrist J6 Rotation Limits (RoboTwin 2.0)

Non-slip-ring bound ≤±180° (SDK soft limit ±114.6°) · Public demo twists to −359.3° · Sim config ±573°

The public demonstration exceeds the ±180° bound by 179.3° and the SDK limit by 244.7°. All three valid demonstrations deviate when replayed with the SDK limit.

### Figure 5B · Franka Panda J1–J7 Max Torque Limits (robosuite Family)

Affects LIBERO · LIBERO-plus · robomimic · MimicGen · RoboCasa365 · J5 set to 6.67× hardware max

| Joint | Hardware maximum | Simulated limit shown in Figure 5B |
| --- | --- | --- |
| J1–J4 | 87 N·m | — |
| **J5** | **12 N·m** | **80 N·m** |
| J6–J7 | 12 N·m | — |

The J5 demonstration peaks at **39.43 N·m**, or 3.29× the hardware maximum.

### Table 2 · Joint Limit & Actuator Comparison Across Benchmarks

Summarizes all 13 benchmarks with flagged configurations (MolmoSpaces Franka FR3 matches datasheet; PackLab has no robot). Each main row highlights one representative robot. Expand the groups below for the individual robot comparisons. Checks follow our strict hardware-datasheet-first, conservative-physical-fallback, and separated internal-inconsistency standard—never treating URDF/ROS/SDK configs as physical specs.

| Benchmark | Flagged robots | Representative case | Simulated ↔ hardware limit | Ratio / finding |
| --- | --- | --- | --- | --- |
| **RoboTwin 2.0**<br>SAPIEN 3.0 · 5 robots | **5 / 5**<br>All unbounded at runtime | ARX X5<br>Wrist J6 angle & torque | Angle **±573°** ↔ max ±180°<br>Torque 100 N·m (unbounded at runtime) ↔ motor peak 7 N·m | Angle ≥3.2×<br>Wrist ≥14× · Runtime unbounded |
| **LIBERO · LIBERO-plus<br>robomimic · MimicGen**<br>MuJoCo · Shared Panda template | **1/1 · 1/1<br>1/1 · 1/4** | Franka Panda<br>Wrist J5 torque | J5 Torque **±80 N·m** ↔ max ±12 N·m<br>(J1–J4 max 87 N·m, J6–J7 max 12 N·m) | Torque 6.67×<br>Demo peak 39.4 N·m |
| **ManiSkill3**<br>SAPIEN 3.0 · 21 models (20 physical) | **20 / 20**<br>All 20 physical exceeded | Allegro Hand<br>All 16 finger joints | Fingers set to **50 N·m** ↔ max 0.70 N·m<br>8 other physical robots unbounded (10¹⁰–3.4×10³⁸ N·m) | 71.4× (Typical)<br>Range 1.3–192× to unbounded |
| **RoboCasa365**<br>MuJoCo 3.3 · 21 robots | **16 / 21**<br>Incl. 6 unbounded | Fourier GR-1<br>All 32 joints | All axes **±20,000 N·m** ↔ system peak ≤300 N·m<br>H1 legs also ±20,000 N·m; Panda J5 ±80 N·m | ≥66.7× (Typical)<br>Range 2.4–339× to unbounded |
| **BEHAVIOR-1K**<br>Isaac 6.0 · 15 models (14 physical) | **5 / 14**<br>Physical robots flagged | UR5e<br>All 6 joints speed & wrist torque | Velocity **100 rad/s** ↔ max 3.14 rad/s<br>Wrist torque 100 N·m ↔ max 28 N·m | Speed 31.8×<br>Wrist 3.6× (Stretch up to 67×) |
| **RLBench**<br>CoppeliaSim · 5 robots | **3 / 5**<br>1 torque · 2 target | UR5<br>Wrist J4–J6 torque | All axes **160 N·m** ↔ wrist max 28 N·m<br>Jaco & Mico gripper targets reach 7.8–104.7 rad | Wrist 5.71×<br>Gripper target 7–100× model limit |
| **RoboLab**<br>Isaac 6.0 · 2 robots | **1 / 2**<br>Main-arm target out of bounds | Franka Panda<br>Main-arm J4 drive target | **49 initial targets** outside limits<br>Panda J4 datasheet range −176° \~ −4° | Out of Bounds<br>Across 47 official scenes |
| **SIMPLER**<br>SAPIEN 2.2 · 2 robots | **2 / 2**<br>Target + Internal Inconsistency | WidowX 250S<br>Gripper initial drive target | **16 gripper targets** out of bounds<br>Finger stroke 15–37 mm; 438 actuator capacities exceed bundled model | Target + Inconsistency<br>Both robots flagged |
| **G1 Factory**<br>Isaac 6.0 · 1 robot | **1 / 1**<br>Internal Inconsistency | Unitree G1<br>2 whole-body controllers | **28 controller limits** above bundled asset<br>Datasheet knee peak 90/120 N·m, arm payload 2–3 kg | Internal Inconsistency<br>28 capacity mismatches |
| **RoboDojo**<br>Isaac 5.1 · 2 robots | **1 / 2**<br>100 official layouts | ARX-X5<br>J1–J6 angle & torque | J1–J5 **±573°** ↔ max ±180°<br>All-axis 100 N·m ↔ wrist motor peak 7 N·m | Angle ≥3.2×<br>Wrist ≥14.3× |

<details>
<summary>RoboTwin 2.0 · 5 / 5 Exceeded</summary>

**RoboTwin 2.0 · All 5 Supported Robots (Loader omits force_limit, making runtime torque unbounded for all 5)**

Basis and notes · Datasheet · Conservative Est. · 3/3 Replays Deviate · Public demo twists J6 to −359.3°; all 3 replays deviate when clamped

| Robot | Affected Joints | Simulated | Hardware Limit / Est. | Ratio / Finding | Basis |
| --- | --- | --- | --- | --- | --- |
| **ARX-X5** | J1–J6 | Angle ±573° · Torque 100 N·m (runtime unbounded) | Single-turn ≤±180° · Wrist motor peak 7.0 N·m | Angle ≥3.2× · Wrist ≥14.3× (3/3 replays deviate) | Datasheet · Conservative Est. |
| **ALOHA-AgileX** | Dual-arm J1–J6 | Angle ±573° · Torque 100 N·m (runtime unbounded) | Single-turn ≤±180° · Wrist motor peak 7.0 N·m | Angle ≥3.2× · Wrist ≥14.3× · Runtime unbounded | Datasheet · Conservative Est. |
| **AgileX PiPER** | J3 / J6 / All joints | J3 ±154.5° (backward fold) · J6 ±179.9° · 100 N·m | Manual J3 −175°\~0° · J6 ±100° · Wrist ≤15 N·m (1.5 kg payload) | J3 backward fold · Wrist ≥6.7× · Runtime unbounded | Datasheet · Conservative Est. |
| **UR5-WSG** | Wrist J4–J6 / Gripper | Wrist 100 N·m · Runtime unbounded · Gripper target out of bounds | Manual UR5 wrist 28 N·m · WSG-50 grip force 80 N | Wrist 3.57× · Runtime unbounded | Datasheet |
| **Franka Panda** | All joints / Gripper | Static specs normal, runtime unbounded · Gripper target out of bounds | Datasheet J1–J4 87 N·m · J5–J7 12 N·m | Runtime unbounded | Datasheet |

</details>

<details>
<summary>LIBERO · LIBERO-plus · robomimic · MimicGen · Scope per benchmark</summary>

**All 4 Benchmarks Sharing the robosuite Panda Template (RoboCasa365 also inherits this template)**

Basis and notes · Datasheet · 3/3 Replays Deviate · All 3 public demos deviate when restored to ±12 N·m

| Benchmark | Supported Robots | Flagged Joint | Simulated | Datasheet Max | Other Robots |
| --- | --- | --- | --- | --- | --- |
| **LIBERO** | 1 (Panda) | Franka Panda · J5 | ±80 N·m | ±12 N·m (Max) | No other robots |
| **LIBERO-plus** | 1 (Panda) | Franka Panda · J5 | ±80 N·m | ±12 N·m (Max) | No other robots |
| **robomimic** | 1 (Single/Dual Panda) | Franka Panda · J5 | ±80 N·m | ±12 N·m (Max) | No other robots |
| **MimicGen** | 4 (Panda/IIWA/UR5e/Sawyer) | Franka Panda · J5 | ±80 N·m | ±12 N·m (Max) | IIWA, UR5e, and Sawyer match datasheets |

</details>

<details>
<summary>ManiSkill3 · 20 / 20 Physical Exceeded</summary>

**ManiSkill3 · All 20 Physical Robots (Native SAPIEN 3.0.0b1 Readback)**

Basis and notes · Datasheet · Conservative Est.

| Robot | Scope | Sim Torque Limit | Hardware Limit / Est. | Ratio / Finding | Basis |
| --- | --- | --- | --- | --- | --- |
| **UR10e** | All 6 axes | 10¹⁰ N·m (unbounded) | Datasheet 56–330 N·m | Unbounded | Datasheet |
| **WidowX 250S** | All 8 axes | 10¹⁰ N·m (unbounded) | Servo stall 1.5–4.1 N·m | Unbounded | Datasheet |
| **WidowX AI** | Multiple axes | 100 / 10¹⁰ / 3.4×10³⁸ N·m | Lightweight arm (\~2–10 N·m) | Unbounded | Conservative Est. |
| **xArm6 + Robotiq** | Multiple axes | 100 / 10¹⁰ N·m | Wrist ≤50 N·m (5 kg payload est.) | Unbounded | Conservative Est. |
| **XLeRobot Dual-Arm** | Multiple axes | 200–500 / 3.4×10³⁸ N·m | Servo-driven dual arm (≤10 N·m) | Unbounded | Conservative Est. |
| **Google Robot** | All 15 axes | 10¹⁰ N·m (unbounded) | No public datasheet (no finite torque cap) | Unbounded | Conservative Est. |
| **Unitree Go2** | All 12 axes | 10¹⁰ N·m (unbounded) | Datasheet joint peak 45 N·m | Unbounded | Datasheet |
| **K-Scale Stompy** | All 37 axes | 10¹⁰ N·m (unbounded) | Open humanoid actuators (finite physical limit) | Unbounded | Conservative Est. |
| **Koch v1.1** | All 6 axes | 100 N·m | XL330/XL430 stall 0.52–1.5 N·m | 67–192× | Datasheet |
| **Wonik Allegro Hand** | All 16 fingers | 50 N·m | Datasheet max torque 0.70 N·m | 71.4× | Datasheet |
| **TriFingerPro** | All 9 fingers | 20 N·m | Open finger motor peak \~0.36 N·m | \~55× | Datasheet |
| **SO-ARM100** | All 6 axes | 100 N·m | STS3215 stall 2.94 N·m | 34.0× | Datasheet |
| **Inspire Dexterous Hand** | All 14 axes | 20–100 N·m | Fingertip force \~10 N (torque &lt;1 N·m) | ≥20× | Conservative Est. |
| **xArm7 + Ability Hand** | Arm / Hand | Arm 500 N·m · Hand 50 N·m | Wrist ≤35 N·m (3.5 kg payload est.) | Wrist ≥14.3× | Conservative Est. |
| **Franka Panda** | All 9 axes | 100 N·m | Datasheet wrist J5–J7 max 12 N·m | Wrist 8.3× | Datasheet |
| **ROBEL D'Claw** | All 9 axes | 20 N·m | XM430 stall 4.1 N·m | 4.9× | Datasheet |
| **Unitree G1** | All 37 axes | 100 N·m | Arm payload 2–3 kg (wrist ≤30 N·m est.) | Wrist ≥3.3× | Conservative Est. |
| **Fetch** | Arm / Base | 100–500 N·m | Datasheet wrist max \~26–34 N·m | Wrist ≥3× | Datasheet |
| **Unitree H1** | All 19 axes | 100 N·m | Datasheet ankle 45–59 N·m · arm \~75 N·m | Ankle ≥1.7× | Datasheet |
| **ANYmal-C** | All 12 axes | 100 N·m | Datasheet joint peak 80 N·m | 1.25× | Datasheet |

Note: 1 additional registered model (DMControl Humanoid) is virtual with no physical counterpart and is excluded from the 20-robot count.

</details>

<details>
<summary>RoboCasa365 · 16 Flagged · 5 Pass</summary>

**RoboCasa365 (robosuite 1.5.1 + robosuite_models) · All 21 Robots**

Basis and notes · Conservative Est. · Datasheet · Internal Inconsistency

| Robot | Affected Joints | Simulated | Hardware Limit / Est. | Ratio / Finding | Basis |
| --- | --- | --- | --- | --- | --- |
| **Fourier GR-1** | All 32 axes | ±20,000 N·m | Whole-body peak ≤300 N·m (conservative bound) | ≥66.7× | Conservative Est. |
| **Unitree H1** | 10 Leg / Arm joints | Legs ±20,000 · Arms ±200 N·m | Datasheet knee 360 / hip 220 / ankle 45–59 / arm \~75 | Legs ≥55–339× | Datasheet |
| **ABB YuMi** | Dual-arm 14 joints | All axes ±50 N·m | Datasheet J1–J6 0.43–14.62 N·m | 3.4–116× | Datasheet |
| **ARX X5** | All 6 axes | ±50 N·m · J1 ±573° | Wrist motor peak 7.0 N·m · Single-turn ≤±180° | Torque ≥7.1× · Angle ≥3.2× | Datasheet · Conservative Est. |
| **Franka Panda** | Wrist J5 | ±80 N·m | Datasheet J5 max ±12 N·m | 6.67× (3/3 replays deviate) | Datasheet |
| **ALOHA (Dual-Arm)** | Shoulder / Elbow | ±50 N·m | XM540/XM430 stall 4.1–10.6 N·m | ≥4.7× | Datasheet |
| **Interbotix VX300s** | Shoulder / Elbow | ±50 N·m | XM540/XM430 stall 4.1–10.6 N·m | ≥4.7× | Datasheet |
| **Kinova Jaco2** | Wrist J5 | ±30.5 N·m | Datasheet KA-58 peak 6.8 N·m | 4.49× | Datasheet |
| **Unitree Z1** | Arm / J3 | ±80 N·m · J3 −274° | Datasheet max 33 N·m · J3 −165°\~0° | Torque 2.42× · Angle exceeded | Datasheet |
| **PAL TIAGo** | Dual-arm J1/J3 | Left/right arm limits asymmetric | Symmetric arms should mirror | Internal Inconsistency | Internal Inconsistency |
| **Unitree G1** | Selected actuators | No torque limit (unbounded) | Datasheet knee peak 90/120 N·m | Unbounded | Datasheet |
| **Spot / SpotArm / B1 / Go2 / PR2** (5 robots) | All axes | No torque limit (forcerange omitted) | All physical actuators have finite torque bounds | All 5 unbounded | Conservative Est. |

Passing (5 robots): **KUKA IIWA** (40/110/176 N·m), **UR5e** (28/150 N·m), **Sawyer** (9/40/80 N·m), **Baxter** (15/50/100 N·m), and **Kinova Gen3** (simulated J5 32 N·m is within the 34 N·m datasheet peak and excluded).

</details>

<details>
<summary>BEHAVIOR-1K · 5 Flagged · 9 Pass</summary>

**BEHAVIOR-1K · All 14 Physical Robots**

Basis and notes · Datasheet · Internal Inconsistency

| Robot | Affected Joints | Simulated | Hardware Limit / Est. | Ratio / Finding | Basis |
| --- | --- | --- | --- | --- | --- |
| **UR5e** | All 6 axes | Speed 100 rad/s · Torque 100 N·m | Datasheet 180°/s (3.14 rad/s) · Wrist 28 N·m | Speed 31.8× · Wrist 3.57× | Datasheet |
| **Hello Robot Stretch** | Wrist / Head / Gripper (12 axes) | All 12 axes 100 N·m | XL430/XM430 stall 1.5–4.1 N·m | 24–67× | Datasheet |
| **Galaxea R1** | Torso 4 axes / Wrist | Torso effort=0, vel=0 · Wrist speed 25.13 rad/s | 1,440°/s exceeds typical cobot wrists; torso effort & vel set to 0 | Config mismatch / Wrist speed | Internal Inconsistency |
| **Galaxea A1** | Arm / Wrist | Wrist 25.13 rad/s (1,440°/s) · Selected axes 200 N·m | Lightweight arm well below 1,440°/s & 200 N·m | Speed & torque exceeded | Conservative Est. |
| **PAL TIAGo** | Torso / Dual-arm | Torso/arm config mismatch (plus 6 links violate triangle inequality) | Body dynamics & drive mismatch | Config mismatch | Internal Inconsistency |

Passing (9 robots): **Franka, Kinova, Fetch, Freight, Husky, LoCoBot, R1Pro, TurtleBot, VX300s** (1 BehaviorRobot is a virtual VR avatar).

</details>

<details>
<summary>RLBench · 3 Flagged · 2 Pass</summary>

**RLBench · All 5 Robots (Native CoppeliaSim 4.1.0 Readback)**

Basis and notes · Datasheet · Internal Inconsistency

| Robot | Affected Joints | Simulated | Hardware / Model Limit | Ratio / Finding | Basis |
| --- | --- | --- | --- | --- | --- |
| **UR5** | Wrist J4–J6 | All 6 joints 160 N·m | Datasheet wrist max 28 N·m | Wrist 5.71× | Datasheet |
| **Kinova Jaco** | Gripper fingers | Initial target 7.75–104.72 rad | Model finger limits [0, 1.047] rad | Target 7–100× model limit | Internal Inconsistency |
| **Kinova Mico** | Gripper fingers | Initial target 7.75–104.72 rad | Model finger limits [0, 1.047] rad | Target 7–100× model limit | Internal Inconsistency |

Passing (2 robots): **Franka Panda** and **Sawyer** match hardware datasheets.

</details>

<details>
<summary>RoboLab · 1 Flagged · 1 Pass</summary>

**RoboLab · Both Robots (PhysX Readback Across 47 Official Scenes)**

Basis and notes · Datasheet

| Robot | Affected Joint | Simulated | Datasheet Limit | Finding | Basis |
| --- | --- | --- | --- | --- | --- |
| **Franka Panda (DROID)** | Main-arm J4 | 49 initial drive targets outside physical stops | Datasheet J4 range −176.0° \~ −4.0° (−3.07 \~ −0.07 rad) | Main arm out of bounds at reset | Datasheet |

Passing (1 robot): **Kinova Gen3** joint limits and drive targets pass.

</details>

<details>
<summary>SIMPLER · 2 / 2 Flagged</summary>

**SIMPLER · Both Evaluation Robots (Native SAPIEN 2.2.2 Readback)**

Basis and notes · Datasheet · Internal Inconsistency

| Robot | Item | Simulated | Hardware / Model Baseline | Finding | Basis |
| --- | --- | --- | --- | --- | --- |
| **WidowX 250S** | Gripper target / Actuators | Gripper initial target out of bounds; controller capacity above bundled model | Datasheet grip width 30–74 mm (finger 15–37 mm); servo stall 1.5–4.1 N·m | Target out of bounds + Inconsistency | Datasheet · Internal Inconsistency |
| **Google Robot** | Gripper target / Actuators | Gripper initial target out of bounds; controller capacity above bundled model | Proprietary hardware, no public datasheet (checked against bundled model) | Internal Inconsistency | Internal Inconsistency |

</details>

<details>
<summary>G1 Factory · 1 / 1 Internal Inconsistency</summary>

**G1 Factory · Robot Details (Native Isaac Sim 6.0 / PhysX Readback)**

Basis and notes · Internal Inconsistency

| Robot | Item | Simulated | Datasheet Ref / Model Baseline | Finding | Basis |
| --- | --- | --- | --- | --- | --- |
| **Unitree G1** | 2 official whole-body controllers | 28 joint torque capacities exceed bundled G1 asset limits | Datasheet knee peak 90 N·m (Std) / 120 N·m (EDU); compared vs. bundled asset | Controller vs. asset mismatch | Internal Inconsistency |

</details>

<details>
<summary>RoboDojo · 1 Exceeded · 1 Pass</summary>

**RoboDojo · Both Robots (Isaac Sim 5.1 / PhysX · Verified Against v1.1 Latest)**

Basis and notes · Datasheet · Conservative Est.

| Robot | Affected Joints | Simulated | Hardware Limit / Est. | Ratio / Finding | Basis |
| --- | --- | --- | --- | --- | --- |
| **ARX-X5** (100 layouts) | J1–J6 | J1–J5 ±573° · J6 ±179.9° · All axes 100 N·m | Single-turn ≤±180° · Wrist motor peak 7.0 N·m | Angle ≥3.2× · Wrist ≥14.3× | Datasheet · Conservative Est. |

Passing (1 robot): **Franka Panda** (4 official layouts) matches datasheet (J1–J4 87 N·m, J5–J7 12 N·m).

</details>

<a name="recommendations"></a>

## Three Engineering Safeguards for Physically Consistent Benchmarks

Simulation asset libraries now span tens of thousands of objects, yet physics authoring still relies heavily on manual tables and global defaults. To address these four deviation classes at asset ingestion, runtime loading, and policy evaluation, we recommend three practical safeguards:

### 1. Estimate Physics Automatically from Geometry & Material

Replace manual heuristics and global defaults at ingestion time to prevent underweight assets, oversized inertia, and extreme friction at the source.

- Derive plausible mass and density ranges from 3D mesh dimensions, solid/hollow structure, and standard material density tables
- Compute physically consistent mass, inertia tensors, and standard dry friction (μ ∈ [0.15, 1.5]) directly from material assignments
- Automatically rescale mass by s³ and inertia by s⁵ whenever assets are scaled or welded

### 2. Run Automated Solver-Level Validation Before Release

Integrate runtime physics assertions into CI pipelines to catch deviations that only appear after solver initialization.

- Load initialized scenes in the target physics engine and read back active solver parameters instead of relying on XML/USD text parsing
- Catch default-density fallbacks, un-updated inertia after mass overrides, and unbound physics materials
- Check robot configs against manufacturer hardware datasheets to block relaxed joint limits, over-provisioned torque, and out-of-bounds initial targets

### 3. Add Realistic-Physics Regression to Policy Evaluation

Before reporting simulation success rates or deploying to hardware, run a realistic-physics regression pass to identify policies overly sensitive to specific parameter settings.

- Re-evaluate policies with density, inertia, friction, and robot actuation limits set within realistic physical intervals
- Log peak joint torques and angles for demonstrations and policies to flag reliance on out-of-spec actuation
- Publish a physics audit manifest and runtime readback script alongside each benchmark release

### physics_ci_gate.yaml · 5 Recommended Pre-Release Runtime Assertions

```yaml
# Run after scene.reset() / step(0) on solver-readback runtime parameters
runtime_physics_assertions:
  1_effective_density:    rho_eff >= 200 kg/m³             # Solid rigid lower bound; verify hollow/light objects via shell mass or allowlist
  2_inertia_triangle:     I1 + I2 >= I3 > 0                # Principal moments in CoM frame must satisfy 3D triangle inequality
  3_inertia_bbox_bound:   I_max <= 0.75 * m * L²           # Stricter than audit cutoff mL²; catches scale/mass-override mismatches
  4_collider_friction:    0.1 <= mu_collider <= 2.0        # Read back from collider solver layer to catch unbound materials
  5_actuator_hw_parity:   q_init in [q_hw_min, q_hw_max]   # Initial target in bounds and tau_limit <= tau_hw_max
```

The value of simulation benchmarks lies in faithfully reflecting real-world physical constraints at manageable engineering cost. Grounding active runtime density, inertia, friction, and actuation bounds in physical reality provides a sound foundation for cross-benchmark comparison and Sim2Real transfer.

<a name="limitations"></a>

## Methodological Limitations

- **Boundary ambiguity & conservative thresholds:** Empty bottles, cardboard boxes, and composite objects are difficult to weigh from geometry alone; meanwhile, our permissive inertia (q ≤ 1.0) and friction (μ ≥ 3.0) cutoffs intentionally exclude mild deviations to avoid false positives.
- **Public/sampled scope & version snapshot:** Very large asset pools are audited via sampling, and encrypted bundles are checked only on unencrypted public tasks. All results reflect December 2026 repository snapshots and may be updated upstream.
- **Initialization-time rigid-body & joint scope:** This audit evaluates initialized rigid-body and actuation parameters and does not directly assess a benchmark’s task design or overall policy evaluation value.

## Future Work

- **Two-sided mass & density checks:** Extend beyond underweight lower bounds to also audit anomalously heavy assets.
- **Broader benchmark & asset coverage:** Expand from sampled pools to full asset sets and incorporate additional open-source benchmarks.
- **Fine-grained AI-assisted physical estimation:** Combine visual appearance, internal structure, and task context for nuanced physical checks beyond fixed cutoffs.
- **Non-rigid physics auditing:** Extend runtime parameter checks to cloth, deformables, ropes, and fluids.
