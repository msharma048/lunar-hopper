# Early Research Notes and Preliminary Design Questions

*Research update — July 2026. Originally drafted under the working name "Lunar Drone."*

## 1. Current Project Direction

The project is still in an early research and concept-development stage. The current goal is to understand what a functional “lunar drone” would actually require before beginning detailed calculations, CAD, or simulation work.

Because the Moon has essentially no atmosphere, this vehicle would not fly like a normal quadcopter. It would need to produce motion by expelling its own propellant, making it closer to a small reusable lunar hopper than an Earth-based drone. NASA has recently supported the development and testing of small robotic lunar hopper concepts, showing that hopping mobility is a real area of current technology development (NASA TechPort, 2026).

> **Working project title:** Preliminary Feasibility Study of an Autonomous Lunar Hopper for Payload Transport and Surface Exploration.

## 2. Early Research Findings

### 2.1 Lunar gravity changes weight, not mass

One important correction to the original brainstorm is the difference between mass and weight. An object weighs about one-sixth as much on the Moon as it does on Earth, but its mass remains the same. A 200-pound object would therefore weigh roughly 33 pounds-force on the Moon, but the vehicle would still have to accelerate and stop the full mass of that object (NASA, 2011).

- Lower gravity reduces the upward thrust needed to support the vehicle.
- It does not mean the vehicle can automatically carry six times as much cargo.
- Payload capacity will also depend on propellant, structure, tanks, landing gear, batteries, sensors, and safety margin.
### 2.2 The vehicle would be a hopper, not a rotorcraft

Propellers and turbine fans require surrounding air to generate lift. Since the Moon does not provide useful atmospheric air, the lunar vehicle must carry reaction mass and use thrusters. A practical mission may involve short powered takeoffs followed by ballistic arcs and controlled landings rather than long periods of hovering.

Hopping can be valuable because it allows a robot to cross slopes, craters, rocks, and other terrain that may be difficult for a wheeled rover. NASA has described hopper concepts as a way to survey lunar terrain and bypass major surface obstacles (NASA, 2025).

### 2.3 Landing may be harder than takeoff

Takeoff mainly requires enough thrust and control to move upward. Landing requires the vehicle to reduce its velocity, remain upright, identify a safe site, and avoid tipping on uneven ground. The landing system must therefore be considered together with the center of mass, thruster placement, landing-leg spacing, and control system.

- Three landing points define a stable plane, but only if the center of mass remains inside the support area.
- A wider landing-leg footprint may resist tipping, but adds size and mass.
- The vehicle may need to tolerate sloped or uneven terrain rather than assuming a flat pad.
### 2.4 Lunar dust is a major design issue

Rocket exhaust striking the lunar surface can disturb regolith and create dust clouds, surface erosion, high-speed particles, and possible cratering. NASA identifies plume–surface interaction as an important risk for lunar landing systems because it can obscure sensors, contaminate equipment, and damage nearby hardware (NASA, 2020; NASA Advanced Supercomputing Division, 2022).

Lunar dust is also abrasive and can interfere with mechanisms, thermal surfaces, cameras, seals, and other components. NASA’s lunar-dust guidance recommends treating dust prevention and control as part of the design rather than as an afterthought (Abel et al., 2023).

## 3. The 36-Thruster Ring Idea

The current concept is a ring of 36 thrusters spaced approximately 10 degrees apart. This may provide fine control and possible redundancy, but it is still a design idea that needs to be compared against simpler configurations.

| Possible benefit | Question or concern |
|---|---|
| Many thrust locations could provide fine control. | Would all 36 thrusters be independently controlled, or would they operate in groups? |
| A failed thruster might be compensated for by nearby thrusters. | Would the remaining thrust create an unwanted turning moment? |
| A ring could distribute thrust around the center of mass. | Where would the tanks, payload, legs, and sensors fit? |
| Smaller individual thrusters may allow gradual adjustments. | Would 36 valves and feed lines add too much mass and complexity? |
| The layout could create strong attitude-control authority. | Would the thruster plumes strike the ground, landing gear, or each other? |

> **Key idea to investigate:** More thrusters do not automatically make the vehicle more stable. Stability depends on the direction and position of the thrust, the center of mass, the control system, and how quickly each thruster can respond.

## 4. Main Questions for the Next Stage

- What is the main purpose of the first version: scientific exploration, cargo delivery, infrastructure inspection, or a combination?
- Should the baseline payload be 25 kg, 50 kg, or the original 200 lb / 90.7 kg concept?
- How far should one hop travel: tens of meters, hundreds of meters, or several kilometers?
- Would the vehicle hover briefly, or use a mostly ballistic hop to save propellant?
- How many hops should it complete before refueling or servicing?
- Should the vehicle use only landing legs, or combine hopping with wheels?
- How far can the center of mass move when cargo is loaded or unloaded?
- How many thrusters are actually needed for lift, steering, and backup control?
- How would the drone identify a safe landing site without GPS?
- How can cameras and mechanisms be protected from exhaust-driven lunar dust?
- Would the vehicle operate only during lunar daylight, or would it need to survive long dark and cold periods?
- What would make this vehicle more useful than an ordinary lunar rover?
## 5. Realistic Next Steps

The next stage should remain manageable. The goal is not to design every subsystem immediately, but to select a clear mission and complete a few basic calculations that guide the concept.

| Step | Manageable output |
|---|---|
| 1. Define the mission | Write a short paragraph describing what the vehicle carries, how far it travels, and why hopping is useful. |
| 2. Choose a baseline payload | Select one payload mass for the first model, while noting that other masses can be tested later. |
| 3. Compare thruster layouts | Sketch the 36-thruster ring and two simpler alternatives, such as 4 or 8 main thrusters. |
| 4. Perform a basic hover calculation | Estimate the total thrust needed to support the vehicle in lunar gravity. |
| 5. Perform a basic hop calculation | Estimate the starting speed and flight time for one short hop using a simplified ballistic model. |
| 6. Examine landing stability | Draw the landing-leg footprint and check whether the center of mass stays inside it. |
| 7. Begin a source log | Save each reliable source with notes explaining what information it contributes. |
| 8. Prepare a short update | Create a 2–3 page concept summary with the mission, key physics, open questions, and next calculation. |

## 6. Suggested Scope for the Summer

A realistic final project does not need to become a complete flight-ready design. A strong undergraduate outcome could include:

- A focused literature review using NASA and other technical sources.
- A clearly defined lunar cargo or exploration mission.
- Basic MATLAB or Python calculations for thrust and hop motion.
- A preliminary CAD concept showing payload, tanks, thrusters, and landing legs.
- A comparison of the 36-thruster ring with one or two simpler layouts.
- A short technical report documenting assumptions, results, limitations, and future work.
- A clean GitHub repository containing notes, code, figures, and design versions.

> **Reasonable final goal:** Demonstrate that the concept has been investigated using credible research and first-principles engineering—not claim that a complete lunar vehicle has been designed.

## Works Cited and Research Bibliography

The sources below were used to verify the early research statements in this document and provide a starting point for deeper study. NASA and NASA Technical Reports Server sources were prioritized.

- Abel, P. B., et al. (2023). Lunar Dust Mitigation: A Guide and Reference. NASA Technical Publication 20220018746. https://ntrs.nasa.gov/citations/20220018746

- NASA. (2011). Mass vs. Weight Introduction. https://www.nasa.gov/wp-content/uploads/2011/10/591747main_mvw_intro.pdf

- NASA. (2020). Plume-Surface Interaction (PSI). Space Technology Mission Directorate. https://www.nasa.gov/directorates/stmd/plume-surface-interaction-psi/

- NASA. (2025). Five Facts About NASA’s Moon-Bound Technology. https://www.nasa.gov/directorates/stmd/five-facts-about-nasas-moon-bound-technology/

- NASA TechPort. (2026). Deployable Lunar Hopper (Hopper-TP), Project 116372. https://techport.nasa.gov/projects/116372

- NASA Advanced Supercomputing Division. (2022). Rocket Plume-Surface Interaction Simulations for Moon Landings. https://www.nas.nasa.gov/SC22/research/project12.html

- Tyrrell, O. K., et al. (2022). Design of a Lunar Plume-Surface Interaction Measurement System (SCALPSS). NASA Technical Reports Server. https://ntrs.nasa.gov/citations/20210024671

- Amato, G. M., et al. (2011). Lower-Cost, Relocatable Lunar Polar Lander and Rover Concept. NASA Technical Reports Server. https://ntrs.nasa.gov/citations/20120013500

> **Research note:** These sources support the general feasibility and major engineering concerns of lunar hopping vehicles. They do not validate the proposed payload, range, or 36-thruster layout; those remain project questions requiring calculations and comparison.
