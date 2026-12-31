# Simulation

**Status: early preview.** Our mobile base as an OpenUSD robot, exported from Onshape on 4 December 2026. We haven't tested this export in Isaac Sim yet.

## What's inside

| File | What it is |
|---|---|
| [`envoy_base/robot.usda`](envoy_base/robot.usda) | The robot: 22 parts, 10 moving joints, weights and colliders |
| [`envoy_base/meshes/`](envoy_base/meshes/) | One glTF shape for each part |

Keep `robot.usda` and `meshes/` together. The robot file looks for the shapes by name.

## Open it

1. Download this repository.
2. In Isaac Sim, find `simulation/envoy_base` in the Content panel.
3. Drag `robot.usda` into the Stage panel.
4. Add a ground plane, then work through the list below before you press play.

## Parts

| Part | How many | Weight each, in this file |
|---|---|---|
| Chassis | 1 | 35.05 kg |
| Battery, 48 V | 1 | 12.08 kg |
| Drive motor | 2 | 4.00 kg |
| Drive wheel | 2 | 2.00 kg |
| Castor, made of 4 parts | 4 | 0.17 kg |
| **Total** | | **59.8 kg** |

## Joints

| Joint | How many | Movement |
|---|---|---|
| `left_drive`, `right_drive` | 2 | Drive wheels |
| `castor_1` to `castor_4` | 4 | Castor swivels |
| `castor_1_drive` to `castor_4_drive` | 4 | Castor wheels roll. They have no motor, despite the name. |

The other 11 joints are fixed.

## Known problems

| Problem | What to do for now |
|---|---|
| **Too heavy.** The file adds up to 59.8 kg. The real base weighs 45 kg. | Lower the chassis weight to about 20 kg. This is our estimate, not a measurement. |
| **The drive wheels have no power.** Damping and force are both zero. | Set damping and maximum force on `left_drive` and `right_drive`. |
| **11 joints are marked as articulation roots.** A robot should have one. | Keep one, on the robot or its chassis. |
| **The wheels use detailed mesh colliders.** | Replace them with cylinders for smoother driving. |
| **Wheel size.** The wheels here are 150 mm across. Our spec sheet says 165 mm. | We are checking the real wheel. |

We will fix these in the CAD and export again. [From CAD to simulation](../docs/cad-to-simulation/README.md) explains each one.

This model is for simulation and learning. It is not a manufacturing drawing.
