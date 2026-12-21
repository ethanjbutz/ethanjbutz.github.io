---
layout: page
title: LILAC
description: Lunar-Imaging, Low-Altitude CubeSat — An EAS 4700 senior capstone 12U CubeSat design aligned with NASA LEWIS mission requirements to image candidate Artemis III lunar landing sites.
img: assets/img/LILAC_Logo.png
importance: 2
category: work
related_publications: false
---

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/LILAC/IMG_5494.PNG" title="LILAC deployed 12U CubeSat render" caption="SolidWorks PhotoView render of LILAC in its deployed flight configuration, showing the two 6U folding solar arrays, gold MLI thermal wrapping, X-band patch antenna, and dual 1 N HPGP thrusters." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

## Mission Overview & Concept of Operations

**LILAC (Lunar-Imaging, Low-Altitude CubeSat)** was an eight-person senior aerospace design capstone project (EAS 4700, Fall 2022) at the University of Florida answering a NASA-style lunar CubeSat RFP ("LEWIS"). The mission concept called for a 12U co-manifested CubeSat riding aboard an SLS Block 1B / Artemis launch to enter low lunar orbit, capture sub-half-meter imagery of candidate Artemis III south-polar landing sites (such as Nobile Rim 2, Leibnitz Beta Plateau, and Malapert Massif), downlink the data via NASA's Deep Space Network (DSN), and execute a controlled lunar impact disposal.

The core RFP requirements drove every sizing decision across the spacecraft:

- **Form Factor & Mass:** 12U dispenser-compatible bus with a total fueled launch mass under **25 kg** and at least **2 kg** allocated to the optical payload.
- **Imaging Performance:** Resolve at least two **5 km × 5 km** candidate landing sites at **≤ 50 cm/pixel** Ground Sampling Distance (GSD), with four imaging passes per site over a minimum 14-day lunar operational window.
- **Communications & Disposal:** Direct X-band telemetry/commanding through the DSN and an end-of-mission deorbit burn targeting impact within **5 km** of **30°S, 70°W**.

Our baseline Concept of Operations spanned a **31-day mission** from launch to disposal. After a four-day cislunar transit following dispenser separation, LILAC uses two **Bradford ECAPS 1 N HPGP** monopropellant thrusters (burning **4.54 kg** of LMP-103S with **0.12 kg** of helium pressurant) for lunar orbit insertion (`215 m/s` ΔV) and orbit lowering into a `1,746 km` periapsis imaging orbit (`~11 km` altitude at periapsis). Across 24 days of science operations, the **TriScape 100** camera captures 4096 × 3072 imagery at **42.6 cm/pixel** GSD during two-minute periapsis passes (achieving `~300 m` swath overlap aided by lunar rotation), followed by four hours near apoapsis for battery charging and X-band downlink at `150 Mbps`. Out of **702 m/s** of available ΔV, the baseline mission used **592 m/s** (including an `80 m/s` disposal burn), leaving **110 m/s** in contingency reserve.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/LILAC/ConOps.png" title="LILAC 6-phase Concept of Operations" caption="Baseline 31-day Concept of Operations from SLS launch and four-day lunar transit through 24 days of low-altitude imaging passes and controlled lunar disposal." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## Systems Integration & Cross-Team Architecture

On Team 7, I served as **Integration Engineer** and **Electrical Lead**, while also sharing **Mechanical/Structures** responsibilities (CAD modeling, packaging, and structural FEA) alongside Mechanical Lead Michael Miranda. As Integration Engineer, I maintained the master SolidWorks assembly, tracked subsystem mass and center-of-mass budgets, established a shared spacecraft coordinate system, and coordinated external Interface Control Documents (ICDs) with two mechanical engineering capstone teams (**EML4501 Team 10** and **Team 2**) designing the canisterized satellite dispenser.

With the dispenser teams, we negotiated five physical spacecraft-to-dispenser contact interfaces—four corner guide rails plus a single **28 V umbilical connector** located at `(58, 58, 33) mm`—along with a `≥ 5 m/s` ejection velocity, a `-5 °C` to `+50 °C` stowed thermal band, and structural attenuation of launch vibroacoustic loads up to `800 Hz`.

Internally, several major architectural shifts between our Preliminary Design Review (PDR) and Critical Design Review (CDR) required re-packaging almost the entire 12U volume:

- **Dual Thrusters & Symmetric Fuel Tanks:** Propulsion expanded from one thruster and one tank in PDR to **two 1 N HPGP thrusters** fed by **two symmetric LMP-103S tanks** (plus a corner helium pressurant tank). Splitting the thrust kept the longest burn to `62 minutes` (safely inside the thruster's `1.5-hour` single-fire limit) and kept the X–Y center of mass centered at `(109.89, 107.72, 172.22) mm` near the `(113, 113) mm` center of thrust as propellant depleted.
- **Offsetting the Optical Payload:** Mounting both thrusters along the bottom central axis displaced the `1.1 kg` TriScape 100 camera, so I shifted the camera into the upper-left corner bay flush with the `+Z` face and stacked the avionics and power hardware on the opposite side.
- **Dropping Two Solar Arrays & Adding a Radiator Wall:** Detailed power budgeting showed two folding 6U wings provided more than enough margin, allowing us to cut the PDR four-wing layout in half. That freed an exterior side wall for a silver-Teflon aluminum radiator plate and bimetallic thermal louvers tied to the `18 W` X-band transmitter through a `13.6 g` pyrolytic graphite sheet (PGS) thermal strap. GNC also removed magnetorquers after confirming they were ineffective in the weak lunar magnetic field.

<div class="row align-items-center">
  <div class="col-sm-5 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/LILAC/LILAC_Render.png" title="Translucent internal CAD render" caption="Translucent SolidWorks render showing internal packaging: TriScape 100 camera and propellant tank on the left bay, dual 1 N thrusters along the center truss, and the electronics stack with the curved PGS thermal strap on the right." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/LILAC/Dimensions.png" title="Stowed and deployed CubeSat dimensions" caption="Overall envelope in millimeters: 226.3 × 226.3 × 366 mm stowed primary frame (240.36 mm width including folded arrays) expanding to a 917.8 mm solar wingspan once deployed." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## Mechanical & Structural Design (CAD & FEA)

The primary frame measured **226.3 × 226.3 × 366 mm** (expanding to **917.8 mm** across deployed solar panels) and was designed around **6061 aluminum** selected via a weighted trade study against 7075, 5005, and 3003 aluminum. To keep fabrication practical without laser heat-affected distortion, the outer frame panels were designed to be waterjet-cut flat and bolted along the edges.

Inside the frame, I built the CAD layout around a **central structural truss ("center beam")** paired with **four vertical mounting rods** that carry modular 6061 aluminum equipment plates from bottom to top: the EPS II unit, the On-Board Computer (OBC) and DC-DC converters, the ADCS board, and the X-band transmitter. Three orthogonal gyroscopes mount directly to the frame faces, two copper/bronze strap brackets secure the propellant tanks, and eight **Moog ShockWave isolators** (`640 g` total, later I used these same isolators in the [GRATTIS](/projects/GRATTIS/) mission) plus melamine foam and fiberglass lining (`73.5 g`) isolate the internal plates and payload from launch shock and acoustics. Across PDR to CDR refinements, frame mass dropped from `4.5 kg` to **2.00 kg** (well under its `5.64 kg` allocation), bringing total dry mass to **16.86 kg** and wet launch mass to **~21.4 kg**.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include video.liquid path="assets/video/Project_LILAC_PhotoView.mp4" title="LILAC SolidWorks CAD assembly and deployment animation" caption="SolidWorks PhotoView animation illustrating the internal structural stack, louver and solar-panel deployment, and outer MLI skin." class="img-fluid rounded z-depth-1" controls=true muted=true %}
  </div>
</div>

To verify structural margins under launch loads, I ran static structural Finite Element Analysis (FEA) in SolidWorks Simulation. All four corner dispenser rails received single-axis sliding constraints (reacting lateral loads while permitting axial motion along the dispenser guide), and worst-case simultaneous SLS launch accelerations (`Fx = +4G`, `Fy = +4G`, `Fz = +7G`, `Mz = -13.5 rad/s²`) were applied at the spacecraft center of mass.

- **Stress & Factor of Safety:** Peak frame von Mises stress reached **4.532 MPa** at the rounded ends of the corner rails (**FOS = 12.17**), while the highest localized stress anywhere in the assembly occurred in a base-to-frame fastener at **229 MPa** (**FOS = 2.709**, comfortably above the `1.5` minimum structural requirement).
- **Deflection:** Maximum resultant displacement (`URES`) was **0.101 mm** (`0.1 mm`) along the thinner `-Y` radiator panel wall, with typical X/Y wall deflection around **0.06 mm** and **0.025 mm** along the central truss.

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/LILAC/FEA_Setup.png" title="FEA boundary conditions and launch loads" caption="SolidWorks FEA setup showing single-axis rail constraints (green) and simultaneous launch acceleration and angular loads applied at the CoM (red)." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/LILAC/FEA_Deflection.png" title="FEA resultant displacement plot" caption="Resultant displacement under combined launch loads, peaking at 0.101 mm along the thinner -Y radiator side panel." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/LILAC/FEA_Stress.png" title="FEA von Mises stress distribution" caption="von Mises stress contour (display scale clamped at 1.5 MPa to resolve frame gradients), with peaks at 4.532 MPa on the rail ends and 229 MPa at a base fastener." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/LILAC/FEA_FOS.png" title="FEA Factor of Safety distribution" caption="Corresponding Factor of Safety distribution, showing a minimum FOS of 2.709 at the peak-loaded fastener and 12.17 on the aluminum frame." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## Electrical Power System (EPS, Power Budget & Harnessing)

As Electrical Lead, I built the mission power budget, ran component trade studies, designed the voltage-rail architecture and schematic, and modeled the 3D wire harness in SolidWorks.

Across the active subsystems, LILAC's baseline idle draw was **5.97 W** (**9.67 W** nominal idle assuming a `10%` duty cycle across the `37 W` total heater array), rising to a **11.12 W** mission-average nominal load and a **60.97 W** worst-case instantaneous peak if avionics (`5.97 W`), all heaters (`37 W`), and the X-band transmitter (`18 W`, `1.5 A` on the `12 V` line) operated simultaneously. Summing across the `436.5-hour` active/transit mission profile yielded **4,808 Wh** total energy consumed against **10,748 Wh** generated—more than a 2× energy margin. Even in the worst continuous eclipse window (`48 Wh` required; only `732–754 seconds` of total eclipse over the entire 31-day trajectory), the **80.4 Wh** onboard battery covered demand without deep discharge, and a single sunlit solar wing (`19.2 W`) exceeded nominal mission-average power.

Through trade studies, I selected and integrated the following power hardware (total electrical subsystem mass **2,965.22 g**, or `2.97 kg`):

- **Solar Generation:** Two **EnduroSat 6U Space Dart** folding panels (`1.514 kg` combined, `38.4 W` peak total, `-25 °C` to `+150 °C` operating range), which also packaged redundant Sun sensors and gyroscopes onto the wing faces.
- **Power Management & Storage:** **EnduroSat EPS II** (`1.373 kg` including the integrated `80.4 Wh` battery, `80.4 W` max delivery, `0.1 W` idle overhead, and native `3.3 V`, `5 V`, `12 V`, and `16.8 V` outputs).
- **DC-DC Conversion & Bus Redundancy:** Three converters tailored the EPS rails and eliminated single-point bus failures: a **CUI Inc. PRQE50W-E12-S28-D** (`12 V → 28 V`, `50 W`, `66 g`) to power the HPGP catalyst-bed heaters, thruster solenoids, and 10 Minco thermofoil heaters; a **Monolithic Power Systems MPQ3431AGL-AEC1-P** (`3.3 V → 5 V`, `40 W`, `1 g`) tapping the unused `3.3 V` EPS rail as a backup `5 V` feed for the OBC, ADCS, and camera; and an **APXW003A0X3-SRZ** (`16.8 V → 12 V`, `36 W`, `3.5 g`) providing backup `12 V` power for the X-band RF chain.

To close out CDR packaging, I mapped every power and converter connection in a 3D SolidWorks cable routing model using **F A3901-2-1-26** space-grade 26 AWG wire (`1.93 g/m`, `2.5 A` rated), bringing total harness length to **4.0 m** (`7.72 g`) with clean separation across the `3.3 V`, `5 V`, `12 V`, `16.8 V`, and `28 V` buses.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/LILAC/Electrical_Schematic.png" title="LILAC system electrical schematic" caption="System electrical schematic showing the EnduroSat EPS II, two 6U solar arrays, integrated battery, three DC-DC converters, 5 V/12 V bus redundancy, and 28 V heater and propulsion loads." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/LILAC/Cable_Routing.png" title="3D SolidWorks cable routing diagram" caption="3D SolidWorks harness routing diagram color-coded by voltage bus (3.3 V, 5 V, 12 V, 16.8 V, and 28 V) across the internal mounting plates, propulsion bay, and exterior antenna." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
