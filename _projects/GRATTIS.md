---
layout: page
title: GRATTIS
description: Gravitational Reference Advanced Technology Test in Space - A NASA ESTO funded satellite mission with the goal to confirm performance of the S-GRS, an ultra-sensitive electrostatic inertial accelerometer in space.
img: assets/img/GRATTIS/GRATTIS_Geoid-88_4kb_cropped.png
importance: 1
category: work
related_publications: true
---

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/GRATTIS/GRATTIS_Geoid-88_4kb.png" title="GRATTIS orbital render" caption="Orbital concept render of the GRATTIS payload aboard an Apex Space Ares spacecraft bus over Earth's gravity field." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

## Satellite Geodesy and the Geoid

Geodesy is the science of measuring, mapping, and understanding the shape, orientation, and gravity field of the Earth as a function of time. While many engineering problems can treat the Earth as a sphere with uniform density, in reality the planet is an oblate spheroid of rotation with mountains, ocean basins, mantle convection, and constantly shifting water and ice mass. Measuring how those mass variations perturb gravity allows us to track global sea level rise, ocean circulation, terrestrial groundwater storage, polar ice sheet degradation, and seismic or isostatic crustal shifts, while also supporting precision orbit determination and global positioning.

Surface gravimetry only provides local measurements that miss global-scale effects, which is why satellite geodesy became essential starting with SPUTNIK and later dedicated gravity missions such as CHAMP, GRACE, GOCE, and GRACE-FO. To visualize Earth's gravity field, geodesists use the **geoid**: the equipotential surface $$W = W_0$$ where the force of gravity is everywhere perpendicular, roughly corresponding to the "sea level" water would settle to in static equilibrium. The geoid height $$N$$ measures the deviation of that surface relative to a smooth reference ellipsoid $$U = U_0$$, and the gravitational potential is expanded mathematically in spherical harmonics with Stokes' coefficients $$C_{nm}$$ and $$S_{nm}$$ up to a maximum degree $$n_{\max}$$. As mission sensitivity has improved, global geoid models have progressed from 15 degrees of harmonics (SE1 in 1966) to 70 degrees (EGM96S in 1996) and 2,160 degrees (EIGEN-6C4).

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/GRATTIS/GeoidTopology(1).png" title="Geoid, ellipsoid, and topography" caption="Relationship between surface topography ($h_t$, $H$), the reference ellipsoid ($U = U_0$), and the geoid ($W = W_0$, height $N$). Image credit: Barthelmes." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/GRATTIS/Geoid_Models(1).png" title="Geoid model resolution progression" caption="Progression of Earth geoid resolution relative to WGS-84: SE1 (15 degrees, left), EGM96S (70 degrees, middle), and EIGEN-6C4 (2,160 degrees, right). Image credit: Mikhailov et al." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## Overview of GRATTIS

By observing disturbances to satellite orbits, one can recover differences in Earth's gravitational field compared to point-mass assumptions. On-board accelerometers measure small non-gravitational perturbations—due to atmospheric drag, solar radiation pressure, or micro-meteorite impacts—so they can be removed from the total orbital motion to isolate pure gravity recovery. Previous gravity missions such as GRACE and GRACE-FO used a pair of satellites with micrometer- to nanometer-level microwave or laser ranging interferometers (LRI) to track relative position and velocity. However, the on-board accelerometers on those missions showed noise performance roughly 10 times worse than the GRACE-FO LRI, making the accelerometer the limiting instrument.

The **Gravitational Reference Advanced Technology Test In Space (GRATTIS)** mission, proposed by the University of Florida's [Precision Space Systems Laboratory (PSSL)](https://pssl.mae.ufl.edu/) and funded through NASA ESTO, will demonstrate the end-to-end functionality and sensitivity performance of the **Simplified Gravitational Reference Sensor (S-GRS)**—an ultra-precise electrostatic inertial sensor designed for future Earth geodesy missions {% cite conklin2025grattis davilaalvarez2022simplified %}. GRATTIS is planned to launch in 2027 on a SpaceX Falcon 9 rideshare using an Apex Space Ares microsatellite bus, carrying two identical S-GRS units as its primary payload alongside the University of Arizona's ODIN optomechanical accelerometer as a secondary payload.

The S-GRS adapts flight-proven technology from the LISA Pathfinder Gravitational Reference Sensor (GRS) into a smaller form factor for Earth observation. It consists of a free-falling 30 mm, 0.5 kg gold-coated tungsten cubic test mass (TM) suspended inside an electrode housing (EH) with a nominal 0.6 mm gap on all sides. Twelve sensing and actuation electrodes plus six bias injection electrodes measure all six degrees of freedom capacitively and electrostatically apply forces and torques to keep the TM centered at a nanometer level. Removing the ~10 $$\mu\text{m}$$ gold grounding wire used in GRACE accelerometers—replacing it with a UV LED photoelectric charge management system—along with increasing the TM mass and electrode gap enables an estimated 10× improvement in sensitivity over GRACE accelerometers (and over 500× on a drag-compensated bus), targeting an acceleration noise floor of $$\le 10^{-11}\text{ m/s}^2/\sqrt{\text{Hz}}$$ at 1 mHz {% cite davilaalvarez2022simplified conklin2025grattis %}.

To prove this noise floor in orbit without a second ranging spacecraft, GRATTIS flies two S-GRS units mounted symmetrically about the spacecraft center of mass (CoM). Differencing the outputs of the two accelerometers cancels common-mode spacecraft drag and external body forces, leaving the combined sensor noise plus rotational coupling terms:

$$
\sqrt{2}\mathbf{n} = \ddot{\mathbf{r}} + \dot{\boldsymbol{\omega}}_{\text{SC}} \times \mathbf{r} + 2\boldsymbol{\omega}_{\text{SC}} \times \dot{\mathbf{r}} + \boldsymbol{\omega}_{\text{SC}} \times (\boldsymbol{\omega}_{\text{SC}} \times \mathbf{r})
$$

While inertial pointing keeps the spacecraft angular rate $$\boldsymbol{\omega}_{\text{SC}}$$ small so Coriolis and centripetal terms remain negligible, residual angular acceleration jitter $$\dot{\boldsymbol{\omega}}_{\text{SC}} \sim 10^{-6}\text{ rad/s}^2/\sqrt{\text{Hz}}$$ in the mHz sensing frequency band couples directly through uncertainty in the separation vector $$\mathbf{r} = \mathbf{r}_1 - \mathbf{r}_2$$ between the two test mass centers. To keep the Euler contribution below the $$10^{-11}\text{ m/s}^2/\sqrt{\text{Hz}}$$ mission goal, the relative separation between the two test masses (~227 mm center-to-center) must be known to **better than 10 $$\mu\text{m}$$** (and relative orientation to within 100 $$\mu\text{rad}$$) in all 3 axes across launch, thermal cycling, and mission operations.

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/CMMT.png" title="CMMT ground testbed CAD" caption="CAD model of the Charge Management and Metrology Testbed (CMMT), which uses a 200 nm-resolution vacuum hexapod to move the electrode housing around a stationary surrogate test mass." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/TM_Kinematics1.png" title="Dual S-GRS kinematics diagram" caption="Kinematics of the dual S-GRS arrangement relative to the spacecraft CoM frame ($S$) and test mass frames ($T_1$, $T_2$), showing why uncertainty in $\mathbf{r}$ drives Euler noise." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## Precision Manufacturing

My first hardware contributions at PSSL centered on precision manufacturing for the Charge Management and Metrology Testbed (CMMT) led by Zane Forrester, as well as machining molybdenum flight hardware components. Because the CMMT holds its test mass stationary on a mounting shaft while moving the electrode housing around it on a hexapod, TM mass is irrelevant—allowing aluminum surrogate cubes to replace tungsten for ground testing. However, with a nominal electrode gap of only 0.5 mm, any dimensional error above 50 $$\mu\text{m}$$ introduces over 10% uncertainty in gap size, so every 30 mm side length, flatness, perpendicularity, and parallelity feature carried a bilateral **$$\pm 25\text{ }\mu\text{m}$$** tolerance.

<div class="col-md-4 float-md-right ml-md-4 mb-3">
  {% include figure.liquid path="assets/img/GRATTIS/Gold_TM_Held.JPG" title="Gold-coated 30 mm test mass" caption="Finished 30 mm aluminum surrogate test mass after receiving its 500 nm gold coating, showing the grabbing-finger interface." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

I machined the TM blanks on a Haas VF-3 3-axis CNC mill at the UF Design and Manufacturing Lab. Early two-operation runs using an 8-tooth face mill, end mill, and spring pass showed a subtle thermal anomaly: while the center of each face measured within tolerance, the corners and edges sat 30–50 $$\mu\text{m}$$ proud. Machining heat (~50–75 °C temperature rise) expanded the aluminum during the spring pass, causing the stiffer outer material to contract less than the center once cooled. To eliminate this, I redesigned the workflow into a 7-operation sequence using a single-tooth fly cutter—which generates far less cutting heat and produces a cleaner finish—referencing the calibrated vise back and base (flat and perpendicular within 12.5 $$\mu\text{m}$$) as datums across all six faces.

Across the finished batch, eight TM blanks met specification. Prior to and following 500 nm gold coating, I verified them with a 9-point 1 $$\mu\text{m}$$-resolution micrometer grid and then programmed a Hexagon Coordinate Measuring Machine (CMM) with a custom Kapton-lined aluminum vise to measure 25–30 points per face for full GD&T verification. Three test masses (D, E, and F) achieved **under 10 $$\mu\text{m}$$ average total deviation** across all linear, flatness, perpendicularity, and parallelity metrics (7–8 $$\mu\text{m}$$ overall). As a cross-check, we scanned TM G on a Zygo NewView 9000 3D optical surface profiler at UF's Nontraditional Manufacturing Lab, confirming sub-micrometer surface roughness ($$S_a < 1\text{ }\mu\text{m}$$) and general agreement with the CMM plane data. Alongside the CMMT surrogates, I also CNC-machined molybdenum flight hardware parts for the S-GRS assembly using a custom multi-pocket fixture plate.

<div class="row align-items-center">
  <div class="col-sm-5 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/TM_Caliper.png" title="9-point micrometer test mass metrology" caption="9-point face-to-face micrometer deviations (in $\mu\text{m}$ from 30 mm) showing the precision jump from face-milled blanks (B) to fly-cut blanks (E, F, H)." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/TMG_Right.png" title="Zygo 3D optical surface profile" caption="Zygo NewView 9000 3D optical surface profile of TM G's right face, verifying sub-micrometer roughness ($S_a < 1\text{ }\mu\text{m}$) and ~4 $\mu\text{m}$ peak-to-valley flatness." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_3548.JPEG" title="Molybdenum flight hardware machining" caption="CNC-machined molybdenum flight hardware components secured on a custom multi-pocket aluminum fixture plate." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## Quals Unit Thermal Testing

After the Technology Readiness Level 6 (TRL-6) Qualification S-GRS unit completed +3 dB vibration testing, it needed thermal-vacuum cycling across survival limits (-40 °C to +60 °C) and post-thermal functional verification of its Frangibolt release actuators and grabbing-finger caging mechanism. With a tight budget and schedule, I designed, built, debugged, and ran this thermal-vacuum test rig almost entirely independently, aiming to characterize Frangibolt RTD resistance as a function of temperature and set up the post-thermal Frangibolt firing test (which has not yet been run).

To bridge thermal power through the chamber's rear ISO-K 200 port without putting water lines or a Peltier inside vacuum, I designed a custom 6061-T6 aluminum standoff flange. On the atmosphere side, a 50 × 50 mm Peltier cooler is clamped under ~125 psi using Belleville spring washers against a Koolance PLT-UN50F cold plate fed by an EXC-900 liquid chiller. The peltier could provide about 177 watts of cooling with maximum efficiency to counter the radiation from the chamber and ambient convection from the atmosphere side of the flange. The EXC-900 was able to maintain a cold-plate temperature between 0 °C and -2 °C, allowing the peltier to push further into the -10 °C to -20 °C range at the unit's mounting surface.

Getting the rig vacuum-ready and thermally stable required solving several practical hardware problems:

- **Vacuum Leak Sealing:** Chamber pressure initially plateaued around $$3 \times 10^{-3}\text{ mbar}$$ due to a seam leak in the welded standoff flange; I pulled low-outgassing, low-viscosity AA-Bond EP30AN epoxy into the seam under rough vacuum and applied a secondary external coat to restore vacuum integrity.
- **Feedthrough & Control Hardware:** Mapped and wired 52+ vacuum-rated leads across D-Sub 25, D-Sub 15, and dual D-Sub 9 feedthroughs for the Frangibolts, piezos, load cells, and thermistors. I also integrated a 24 V / 20 A power supply, an RS232-to-USB interface for the PR-59 Peltier controller, and a Python automation script (_Evangelista_) coordinating chiller setpoints and PID ramps.
- **Evangelista:** Afforementioned python script which took care of data collection and control of the EXC-900, PR-59 Peltier controller board, and a DMM6500 reading off thermistor values. It acted as a watchdog control program, timing PID ramps and set-point periods, monitoring dangerous temperature changes or data loss, and automatically continuing thermal cycling constantly for over a week. It sent live telemetry, logging info, and emergency alerts to my personal devices through Discord while I was away from work.
- **Convective & Radiative Losses:** Atmosphere-side convection on the exposed aluminum standoff initially capped cold performance, so I added closed-cell foam insulation around the flange and wrapped the Quals unit in Kapton inside the chamber to reduce radiative heat gain from the walls.

Over a week, the system completed **8 continuous thermal cycles**, reaching **~61 °C** at the S-GRS mounting feet on the hot side and **~-15 °C** at the Frangibolt NTCs (**~-5 °C** on the S-GRS body) on the cold side—where the cold floor was limited by ambient lab temperature and residual flange/chamber heat load—while recording clean Frangibolt resistance-vs.-temperature characterization data throughout.

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_4293.JPG" title="Quals S-GRS mounted in vacuum chamber" caption="TRL-6 Quals S-GRS unit mounted inside the vacuum chamber onto the aluminum thermal standoff, with thermistors and actuator/load-cell harnesses routed to feedthroughs." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_4301.JPG" title="ISO-K 200 standoff flange and liquid chiller" caption="Atmosphere side of the custom 6061-T6 ISO-K 200 standoff flange showing the 50×50 mm cold plate plumbed to the Koolance EXC-900 liquid chiller." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_4367.JPG" title="Insulated flange during sub-zero operation" caption="Closed-cell foam insulation added around the standoff flange and coolant lines to cut convective losses, showing frost buildup on the clamp ring during cold cycles." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_4458.JPG" title="Quals unit wrapped in Kapton" caption="Quals S-GRS unit wrapped in Kapton inside the vacuum chamber to reduce radiative heat exchange with the room-temperature chamber walls." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/Quals_Thermal_Telemetry.png" title="Eight-cycle thermal telemetry" caption="Thermal telemetry across eight continuous vacuum cycles (July 17–24, 2026), reaching ~61 °C at the S-GRS feet and ~-15 °C at the Frangibolt NTC sensors." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## GRATTIS SMR Metrology: Concept to Flight Payload

Meeting GRATTIS's 10 $$\mu\text{m}$$ relative test mass position requirement starts with establishing an accurate pre-flight baseline. Because the tungsten test masses sit sealed inside their electrode housings, their centers cannot be probed directly once the sensors are assembled. Instead, each S-GRS housing carries **eight external Spherically Mounted Retroreflectors (SMRs)**—four on top and four on the bottom—whose vectors to the internal test mass center were measured by BAE Systems prior to final closure using a laser tracker ($$\pm 25\text{ }\mu\text{m}$$).

At UF, I developed the end-to-end metrology pipeline to link those unit-level vectors into the integrated spacecraft frame using our **Hexagon CMM** ($$\pm 2\text{ }\mu\text{m}$$ accuracy). First, I ran repeatability studies on the CMM to bound operator and hardware error, measuring 1.1–2.3 $$\mu\text{m}$$ standard deviation when remounting the same SMR ball or nest versus ~9.9 $$\mu\text{m}$$ across different mounts. I then wrote a MATLAB/Python pipeline using the **Kabsch least-squares algorithm** and Monte Carlo error propagation to fit each unit's pre-assembly coordinate system onto the CMM-measured SMR positions in the integrated payload frame, recovering both the relative orientation matrix and the 3D vector between test mass centers.

Before the flight sensors arrived, I validated and rehearsed the measurement routine at two stages:

1. **EDU SMR Program Testing:** Using the Engineering Development Unit (EDU) on the Hexagon CMM to build and debug the automated SMR probing routines and datum alignments.
2. **3D-Printed Payload Mockup:** Assembling a full-scale 3D-printed GRATTIS and ODIN structural mockup on the granite table to verify CMM stylus head angles, probe extensions, and collision clearances around the support structure and ODIN frame.

When the flight hardware arrived in late summer 2026, I first measured the dual flight S-GRS units mounted to their titanium support structure, and then executed full CMM metrology on the completely integrated GRATTIS + ODIN payload in both 0° and 180° orientations. The final integrated runs measured a test-mass center-to-center separation of **227.005 mm** (Orientation A, 0°, Kabsch $$l_{\text{rms}}$$ of 15.2 $$\mu\text{m}$$ and 11.0 $$\mu\text{m}$$) and **227.000 mm** (Orientation B, 180°, $$l_{\text{rms}}$$ of 15.0 $$\mu\text{m}$$ and 11.3 $$\mu\text{m}$$) with propagated uncertainty $$\pm[38.7, 16.5, 60.5]\text{ }\mu\text{m}$$—establishing our as-built pre-launch baseline as ongoing simulations work to refine our precision below 1 $$\mu\text{m}$$.

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_4113.JPG" title="EDU SMR metrology program development" caption="Developing and testing the Hexagon CMM SMR measurement program on the Engineering Development Unit (EDU) S-GRS." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_3600.JPG" title="3D-printed payload mockup on CMM" caption="Full-scale 3D-printed GRATTIS and ODIN structural mockup on the CMM used to verify probe reach and clearances prior to flight hardware arrival." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_4992.JPG" title="Dual flight S-GRS units on CMM" caption="Dual flight S-GRS units mounted to the titanium support structure during pre-integration CMM metrology." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_5010.JPG" title="CMM ruby stylus probing flight SMR" caption="Close-up of the Hexagon CMM ruby stylus probing one of the flight S-GRS SMR reference spheres." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_5015.JPG" title="Dual S-GRS backplate view on CMM" caption="View of the dual flight S-GRS units mounted inside the payload structure on the CMM granite table." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_5006.JPG" title="Full integrated GRATTIS payload on CMM" caption="Final integrated GRATTIS payload—including both S-GRS units, titanium support structure, baseplate, Moog isolators, and the University of Arizona's ODIN instrument—undergoing full-assembly CMM metrology." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## GRATTIS Payload and Spacecraft Integration

Beyond leading the payload metrology campaign, I supported virtually every hands-on phase of GRATTIS assembly and integration as part of the PSSL team. At UF, that began with helping integrate the University of Arizona's ODIN optomechanical accelerometer onto the flight frame prior to installing the S-GRS units, followed by cleanroom mechanical assembly, fastener torquing, mass checks, and harness routing across the payload deck.

Once final metrology and cleanroom preparations were complete at UF, our team transported the integrated payload to **Apex Space** to mate GRATTIS onto the Ares spacecraft bus. At Apex, I assisted with the overhead-crane payload lift and mechanical mating onto the spacecraft deck, followed by bus-level fit checks and environmental/functional testing alongside the electronics boxes and deployable solar arrays.

<div class="row">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_4904.JPEG" title="ODIN integration onto payload structure" caption="Integrating the University of Arizona's ODIN optomechanical accelerometer onto the payload structure prior to mounting the S-GRS units." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/IMG_5044.JPG" title="Final cleanroom assembly and harness routing" caption="Final cleanroom assembly and harness tie-down on the integrated GRATTIS payload at UF prior to delivery." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/P9190028.JPG" title="Crane mating payload to Ares bus at Apex Space" caption="Lowering the integrated GRATTIS payload via overhead crane onto the Apex Space Ares spacecraft bus." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row align-items-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/PA080067.JPG" title="Integrated GRATTIS payload on Ares bus" caption="Top-deck view of the GRATTIS payload, ODIN, and payload electronics boxes integrated onto the Ares spacecraft at Apex Space." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/GRATTIS/Ares_Bus_IRL.png" title="Integrated Ares spacecraft bus" caption="Integrated Apex Space Ares satellite bus with deployed solar arrays during spacecraft-level testing." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
