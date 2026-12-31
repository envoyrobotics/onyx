# Fleet Manager

**Status: in preparation.** The code isn't here yet.

The Envoy Fleet Manager is a web app for running mobile robots that use ROS 2 and Nav2. You edit the map, send a robot on a trip and see where each one is.

The first release will be an early version. This page will then explain what works, how to install it and how to try it with a simulated robot.

## Planned layout

| Folder | What goes in it |
|---|---|
| `core/` | Routes, traffic and trip planning |
| `server/` | The server that robots and browsers connect to |
| `frontend/` | The web app |
| `robot/` | The ROS 2 agent that runs on each robot |
| `tools/` | Helper programs, including simulated robots |
| `deploy/` | Install files and example settings |
| `docs/` | Guides |

## Safety

This is not a safety system. A robot's own scanners and emergency stop must always do that job.
