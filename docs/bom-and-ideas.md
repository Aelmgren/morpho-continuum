# BOM Sketch & Innovative Directions

## Minimal first prototype (3 segments)
- 3D printed parts: PLA end plates + TPU flexures/bellows (or pure cable + spine)
- Cables: Dyneema or fishing line (4–6 strands per segment for 2–3 DoF bending)
- Actuators: small continuous-rotation servos or stepper + spool winches (cheaper than high-torque position servos)
- Electronics: ESP32 for cable control + optional IMU
- Cameras: cheap USB or CSI for vision
- Total hardware target: under $150 beyond printer and GPU rental

## Novel ideas to explore (not another rigid arm)
1. **Undulatory pipe crawler** — compliance lets it navigate irregular diameters; train policies that exploit body deformation.
2. **Whole-body wrapping gripper** — continuum segments that conform and grasp like an octopus arm or elephant trunk.
3. **Tensegrity-assisted hopping / rolling** — combine cable continuum with tensegrity elements for energy storage and impact resistance.
4. **Self-reconfiguring chain** — magnetic or mechanical connectors so segments can detach/reattach into different topologies (worm → multi-arm → tentacle).
5. **Generative morphology loop** — agents propose OpenSCAD params → print a few → collect short demos → train → keep the best locomotion style.
6. **Hybrid soft-rigid** — TPU continuum mid-sections with rigid tool tips for precision when needed.

These leverage underactuation and compliance — areas where learning methods (VLA, diffusion policies, RL) can discover behaviors that are hard to hand-engineer.

## Training notes
- Start with MuJoCo or Genesis for fast iteration.
- 10–30 hours of rented RTX 4090 time should be enough for first meaningful policies on simple tasks.
- Use LeRobot dataset format where possible for compatibility with existing tools.
