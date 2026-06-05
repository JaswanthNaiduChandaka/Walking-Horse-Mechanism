# Bio-Inspired Multi-Link Kinematic Walking Horse Mechanism

A bio-inspired mechanical walking horse designed and fabricated as part of ME224 - Kinematics of Machinery. The system replicates realistic horse locomotion using interconnected kinematic mechanisms driven by a single rotational input.

---

## How It Works

```
Single Rotational Input (Motor / Manual Shaft)
        ↓
Belt Drive Mechanism
        ↓
Central Pulley — Primary Motion Distributor
        ↓
Two Symmetric Wheel Pairs (Crank Elements)
        ↓
Connecting Rods — Rotary to Oscillatory Motion
        ↓                        ↓
Theo Jansen Linkage         Head, Neck, Tail Actuation
(Walking Leg Gait)          (Up-down Oscillation)
        ↓
Coordinated Bio-Inspired Locomotion
```

---

## Mechanisms Used

1. **Belt Drive** — transmits rotational input from motor shaft to central pulley
2. **Crank-Slider Mechanism** — offset wheel connections convert rotation into oscillatory motion
3. **Theo Jansen Linkage** — multi-link leg mechanism generates stable foot trajectory mimicking natural walking gait
4. **Crank-Slider Subsystems** — drive synchronized head, neck, and tail articulation

---

## Key Design Decisions

- Single input drives all four legs, head, neck, and tail simultaneously through coupled kinematic chains
- Front and rear leg pairs are phase-offset to produce a stable alternating gait
- Theo Jansen proportions are used for the leg linkages to ensure smooth ground clearance
- DC geared motor with speed controller allows variable locomotion speed

---

## Electronics

| Component | Purpose |
|---|---|
| DC Geared Motor | Primary actuation source |
| Speed Controller | Regulate RPM and locomotion speed |
| Power Supply Unit | Stable power delivery |
| Switching Arrangement | On/off control |

---

## Fabrication

- All components designed in **Fusion 360** and fabricated via **3D printing (Bambu Lab)**
- Structural frame and linkage parts printed separately for modular assembly
- Iterative post-processing to achieve proper joint clearances and smooth motion transmission

---

## Project Media

| File | Description |
|---|---|
| `media/stage1_parts.jpg` | All 3D printed parts laid out before assembly |
| `media/stage2_assembly.jpg` | Progressive assembly stages |
| `media/stage3_complete.jpg` | Final integrated prototype |
| `media/animation_cad.mp4` | Fusion 360 CAD animation showing full motion |
| `media/demo_manual.mp4` | Manual actuation demonstration |
| `media/demo_motorized.mp4` | Motorized demonstration with electronics |

---

## Repository Structure

```
KOM-WALKING-HORSE/
    README.md
    media/
        stage1_parts.jpg
        stage2_assembly.jpg
        stage3_complete.jpg
        animation_cad.mp4
        demo_manual.mp4
        demo_motorized.mp4
```


