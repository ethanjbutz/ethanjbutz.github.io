---
layout: page
title: Treadmill Tricycle
description: An EML 3005 mechanical design project creating a human-powered walking tricycle driven by a mounted treadmill belt, with primary focus on SolidWorks CAD modeling, drivetrain packaging, and motion simulation.
img: assets/img/Tricycle_Treadmill/Render 4.png
importance: 3
category: work
related_publications: false
---

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" avoid_scaling=true path="assets/img/Tricycle_Treadmill/Render 4.png" title="Final Treadmill Tricycle SolidWorks render" caption="Final SolidWorks render of the Treadmill Tricycle assembly showing the canted treadmill deck, bolted handlebar clamp, contoured steering fork, inset hub bearings, and rear belt-and-gear drivetrain." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

## Overview & Design Specifications

**The Treadmill Tricycle** was a three-person final design project for **EML 3005** (Mechanical Design, Spring 2021) at the University of Florida, completed under Dr. Mike Griffis alongside teammates [Trevor Noyes](https://www.linkedin.com/in/trevor-noyes-2800/) and [Kat Hutt](https://www.linkedin.com/in/kat-hutt/). Most commercial "walking bikes" rely on electric motors and only use a treadmill as a generator; our goal was a purely mechanical vehicle powered directly by a rider walking at normal speed, built on a **three-wheel platform** so the operator never has to balance while stepping.

My primary role on the team was leading **all of the CAD work**: modeling the frame, steering assembly, rollers, shafts, bearings, retaining hardware, and drivetrain in SolidWorks; iterating the packaging from initial concept to final assembly; running the SolidWorks Motion Study; and validating critical welds and structural components.

The project was framed around the following core design targets and steady-state operating point:

- **Speed Multiplier:** Travel at least **3× faster** than walking speed — converting a `3.4 mph` adult walking pace into **`10.2 mph` (`14.96 ft/s`)**.
- **Output Force & Power:** Deliver **`20 lbf`** of forward propulsive force (**`405.82 W`** output power) sized for climbing a **`2.5°` incline** at steady speed (our broader grade spec also targeted exceeding a `6%` / `3.4°` highway grade, though at reduced speed for a constant rider effort).
- **Rider & Stride Envelope:** Support at least a **`300 lb`** adult rider and a **`30 in`** stride length (MIL-STD Human Engineering baselines), yielding a final walking belt length of **`35.3 in`**.
- **Size & Weight Targets:** Target bounding box of **`5 ft × 7 ft × 3 ft`** (H × L × W) and **`≤ 42 lb`** total mass.
- **Scope:** Focused on steady-state forward motion; startup transients (assumed running start), braking systems, and aerodynamic drag were intentionally excluded from this study.

---

## SolidWorks CAD Architecture & Iterations

The full SolidWorks assembly evolved through distinct design iterations as mechanical requirements, hardware retention, and drivetrain clearances were locked down:

- **Baseline Concept (`Render 1`):** Established the overall wheelbase, standing envelope, rear axle spacing, front fork angle, and slightly canted **6061 aluminum** treadmill deck (front sitting higher than the rear). This stage verified rider geometry before adding drivetrain hardware or weldment reinforcements.
- **Integrated Drivetrain Concept (`Render 2`):** Added triangular **gusset plates** welded where the vertical uprights meet the deck, rubber handlebar grips, the rear frame cutout housing the driven axle and spur gears, and the external notched-belt stage coupling the rear roller shaft to the countershaft.
- **Final Refined Assembly (`Render 4`, top):** Upgraded the steering interface with a **bolted handlebar stem and clamp bracket**, sculpted the head-tube-to-fork transition, modeled inset bearings at the frame hubs and rear arms, and finalized shaft spacing, belt routing, and hardware retention throughout.

<div class="row align-items-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" avoid_scaling=true path="assets/img/Tricycle_Treadmill/Render 1.png" title="Early baseline CAD render" caption="Early SolidWorks layout establishing the tricycle wheelbase, upright support frame, steering geometry, and canted treadmill deck prior to drivetrain packaging." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" avoid_scaling=true path="assets/img/Tricycle_Treadmill/Render 2.png" title="Intermediate drivetrain concept render" caption="Intermediate concept render adding welded upright gussets, contoured fork and grips, the rear frame cutout, and the external belt and internal spur-gear drivetrain." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

To keep walking effort low, the `35.3 in` treadmill belt rides over a flat **low-friction Delrin (acetal) support plate** mounted inside the 6061 aluminum deck and wraps around two `1.2 in`-radius aluminum rollers at the front and rear. The steering column and front fork attach directly to the frame dropout above the passive front wheel, which handles steering exclusively while the two rear wheels sit on separate axles—one driven by the gearbox and one passive.

---

## Drivetrain Packaging & Four-Stage Power Flow

Packaging the transmission without interfering with the rider's feet drove the dual-plane rear layout shown in the close-up below. Rather than meshing gears directly beside the walking belt, power steps **outside** the frame via a notched belt to push the reduction stage rearward for stride clearance, then routes **back inside** the rear frame cutout through a countershaft to drive the wheel axle cleanly between supports.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/Tricycle_Treadmill/Render 3.png" title="Rear drivetrain CAD close-up" caption="Close-up of the rear frame cutout showing the external notched timing belt (N2 = 32 to N3 = 40), the AISI 1020 steel countershaft passing through the frame wall, and the internal spur-gear pair (N4 = 24 to N5 = 48) driving the rear wheel axle." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

The mechanical transmission operates across four sequential stages (each estimated at `92%` efficiency for **`71.6%`** overall system efficiency):

1. **Walking Belt to Pinion Shaft (`G_in`):** Rider stride turns the `1.2 in`-radius rear aluminum roller (`1.2 in/rad`).
2. **External Notched Belt (`G_23`):** A toothed belt links `N2 = 32` teeth to `N3 = 40` teeth (`40/32 = 1.25`), preserving rotation direction while adding rear stride clearance.
3. **Internal Spur Gears (`G_45`):** The countershaft transfers torque back inside the frame where `N4 = 24` teeth meshes with `N5 = 48` teeth (`48/24 = 2.0`).
4. **Driven Rear Wheel (`G_w`):** Output gear `N5` locks onto the driven axle turning a `9 in`-radius (`18 in`-diameter) wheel (`1/9 rad/in`).

Together, the four stages yield an exact **1:3 overall ratio** (3× linear speed amplification):

$$G_{\text{sys}} = G_{\text{in}} G_{23} G_{45} G_w = \left(1.2\text{ }\frac{\text{in}}{\text{rad}}\right)\left(\frac{40}{32}\right)\left(\frac{48}{24}\right)\left(\frac{1\text{ rad}}{9\text{ in}}\right) = \frac{1}{3}$$

Every major mechanical component was selected against Shigley machine-design calculations and modeled into the CAD assembly:

- **Bearings:** **SKF deep-groove ball bearings** support radial loads throughout the wheels, rollers, and shafts — **SKF 6204** (`20 mm` bore, `C_10 = 13.5 kN` vs. `0.85 kN` peak required on the countershaft at a `50,000 hr` design life and `n_D = 3`) on the rear axles and countershaft, and **SKF 6004** (`5 kN` vs. `0.54 kN` required) on the front wheel. **Tapered roller bearings** sit in the steering head/dropout, the only joint carrying substantial axial thrust.
- **Shafts, Keys & Axial Retention:** The countershaft (`0.7874 in` / `20 mm` diameter) and drivetrain axles use **AISI 1020 steel** (`S_ut = 57.2 ksi`, `S_y = 42.7 ksi`). Gears lock rotationally via **#3 Woodruff keys** (`FOS = 17.49` against shear), while **black-phosphate snap rings** seated in machined shaft grooves retain bearings and gears axially (`n_f = 8.58` fatigue, `n_y = 14.76` yield at the groove).
- **Welds & Fasteners:** Structural **6061 aluminum** joints use **4043 weld filler** (`S_y = 39.16 ksi`) with welded gusset plates reinforcing the upright-to-deck corners. The handlebar clamp uses **1/4-20 UNC Grade 5** steel hex-head screws (`FOS = 1.33` proof yielding, `FOS = 5.07` clamp shear, `FOS = 364` thread shear).

---

## Motion Study, FEA & Design Evaluation

To verify the CAD assembly before sign-off, we paired analytical calculations with SolidWorks simulations:

- **SolidWorks Motion Study:** Modeled belt mates between the treadmill rollers and `N2 → N3`, and solid-body gear contact between `N4 → N5`. Applying a constant **`49.867 rad/s`** input (`3.4 mph` at a `1.2 in` roller radius) against a **`180 lbf·in`** output load (`20 lbf` across the `9 in` wheel radius) yielded an average output wheel speed of **`1,157.5 deg/s` (`20.20 rad/s`)** — corresponding to **`15.15 ft/s` (`10.33 mph`)**, within **`~1.3%`** of the theoretical `14.96 ft/s` (`10.2 mph`).
- **Handlebar Weld Bead FEA:** Static SolidWorks FEA on the `4043`-filler weld bead (`0.10 in` throat, `0.20 in` diameter) under a **`60 lbf`** orthogonal rider push load returned **`2.34 ksi`** peak von Mises stress (**`FOS = 16.76`**), comparing within `13%` of the hand-calculated `2.70 ksi` (`FOS = 12.79`).
- **Roller Bending Check:** Static analysis of the aluminum treadmill rollers confirmed negligible bending under both `150 lbf` nominal loading and a worst-case **`300 lbf`** load concentrated at center span.

### Spec Check & Lessons Learned

The final CAD model successfully met the **3× speed multiplier**, **three-wheel stability**, **`300 lb` rider capacity**, and **`30 in` stride** requirements (`35.3 in` belt). It missed two physical-packaging targets: the final bounding box measured **`5.5 ft × 7.75 ft × 2.9 ft`** (slightly taller and longer than `5 × 7 × 3 ft`), and total solid-model mass reached **`110 lb`** versus the `42 lb` goal—primarily due to the solid 6061 deck structure and heavy-section geometry modeled for the first-pass analysis.

Looking back, future CAD iterations would focus on hollowing/trussing the frame deck to shed mass, adding **quick-disconnect or folding joints** for campus portability, integrating a **braking system**, and evaluating an optional alternator/battery and hub-motor assist to make hill starts and longer rides practical.
