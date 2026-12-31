<p align="center"><img src="assets/banner.svg" alt="Envoy: open robots, built in Bengaluru. A drawing of our mobile base, turning slowly." width="100%"></p>

# Envoy Robotics

We build robots, robotics labs and coursework for people who learn by building. This repository is where we share our own work, so you can simulate it, change it and learn from it.

**[Website](https://envoyai.tech)** · **[LinkedIn](https://www.linkedin.com/company/envoyrobotics/)** · **[Instagram](https://www.instagram.com/envoyrobotics/)** · **[contact@envoyai.tech](mailto:contact@envoyai.tech)**

## What's here

| Folder | What it is | Status |
|---|---|---|
| [`docs/cad-to-simulation/`](docs/cad-to-simulation/) | Guide: rig a robot in Onshape and drive it in NVIDIA Isaac Sim | **Ready** |
| [`simulation/`](simulation/) | Our mobile base as an OpenUSD robot for Isaac Sim | Early preview |
| [`fleet-manager/`](fleet-manager/) | Web app for sending robots on trips and watching what they do | In preparation |

**New here?** Start with [From CAD to simulation](docs/cad-to-simulation/README.md), or [download the PDF](docs/cad-to-simulation/CAD-to-simulation-guide.pdf).

Watch this repository (**Watch → Custom → Releases**) to hear when files are added.

## The mobile base

An indoor robot base that drives itself. It carries different tops: ONYX, our lab assistant, is the first.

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
