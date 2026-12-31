<p align="center"><img src="assets/banner.svg" alt="Envoy: open robots, built in Bengaluru. A drawing of our mobile base, turning slowly." width="100%"></p>

# ONYX

ONYX is our modular robot. It starts with a mobile base that drives itself, and different tops can go on it. We're opening it up one part at a time, so you can simulate it, change it and learn from it.

**[Website](https://envoyai.tech)** · **[LinkedIn](https://www.linkedin.com/company/envoyrobotics/)** · **[Instagram](https://www.instagram.com/envoyrobotics/)** · **[contact@envoyai.tech](mailto:contact@envoyai.tech)**

## What's here

| Folder | What it is |
|---|---|
| [`base/`](base/) | The mobile base, ready to open in NVIDIA Isaac Sim |

The top body and head aren't included yet. Watch this repository (**Watch → Custom → Releases**) to hear when parts are added.

## The base

An indoor robot base that drives itself. These are the specifications of the real robot.

| | |
|---|---|
| **Size** | 655 × 555 × 265 mm, with 35 mm ground clearance |
| **Weight** | 45 kg with battery |
| **Payload** | 80 kg on top |
| **Top speed** | 0.8 m/s, and it turns on the spot |
| **Positioning** | ±5 mm (measured) |
| **Runtime** | 8 hours per charge (measured with no payload) |
| **Battery** | 48 V LiFePO₄ |
| **Drive** | Two 500 W servo wheels with brakes, on spring suspension |
| **Sensors** | Two 2D LiDARs merged into a 360° view, a depth camera and an IMU |
| **Computer** | NVIDIA Jetson Orin Nano, 8 GB |
| **Software** | ROS 2, Nav2 and SLAM Toolbox. Runs without the cloud |

## More from Envoy

| Repository | What it is |
|---|---|
| [cad-to-simulation](https://github.com/envoyrobotics/cad-to-simulation) | Guide: rig a robot in Onshape and drive it in NVIDIA Isaac Sim |
| [fleet-manager](https://github.com/envoyrobotics/fleet-manager) | Web app for running mobile robots. In preparation |

## Safety

The files here are for simulation, learning and research. They are not a certified safety system. If you run any of this on a real robot, keep an emergency stop within reach and do your own risk assessment first.

## Get involved

- **Found a problem?** [Open an issue](../../issues/new/choose).
- **Want to contribute?** Read [CONTRIBUTING.md](CONTRIBUTING.md).
- **Found a security problem?** Please don't open an issue. Follow [SECURITY.md](SECURITY.md).
- **Want a robot, a lab or coursework for your organisation?** Write to [contact@envoyai.tech](mailto:contact@envoyai.tech).

## Licence

[Apache License 2.0](LICENSE), unless a folder or file says otherwise. The licence doesn't cover the Envoy name or logo.

NVIDIA and Jetson are trademarks of NVIDIA Corporation. Other names belong to their owners.
