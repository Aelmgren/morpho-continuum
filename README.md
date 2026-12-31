# Morpho Continuum

**Modular continuum / tensegrity-hybrid robot for DIY innovation in novel actuation and locomotion.**

Open-source, 3D-printable, cable-driven continuum segments designed for home fabrication. Optimized for agent-driven design, sim-to-real learning on rented GPUs, and pushing beyond generic rigid actuators.

## Why this project?

Standard DIY robot arms use discrete joints and hobby servos. This project explores **continuum / soft-hybrid morphologies**:
- Cable-driven flexible segments (TPU + rigid PLA spines or pure tensegrity elements)
- Modular units that can be chained, reconfigured, or combined into multi-arm / worm / tentacle systems
- Learning control for underactuated, compliant motion (ideal for VLA / diffusion policies / RL)
- Generative design loop: AI agents propose new segment geometries, materials, and control strategies

Inspired by continuum robots, tensegrity systems (e.g. TeCoBot-style), soft robotics, and the open robotics layers from the 2026 roadmap (sim → body → learning).

## Quick Start

1. Print the base segment (CAD in `/cad` — to be added)
2. Assemble with fishing line / Dyneema cables + small servos or stepper winches
3. Run MuJoCo / Genesis simulation
4. Collect demos or train policies with LeRobot-style pipelines on rented GPUs
5. Iterate with the agent swarm prompts in `/docs/agent-prompts.md`

## Repository Structure

- `/cad` — OpenSCAD / FreeCAD parametric models for segments, end effectors, connectors
- `/sim` — MuJoCo / Genesis models and training configs
- `/firmware` — ESP32 / Arduino control for cables
- `/software` — Python data collection, policy training, ROS 2 optional nodes
- `/docs` — BOM, assembly, agent prompts
- `docker-compose.yml` — Local sim + training environment

## Key Files

- [Agent Swarm Prompts](docs/agent-prompts.md) — exact prompts for Claude / Grok / Cursor
- [BOM & Innovative Ideas](docs/bom-and-ideas.md)
- [Docker Compose](docker-compose.yml)

## License

Apache 2.0 — hardware and software.

## Next Steps

- Parametric OpenSCAD for variable segment length / stiffness
- Cable routing and pretension mechanisms
- MuJoCo model with soft contacts
- First training run: imitation of undulatory locomotion or grasping

Built for home makers who want to innovate rather than replicate standard actuators.

**Repo:** https://github.com/Aelmgren/morpho-continuum
