# MOSH: Modelling Self-Propelled Humans

**An Enhanced Agent-Based Simulation of Crowd Dynamics at Heavy Metal Concerts**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5\&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript\&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## Authors

**Felix Fink** and **Alfaxad Eyembe**
*2025*

---

## Table of Contents

* [Overview](#overview)
* [Background](#background)
* [Key Features](#key-features)
* [Live Demo](#live-demo)
* [Usage](#usage)
* [Technical Details](#technical-details)
* [MOSH vs MASHer Comparison](#mosh-vs-masher-comparison)
* [Mathematical Framework](#mathematical-framework)
* [Results](#results)
* [Future Work](#future-work)
* [Citation](#citation)
* [Acknowledgments](#acknowledgments)

---

## Overview

MOSH (Modelling Self-Propelled Humans) is an advanced agent-based simulation that models emergent crowd dynamics at heavy metal concerts. Building upon the groundbreaking MASHer (Mobile Active Simulated Humanoid) framework by Silverberg et al. (2013), MOSH introduces sophisticated social agent behaviors including:

* **Individual personality traits** (aggression, shyness, assertiveness, mobility)
* **Dynamic stamina and exhaustion systems**
* **Spatial satisfaction evaluation** for listeners
* **Type conversion mechanics** (listener ↔ mosher)
* **Enhanced social forces** with 2× stronger cohesion and 1.5× stronger alignment
* **Non-convertible listener behavior** with active fleeing
* **Physical barrier constraints** modeling real venue architecture
* **Circle pit self-organization** with coordinated rotation

This work demonstrates how incorporating psychological and physiological factors into particle-based models produces **robust emergent patterns** across wide parameter ranges without requiring carefully tuned initial conditions.

---

## Background

### MASHer Model (2013)

Silverberg et al.'s pioneering work applied Vicsek-like flocking models to mosh pit dynamics, revealing that:

* Mosh pits exhibit **gas-like kinetics** with Maxwell-Boltzmann velocity distributions
* Two primary states emerge: **disordered mosh pits** and **ordered circle pits**
* Simple local interaction rules can reproduce complex collective human behavior

**Key Limitation**: The MASHer model used stationary passive agents (v₀ = 0) and lacked individual behavioral diversity, limiting emergent complexity.

### MOSH Model (2025)

Our extension addresses these limitations by:

1. **Making passive agents dynamic**: Listeners actively evaluate spot quality, defend positions, and respond to crowd pressure
2. **Adding personality heterogeneity**: Each agent has unique traits affecting behavior
3. **Implementing physiological realism**: Stamina varies (15% tireless, 30% tire easily) with exhaustion-triggered rest cycles
4. **Enhancing social dynamics**: Initiators recruit, non-convertibles flee, satisfied listeners "plant their feet"
5. **Strengthening collective motion**: 2× cohesion, 1.5× alignment for stable pit formation

---

## Key Features

### MOSH Model Enhancements

| Feature                      | Description                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------- |
| **Individual Personalities** | Unique traits (aggression, shyness, assertiveness, mobility) per agent                |
| **Stamina System**           | 4-tier distribution: tireless (15%), high (20%), average (35%), low (30%)             |
| **Exhaustion Mechanics**     | Activity-based fatigue with rest-seeking behavior in listener-dense areas             |
| **Spot Satisfaction**        | Listeners evaluate positions based on stage proximity, density, and mosh avoidance    |
| **Dynamic Conversion**       | Probabilistic type switching influenced by energy, proximity, and social pressure     |
| **Initiator Moshers**        | 30% of moshers actively recruit through probing interactions                          |
| **Circle Pit Dynamics**      | 60% of moshers prefer circular motion with self-organizing synchronization            |
| **Enhanced Cohesion**        | 0.03 coefficient (2× increase) for tighter mosh pit formation                         |
| **Enhanced Alignment**       | 0.12 coefficient (1.5× increase) for coordinated group motion                         |
| **Non-Convertible Behavior** | Low-convertibility listeners (C < 0.15) exhibit 2.5× avoidance + active fleeing       |
| **Physical Barriers**        | Stage area constraint (y < 60) preventing agent intrusion                             |
| **Crystalline Packing**      | Listeners exhibit solid-like behavior when no moshers nearby (friction: 0.75 vs 0.95) |

### Simulation Controls

**MOSH Simulation**:

* Agents: 50-2000
* Mosher Percentage: 0-100%
* Stage Attraction: 0-1
* Density Avoidance: 0-1
* Mosh Attraction: 0-1
* Personal Space: 5-30
* Conversion Rate: 0-0.01

**MASHer Simulation**:

* Particle count adjustable
* Soft sphere repulsion (ε)
* Flocking strength (α)
* Noise level
* Speed preferences
* Fraction of active agents

---

## Live Demo

Live demo: [https://alfaxad.com/mosh.html](https://alfaxad.com/mosh.html)

---

## Usage

### Running Simulations

**MOSH Simulation (2025)**:

1. Click **Start** to begin
2. Observe emergent behaviors:

   * Red agents = Moshers (seek each other, slam, form pits)
   * Blue agents = Listeners (seek stage, avoid moshers)
   * Green rings = Tireless or satisfied agents
   * Orange rings = Exhausted moshers
   * Yellow dots = Initiator moshers
   * Red barrier = Physical stage boundary
3. Monitor real-time stats: Active Moshers, Resting, Listeners, Circle Pit status
4. Track angular momentum graph for circle pit formation

**MASHer Simulation (2013)**:

1. Use preset buttons: **Moshpit**, **Circlepit**, **Force Chains**, **Crystal**
2. Adjust parameters manually
3. Enable "Show Graphs" for vorticity visualization
4. Use WASD keys to apply external forces to active MASHers

### Parameter Tuning Tips

**For stable mosh pits**:

* Increase Mosh Attraction (0.6-0.8)
* Moderate Density Avoidance (0.3-0.5)
* Higher Mosher Percentage (20-30%)

**For circle pit formation**:

* High Mosh Attraction (0.7+)
* Lower Noise (MASHer model)
* Sufficient active moshers (20+)

**For listener crystallization**:

* Low Mosher Percentage (<10%)
* High Stage Attraction (0.5+)
* Low Conversion Rate

---

## Technical Details

### Architecture

```
mosh.html (single-file application)
├── HTML Structure
│   ├── Header (title, authors)
│   ├── Introduction (background, motivation)
│   ├── Features Section (comparison table)
│   ├── Mathematical Formulations (equations)
│   ├── MOSH Simulation (canvas + controls)
│   ├── MASHer Simulation (canvas + controls)
│   └── Conclusions (analysis, future work)
├── CSS Styling
│   ├── Typography (Newsreader 24 Pt font)
│   ├── Color scheme (#1F1E1D bg, #F0EEE6 text)
│   ├── Responsive layout (max-width: 800px)
│   └── Equation formatting
└── JavaScript Logic
    ├── MOSH Agent Class (800 lines)
    ├── MASHer Agent Class (600 lines)
    ├── Force calculation methods
    ├── Collision detection (spatial hashing)
    ├── Rendering pipeline (Canvas 2D API)
    └── Real-time graph visualization
```

### Performance

* **Agent Count**: Handles up to 2000 agents at 60 FPS
* **Spatial Partitioning**: Cell-based neighbor lists reduce collision checks from O(N²) to O(N log N)
* **Memory**: ~2MB RAM for 500 agents
* **Integration**: Velocity Verlet with Δt = 0.1

### Browser Compatibility

| Browser | Version | Status          |
| ------- | ------- | --------------- |
| Chrome  | 90+     | Fully supported |
| Firefox | 88+     | Fully supported |
| Safari  | 14+     | Fully supported |
| Edge    | 90+     | Fully supported |

---

## MOSH vs MASHer Comparison

| Feature                 | MASHer (2013)           | MOSH (2025)                              |
| ----------------------- | ----------------------- | ---------------------------------------- |
| **Passive Agents**      | Stationary (v₀=0)       | Dynamic with spot satisfaction           |
| **Energy System**       | None                    | Stamina tiers + exhaustion + rest cycles |
| **Type Conversion**     | Fixed at init           | Dynamic probabilistic switching          |
| **Social Structure**    | Uniform flocking        | Initiators, recruitment, personalities   |
| **Spatial Behavior**    | Position-based forces   | Satisfaction, territory defense, fleeing |
| **Circle Pits**         | Parameter-sensitive     | Self-organizing, robust                  |
| **Cohesion**            | 0.015                   | **0.03 (2× stronger)**                   |
| **Alignment**           | 0.08                    | **0.12 (1.5× stronger)**                 |
| **Emergence Stability** | Narrow parameter ranges | Robust across wide ranges                |
| **Realism**             | Aggregate statistics    | Individual heterogeneity + psychology    |

---

## Mathematical Framework

### MASHer Model

**Total Force**:

```
F_total^i = F_repulsion^i + F_propulsion^i + F_flocking^i + F_noise^i
```

**Key Equations**:

* Hertzian Repulsion: `F = ε(1 - r_ij/2r_0)^(5/2) * r̂_ij`
* Self-Propulsion: `F = μ(v_0 - v_i) * v̂_i`
* Flocking: `F = α * (Σv_j) / |Σv_j|`

### MOSH Model Extensions

**Enhanced Density Forces**:

```
F_density^i = Σ [f_collision(r_ij) + f_pressure(ρ_i, r_ij)]
f_pressure = (ρ_i - ρ_desired) × 200 × k_avoid × m_i × (1 - α_i × discomfort)
```

**Spot Satisfaction**:

```
S_i = 0.4×S_stage + 0.4×S_density + 0.2×S_mosh
```

Effects: `v_max ← v_max × (1 - 0.85×S_i)`, `f_friction = 0.7 + 0.1×(1-S_i)`

**Exhaustion System**:

```
e_i(t+Δt) = e_i(t) + [(v_i/4 × 0.0005) + (slams_i × 0.001)] × k_exhaustion^i
Rest triggered when: e_i > 0.7 + 0.1×σ_i
```

**Non-Convertible Listener Behavior**:

```
C_i = (1 - s_i) × a_i  [convertibility]
If C_i < 0.15: F_flee = 0.15 × (1 - d_mosh/80) × (r_i - r̄_mosh)/d_mosh
               + 2.5× stronger separation from moshers
```

**Circle Pit Dynamics**:

```
F_radial^i = -0.3 × sign(r_i - R_pit) × r̂_i
F_tangential^i = 0.8 × d_i × θ̂_i
```

**Physical Barrier**:

```
if y_i < 60: y_i ← 60, v_y^i ← max(0, v_y^i)
```

For complete mathematical derivations, see the **Mathematical Formulations** section in the HTML document.

---

## Results

### Emergent Phenomena Observed

1. **Spontaneous Phase Separation**: Active moshers segregate from passive listeners within ~500 timesteps
2. **Stable Mosh Pits**: Form and persist for 10,000+ timesteps across parameter ranges
3. **Circle Pit Self-Organization**: 8+ moshers automatically synchronize rotation (observed in 60% of runs with 20+ moshers)
4. **Exhaustion Waves**: Periodic cycles as tired moshers rest and recover
5. **Crystalline Listener Packing**: Solid-like behavior emerges when isolated from moshers
6. **Initiator-Driven Growth**: Pits expand via recruitment even from small initial populations
7. **Non-Convertible Zones**: Shy listeners create stable buffer regions around pit perimeter




---

## Future Work

### Planned Enhancements

1. Wall of Death: Opposing groups charging mechanic
2. Collective Jumping: Synchronized vertical motion patterns
3. Injury Risk Modeling: Collision force tracking and safety metrics


### Research Questions

* Can MOSH predict injury hotspots for safety planning?
* How do venue layouts affect emergence patterns?
* What parameter settings maximize enjoyment while minimizing risk?
* Can ML agents learn optimal crowd flow management?

---

## Citation

If you use this work in your research, please cite:

**MOSH Model (2025)**:

```bibtex
@software{fink2025mosh,
  author = {Fink, Felix and Eyembe, Alfaxad},
  title = {MOSH: Modelling Self-Propelled Humans},
  year = {2025},
  url = {https://alfaxad.com/mosh.html},
  note = {Agent-based simulation of crowd dynamics at heavy metal concerts}
}
```

**Original MASHer Model (2013)**:

```bibtex
@article{silverberg2013collective,
  title={Collective Motion of Moshers at Heavy Metal Concerts},
  author={Silverberg, Jesse L and Bierbaum, Matthew and Sethna, James P and Cohen, Itai},
  journal={Physical Review Letters},
  year={2013},
  note={arXiv:1302.1886v1 [physics.soc-ph]}
}
```

---

## Acknowledgments

This work builds directly on the pioneering research of:

* **Jesse L. Silverberg** (Northwestern University)
* **Matthew Bierbaum** (Cornell University)
* **James P. Sethna** (Cornell University)
* **Itai Cohen** (Cornell University)

We are grateful for their research that made this extension possible.

**Original MASHer simulation**: [mattbierbaum.github.io/moshpits.js](http://mattbierbaum.github.io/moshpits.js)

Special thanks to the heavy metal community for providing the fascinating real-world phenomena that inspire this research.
