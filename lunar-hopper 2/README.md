![Lunar Hopper: preliminary feasibility study of an autonomous lunar hopper for payload transport and surface exploration. Mihir Sharma, Mechanical Engineering, University of Minnesota Twin Cities](figures/banner.png)

> **Project status: early research and concept development.**
> Research grounding and the concept summary are done. Calculations, CAD, simulation and the technical report are planned. This repository will be updated as each phase is finished.

---

## Overview

The Moon has essentially no atmosphere, so a "lunar drone" can't fly like a quadcopter. Rotors and propellers need air to make lift. A vehicle on the Moon has to move by expelling its own propellant, which makes it closer to a small reusable **hopper** than an Earth-style drone. It would make short powered takeoffs, travel in ballistic arcs and make controlled landings.

This project is a self-directed engineering investigation into what such a vehicle would actually require. The goal is to back the concept with credible research and first-principles calculations. It is **not** a claim that a flight-ready lunar vehicle has been designed.

📄 **[Engineering Portfolio (PDF)](docs/Lunar_Hopper_Engineering_Portfolio.pdf)** · **[Research Update, July 2026 (PDF)](docs/Research_Update_July_2026.pdf)** · **[Early Research Notes](docs/early-research-notes.md)**

---

## Why a hopper, not a rotorcraft

| # | Finding | What it means for the design |
|---|---|---|
| 01 | **Gravity cuts weight, not mass** | An object weighs about one-sixth as much on the Moon, but the vehicle still has to accelerate and stop its full mass. Lower gravity reduces the thrust needed to hold the vehicle up. It does not mean it can carry six times the cargo. |
| 02 | **Hop, don't spin** | With no atmosphere there is no lift for rotors. Motion comes from expelling propellant in short powered arcs, not from hovering. |
| 03 | **Landing is the harder half** | Takeoff mainly needs upward thrust. Landing has to remove velocity, stay upright, find a safe site and avoid tipping on uneven ground. |
| 04 | **Exhaust kicks up the surface** | Plume–surface interaction (dust, erosion, fast-moving particles) is a recognized risk to sensors and mechanisms, so dust has to be designed for from the start. |

---

## Concept: 36-thruster ring

<p align="center"><img src="figures/concept-thruster-ring.png" alt="36-thruster ring concept with 3-point landing gear" width="520"></p>

The current concept places **36 thrusters about 10° apart** in a ring around the center of mass, with **3-point landing gear**. The ring is a design idea to be tested, not a conclusion. It will be compared against simpler 4- and 8-thruster layouts.

| Possible benefit | Open concern |
|---|---|
| Many thrust points allow fine control | Would thrusters be controlled independently, or in groups? |
| A failed thruster could be compensated for | Would the remaining thrust create an unwanted turning moment? |
| The ring distributes thrust around the center of mass | Where do the tanks, payload, legs and sensors fit? |
| Smaller thrusters allow gradual adjustment | Do 36 valves and feed lines add too much mass and complexity? |
| Strong attitude-control authority | Would plumes strike the ground, the landing gear or each other? |

> **Key open question:** more thrusters do not automatically mean more stability. Stability depends on thrust direction, the center of mass, the control system and how quickly each thruster can respond.

---

## Preliminary system concept

<p align="center"><img src="figures/system-concept-layout.png" alt="Preliminary subsystem layout" width="760"></p>

*Concept layout only. It has not been modeled in CAD yet.*

| Part | Role |
|---|---|
| **Payload bay** | Holds the science or cargo payload. Its mass sets the baseline-payload question (25 / 50 / 90.7 kg). |
| **Propellant tanks (×2)** | Store the reaction mass. Along with the payload, a main driver of structural mass. |
| **36-thruster ring (base)** | Provides lift and attitude control. Being compared against 4- and 8-thruster alternatives. |
| **Sensor mast** | Cameras for picking a landing site. Needs shielding from exhaust-driven dust. |
| **Battery pack** | Powers the avionics and thruster valves. Sized against mission duration and number of hops. |
| **Landing legs (×3)** | Define the support footprint. The center of mass has to stay inside it on uneven ground. |

---

## Open questions for the next stage

- **Mission:** exploration, cargo delivery, or both?
- **Payload:** 25 kg, 50 kg, or a 90.7 kg (200 lb) baseline?
- **Range:** tens of meters per hop, or kilometers?
- **Flight profile:** a brief hover, or a mostly ballistic hop to save propellant?
- **Navigation:** how to identify a safe landing site without GPS?
- **Dust:** how to protect cameras and mechanisms from exhaust-driven regolith?
- **Center of mass:** how far can it shift when cargo is loaded or unloaded?
- **Environment:** daylight-only operation, or surviving the lunar night?

---

## Roadmap

| Phase | Work | Status |
|---|---|---|
| 1 | Define the research question and set up the source log and repository | ✅ Done |
| 2 | Literature review, scope and project roadmap | ✅ Done |
| 3 | Hover and hop thrust calculations (Python/MATLAB) | ⏳ Planned |
| 4 | First CAD pass: payload, tanks, thrusters and legs | ⏳ Planned |
| 5 | Static stress (FEA) check on the landing legs | ⏳ Planned |
| 6 | Trade study: 36-thruster ring vs. 4- and 8-thruster layouts | ⏳ Planned |
| 7 | Technical report: assumptions, results, limitations and future work | ⏳ Planned |

---

## Repository structure

```
lunar-hopper/
├── README.md
├── docs/
│   ├── Lunar_Hopper_Engineering_Portfolio.pdf   # 5-page project summary
│   ├── Research_Update_July_2026.pdf             # one-page research update
│   └── early-research-notes.md                   # findings, open questions and next steps
├── figures/                                      # concept diagrams
├── calculations/                                 # hover & hop calculations (planned)
├── cad/                                          # CAD models and design versions (planned)
└── references/
    └── sources.md                                # bibliography
```

---

## Key sources

NASA and NASA Technical Reports Server sources were prioritized. They support the general feasibility of lunar hopping vehicles and their main engineering concerns. They do **not** validate this project's payload, range or 36-thruster layout. Those remain open questions that need calculation and comparison. Full list: [references/sources.md](references/sources.md).

- Abel, P. B., et al. (2023). *Lunar Dust Mitigation: A Guide and Reference.* NASA TP 20220018746.
- NASA STMD (2020). *Plume-Surface Interaction (PSI).*
- NASA TechPort (2026). *Deployable Lunar Hopper (Hopper-TP), Project 116372.*
- Tyrrell, O. K., et al. (2022). *Design of a Lunar Plume-Surface Interaction Measurement System (SCALPSS).*

---

## Author

**Mihir Sharma**, Mechanical Engineering, University of Minnesota Twin Cities
<!-- Add your LinkedIn link on the line above, e.g. · [LinkedIn](https://www.linkedin.com/in/your-handle) -->

*Last updated: November 2026*
