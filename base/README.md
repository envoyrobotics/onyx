# ONYX base

The mobile base of ONYX as an OpenUSD robot for NVIDIA Isaac Sim, exported from Onshape on 4 December 2026. We haven't published Isaac Sim test results for it yet.

## Files

| File | What it is |
|---|---|
| [`isaac-sim/robot.usda`](isaac-sim/robot.usda) | The robot: 22 parts, 10 moving joints, weights and colliders |
| [`isaac-sim/meshes/`](isaac-sim/meshes/) | One glTF shape for each part |

Keep `robot.usda` and `meshes/` together. The robot file looks for the shapes by name.

## Open it in Isaac Sim

1. Download this repository.
2. In Isaac Sim, find `base/isaac-sim` in the Content panel.
3. Drag `robot.usda` into the Stage panel.
4. Add a ground plane, then set the values below before you press play.

## Set these before you drive

The export holds the shape and joints. You choose the motor and contact settings for your own simulation:

| Setting | In the file | What to do |
|---|---|---|
| **Drive motors** | Damping and force are zero | Set both on `left_drive` and `right_drive`, or the wheels won't turn |
| **Articulation root** | Marked on 11 fixed joints | Keep one, on the robot or its chassis |
| **Wheel colliders** | Detailed mesh | Use cylinders for smoother driving |
| **Total weight** | 59.8 kg | The spec sheet says 45 kg. Set the weight you want to simulate |
| **Drive wheel size** | 150 mm across | The spec sheet says 165 mm. Use 150 mm when you work out speeds for this model |

Our guide [From CAD to simulation](https://github.com/envoyrobotics/cad-to-simulation) explains each setting.

## Parts

| Part | How many | Weight each, in this file |
|---|---|---|
| Chassis | 1 | 35.05 kg |
| Battery, 48 V | 1 | 12.08 kg |
| Drive motor | 2 | 4.00 kg |
| Drive wheel | 2 | 2.00 kg |
| Castor, made of 4 parts | 4 | 0.17 kg |

## Joints

| Joint | How many | Movement |
|---|---|---|
| `left_drive`, `right_drive` | 2 | Drive wheels |
| `castor_1` to `castor_4` | 4 | Castor swivels |
| `castor_1_drive` to `castor_4_drive` | 4 | Castor wheels roll. They have no motor, despite the name. |

The other 11 joints are fixed.

This model is for simulation and learning. It is not a manufacturing drawing.
