---
layout: page
title: Airplane Couch Universal Remote
description: Personal project to repurpose DirecTV controllers embedded in the armrests of 90s American Airlines business class seats to send IR signals for controlling our Samsung TV and Bose sound system.
img: assets/img/RemoteProject/IMG_3211.JPG
importance: 1
category: fun
related_publications: false
---

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" avoid_scaling=true path="assets/img/RemoteProject/IMG_4509.JPEG" title="American Airlines business class couch seats" caption="The apartment couch in question: a pair of 1990s American Airlines business class seats handed down from a friend who snagged them at auction, complete with built-in DirecTV armrest button pads." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

## The Two-Remote Problem (and an Airplane Couch)

Every great over-engineered apartment project starts with a minor daily annoyance. Ours was keeping track of two remotes: our Samsung TV remote refused to adjust the volume on our older Bose speaker/subwoofer receiver, and universal remotes weren't cooperating either. Meanwhile, sitting right in our living room was the single coolest piece of college furniture imaginable—a pair of 1990s **American Airlines business class seats** handed down from a friend who bought them at auction, each with an obsolete **DirecTV button pad** built straight into the armrest.

Naturally, my roommate **Jaime van der Veken** and I decided the only sensible solution was to reverse-engineer both remotes, clone their infrared (IR) signals, and build custom electronics that would drop right inside those armrest housings. We started tinkering in **Fall 2020** and chipped away at iterations on and off through **late 2024**, sharing PCB design, mechanical CAD, and 3D printing duties along the way before I took the final miniaturized armrest PCB across the finish line myself.

---

## Early Prototypes & IR Reverse Engineering

To get off the ground, we pointed the original Samsung and Bose remotes at an IR receiver wired to an Arduino and captured the raw codes for the controls we actually used. From there, we built a handful of scrappy proof-of-concept prototypes to prove out wiring, button matrices, and layout before committing to custom PCBs:

- **Perfboard & Tactile Switches:** We wired an **Arduino Nano** directly to salvaged tactile switches on perfboard (and later stacked two perfboards together to shrink the footprint) just to validate basic pin mapping and signal transmission.
- **Cardboard Pad Mockup:** Before firing up PCB CAD, we cut a quick cardboard-and-foil template to sanity-check the quirky button spacing inside the armrest bezel.
- **IR Driver Reality Check:** Driving an IR LED straight off an Arduino pin worked up close, but the pin couldn't supply enough current for reliable couch-to-TV range. We added a small discrete transistor driver stage (a breadboard prototype first, then an SOT-23 transistor on the final board) to amplify the LED current.
- **Power Lessons:** Battery life on our early builds wasn't great—we hadn't built proper low-power sleep or efficient voltage regulation into the circuit yet—so we solved it the honest maker way by adding a physical on/off power switch. We also experimented with firmware for press-and-hold volume repeat, though it never made it into the finished build.

<div class="row align-items-center">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_0491.JPG" title="First perfboard Arduino Nano prototype" caption="October 2020: the earliest wired perfboard prototype pairing an Arduino Nano with tactile switches." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_7762.JPG" title="Compact stacked perfboard test" caption="A tighter stacked-perfboard iteration testing how small we could pack the buttons and controller." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_7759.JPG" title="Cardboard and foil armrest pad mockup" caption="Low-tech rapid prototyping: a cardboard and foil mockup approximating the DirecTV contact pad layout." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## Scaling Up First: `JIMBO` & the 12-Key Prototypes

Rather than fighting tiny armrest tolerances while still debugging electronics, we scaled the project _up_ into a full-size handheld remote using **12 mechanical keyboard switches** in a `2×6` grid. Across late 2021, we spun multiple full-size PCBs using **Arduino Nano 33 IoT** and **Nano Every** boards, trading off power options and LED layouts along the way:

- **Battery & Switch Iterations:** One build ran off a `3×AAA` holder with blue clicky switches and a single IR LED; **Version 3** upgraded to green switches, **dual IR LEDs** for better range/coverage, a **9 V battery**, and a slide power switch right beside the Nano 33 IoT.
- **Custom 3D-Printed Enclosure:** We modeled the board and battery assembly in SolidWorks and 3D-printed a chunky two-piece black shell—complete with a cutout for the dual IR LEDs, _"Designed in Gainesville by UF Gators"_ embossed on the bottom, and the highly scientific project codename **`JIMBO`** on top (just one of the silly names we gave each iteration).
- **Resin Icon Keycaps:** On a later pass, we swapped the blank black keycaps for custom resin 3D-printed icon keycaps so nobody had to memorize which button muted the Bose system.

<div class="row align-items-center">
  <div class="col-sm-5 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_3150.PNG" title="SolidWorks CAD render of the 12-key remote" caption="SolidWorks render of the 12-key mechanical-switch PCB, Arduino Nano, and 9 V battery layout before printing the enclosure." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_3144.JPG" title="Two 12-key PCB revisions side by side" caption="Two full-size prototypes side by side: Version 3 (top) with green switches, dual IR LEDs, 9 V battery, and an Arduino Nano 33 IoT, next to the 3×AAA blue-switch build (bottom)." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row align-items-center">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_3211.JPG" title="Assembled JIMBO 3D-printed remote" caption="The assembled 3D-printed JIMBO enclosure showing the dual IR LEDs peeking through the front nose cutout." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_3212.JPG" title="JIMBO enclosure internals" caption="Inside the two-piece shell with the PCB, switches, wiring, and 9 V battery packed tightly together." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_3214.JPG" title="JIMBO enclosure backplate" caption='Backplate detail: "Designed in Gainesville by UF Gators."' class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row align-items-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_6927.JPG" title="Version 3 PCB with resin keycaps and breadboard driver" caption="Custom resin 3D-printed icon keycaps on the Version 3 board alongside a breadboard test of the IR LED transistor driver circuit." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    <figure>
      <video
        controls
        muted
        playsinline
        preload="metadata"
        class="img-fluid rounded z-depth-1"
        style="width: 100%; height: auto;"
        title="Remote assembly video"
      >
        <source src="{{ 'assets/img/RemoteProject/Assembly.MOV' | relative_url }}" type="video/mp4">
        Your browser could not play this video inline. You can
        <a href="{{ 'assets/img/RemoteProject/Assembly.MOV' | relative_url }}">download Assembly.MOV</a>.
      </video>
      <figcaption class="caption">Short assembly clip from the remote build.</figcaption>
    </figure>
  </div>
</div>

---

## Shrinking It Down: The 2024 Armrest PCB

Once the big remote proved reliable, the real mechanical-meets-electrical challenge was cramming modern hobbyist hardware into a 1990s airline armrest module. In **mid-to-late 2024**, I designed the final **2-layer PCB in Altium Designer** solo to drop straight into the original DirecTV casing and mate with its factory rubber keypad:

- **Reverse-Engineered Pad Geometry:** I traced the original board outline, side clearance notches, mounting holes, and all **10 split contact pads**—including the slightly rotated center button—so the board would press squarely against the OEM **carbon-pill silicone membrane**.
- **Two-Sided Packaging:** All 10 exposed keypad contacts live on the top layer, while the **Arduino Nano Every** mounts directly on the back to minimize Z-height inside the shallow housing.
- **10-Key Control Map:** Narrowed down to the exact ten buttons we reached for every night: **Power**, **Select**, **Up / Down / Left / Right**, **Volume Up**, **Volume Down**, **Mute**, and **Return**.
- **Integrated IR Driver:** Routed the SOT-23 transistor driver (following the proud tradition of silly names, silkscreened **`robert`**), current-limiting resistor (`R1`), and IR LED header (`P1`) right at the top edge of the board.

<div class="row align-items-center">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/image.png" title="Altium 3D view of top contact pads" caption="Altium 3D render of the top layer replicating the 10 split contact pads for the OEM silicone carbon-pill keypad." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/image-1.png" title="Altium 2-layer PCB routing" caption="2-layer routing layout mapping Buttons 1–10 and ground returns around the rear-mounted Arduino Nano footprint." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/image-2.png" title="Altium 3D view of rear Arduino Nano and driver" caption='Bottom layer 3D view with the Arduino Nano footprint, SOT-23 transistor ("robert"), resistor R1, and IR LED header P1.' class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

<div class="row align-items-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_7766.JPG" title="Original DirecTV PCB and silicone keypad" caption="Teardown reference: the original 1990s DirecTV gold-pad PCB pulled from the armrest shell beside its conductive carbon-pill silicone keypad and an Arduino Nano Every." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid avoid_scaling=true path="assets/img/RemoteProject/IMG_9338.JPEG" title="Evolution from perfboard to 2024 Altium PCB" caption="Full hardware evolution side by side: early wired perfboard (left), stacked perfboard (center), and both sides of the fabricated 2024 Altium replica PCB with the Arduino Nano Every mounted (right)." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

## Outcome & Lessons Learned

In the end, the remotes actually worked—and the chunky `JIMBO` mechanical-switch builds saw plenty of real daily couch use in our apartment, finally letting us retire the two-remote juggling act. The miniaturized DirecTV-style PCBs functioned too, though in classic project-life fashion they never actually moved into the armrests: by the time the 2024 board wrapped up, the airplane seats didn't fit in our next apartment and were eventually sold.

Even without the final armrest install, this remains one of my favorite personal projects. Between reverse-engineering 90s consumer hardware, dialing in a tight two-layer Altium PCB, learning the hard way about IR LED drive current and battery drain, and 3D-printing enclosures with my roommate, it was a great crash course in turning an absurd living-room idea into real, working hardware.
