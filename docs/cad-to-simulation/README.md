# From CAD to simulation

**How to rig a robot in Onshape and drive it in NVIDIA Isaac Sim**

A CAD model knows what a robot looks like. A simulator also needs to know how it moves, how heavy it is and what drives it. Adding that information is called **rigging**. This guide takes you from an assembly to a robot that drives, using our own mobile base as the example.

[Download this guide as a PDF](CAD-to-simulation-guide.pdf)

**You need**

- An Onshape account and a robot assembly you can edit
- **SimReady Publisher**, a free app by PTC, the company behind Onshape
- A computer that can run NVIDIA Isaac Sim

> [!NOTE]
> SimReady Publisher is an early Onshape Labs tool and changes often. The limits listed here come from its September 2026 documentation. Check the current version before you plan around them.

## 1. How it works

![The loop: rig in Onshape, export, simulate, learn, then change the CAD and export again](images/01-loop.svg)

The CAD model stays the original. You never repair the exported robot by hand if the fix belongs in the design. You change the CAD and export again.

| Word | What it means here |
|---|---|
| **Rigid body** | A part, or group of parts, that moves as one piece |
| **Mate** | How two parts connect in Onshape |
| **Joint** | The same connection in the simulator, with physics |
| **Drive** | The simulated motor on a joint |
| **Collider** | The simple shape the simulator uses to work out contact |
| **Articulation** | All the bodies and joints of one robot, solved together |
| **OpenUSD** | The file format that carries the robot into Isaac Sim |

## 2. Draw the joints first

Do this on paper before you touch the CAD. Start with the main body, then draw a line to everything that moves against it. Write the type of movement on each line.

![Joint tree of the Envoy base: chassis, two driven wheels, four castors with two joints each, and fixed sensors](images/02-joint-tree.svg)

For each line, ask three questions:

1. **Does it turn, slide or stay fixed?**
2. **Does a motor move it, or does it move freely?**
3. **Where does it have to stop?**

If you can't answer one, find out now. It is much harder to spot once the robot is falling over in a simulation.

## 3. Prepare the assembly

### Use mates that export

| Movement | Onshape mate | In the simulator |
|---|---|---|
| Turns: wheels, arm joints, hinges | **Revolute** | Rotating joint |
| Slides: lifts, linear actuators | **Slider** | Sliding joint |
| Doesn't move: brackets, sensors | **Fastened** | Fixed joint, no movement |

Other mates, including cylindrical, planar, ball and pin slot, are not supported yet. You can often build the same movement from two simple joints. A castor is the most common case:

![A castor needs two revolute mates: a vertical swivel axis and a horizontal roll axis](images/03-castor.svg)

For a tube that both slides and turns, use a slider and a revolute on the same axis, with a small part between them.

### Keep the structure simple

- **Put every moving part at the top level.** Subassemblies are not supported yet.
- **Keep moving parts separate.** If a wheel and the chassis are one part, the wheel can't turn.
- **Place repeated parts one by one.** Patterns, mirrors, groups and gear relations are not supported yet.
- **Set limits on the mate** wherever the real robot has a hard stop.
- **Remove leftovers.** Delete suppressed parts and any mates that point to them.
- **Use clear names.** `left_wheel_joint` helps the next person. `Revolute 14` doesn't.

> [!TIP]
> Drag each joint by hand in Onshape before you go on. If it moves the wrong way there, it will move the wrong way in the simulator.

### Starting from other CAD?

A STEP file carries shapes, but not mates. Import it into Onshape, then add the mates and materials again. If you already have a URDF, Isaac Sim can import that directly, so you may not need this route.

## 4. Get the weight right

Wrong mass is a common reason for a robot that tips, slides or shakes. Give every part a material or a measured mass, then compare the total with a real scale.

Bought parts need extra care. A battery or motor modelled as a solid block of steel can be several times too heavy, so enter the mass from its datasheet.

**Example: our base**

| Check | Value |
|---|---|
| Real weight, with battery | 45 kg |
| Outside size | 0.655 × 0.555 × 0.265 m |
| Rough turning inertia, as a solid box: `m × (L² + W²) ÷ 12` | 2.8 kg·m² |

The box formula is only a sense check. If the simulator shows 0.03 or 300, look for a unit mistake.

## 5. Add the robot data

**Set up once:** turn on Onshape Labs in your account preferences, then add SimReady Publisher from the Onshape App Store. Its button appears on the right side of an assembly.

Open it and work through the tables:

1. **Joints.** Every supported mate is listed. The name and limits come from the mate. Mark the motor joints as driven, then set stiffness, damping, maximum force and maximum speed.
2. **Rest position.** Leave this on *None*. The robot then starts with every mate at zero, so make zero a sensible pose.
3. **Fixed instances.** Use *Fasten to ground* only for robots that are bolted down. **Never use it on the chassis of a mobile robot**, or it won't drive.
4. **Save.** The data is stored in the assembly's Description, so it follows your Onshape versions and branches. Don't clear that field.

### Which drive values to use

| Joint | Stiffness | Damping | Driven? |
|---|---|---|---|
| Wheel, controlled by speed | 0 | High | Yes |
| Arm or lift, controlled by position | High | Zero or low | Yes |
| Castor swivel and roll | 0 | 0 or very low | No |

There is no single correct number. Start here, then tune until the simulated joint behaves like the real one. Take the force and speed limits from the motor's datasheet, after the gearbox.

**Example: our drive wheels**

| Value | How we get it | Result |
|---|---|---|
| Wheel radius | 165 mm ÷ 2 | 0.0825 m |
| Wheel speed at 0.8 m/s | 0.8 ÷ 0.0825 | 9.7 rad/s |
| The same in degrees | 9.7 × 57.3 | 556 °/s |
| Torque limit, each wheel | From the datasheet | 22 N·m rated, 60 N·m peak |

> [!WARNING]
> Watch the units. In Isaac Sim, joint properties show **degrees**, but the articulation controllers use **radians**. Mixing them up makes a wheel about 57 times too fast or too slow.

## 6. Export

1. **Create a version** in Onshape, so you can always return to exactly what you exported.
2. Open SimReady Publisher and choose **New Export**.
3. Choose the **USD** format and the right configuration.
4. **Read the audit** in the export window. Fix every error, and check warnings about missing force or speed limits.
5. Export and unzip the file.

You should have:

```text
robot.usda      the robot: bodies, joints and drives
meshes/         the shapes, as glTF files
robot.json      data from Onshape
```

**Before you share it:** hidden parts are exported too, so delete anything private. Leave out `robot.json` as well, because `robot.usda` doesn't need it. In our export it held the IDs of our Onshape document. Each mesh file also had a `documentId`, which we blanked.

### What our first export taught us

The joints came out right: two drive wheels and four castors, 10 moving joints in total. Three other things were wrong:

| What we found | Why it matters | Fix |
|---|---|---|
| It weighed 60 kg. The real robot weighs 45 kg. | It would speed up, stop and tip differently | Correct the part masses in Onshape |
| Both drive wheels had zero damping and zero force | The motors couldn't turn the wheels | Fill in the Joints table |
| 11 fixed joints were each marked as an articulation root | One robot should have one root | Keep one in Isaac Sim |

None of this shows in the CAD picture, so check the numbers every time. You can open [this export](../../simulation/README.md) and see for yourself.

## 7. Make it drive in Isaac Sim

Put the exported files in their own folder, separate from your scenes. Then drag `robot.usda` from the Content panel into the Stage panel.

### Check these before you press play

- **Colliders.** PTC says colliders are part of the export, but look at what arrived. Turn on **Show By Type > Physics > Colliders** in the viewport's eye menu.
- **Wheels.** Our export used the detailed wheel mesh. Use a **cylinder** as the wheel's collider. A mesh can make the robot bump along a flat floor.
- **Body.** Use a convex hull for simple shapes, and convex decomposition where a hull would fill a gap that matters.
- **Overlaps.** Colliders that start inside each other can throw the robot apart.
- **Articulation root.** There should be one. For a mobile robot, put it on the robot's top-level prim or its chassis.
- **Floor.** Add a ground plane, and start the robot just above it.

### Test one thing at a time

| Test | What should happen |
|---|---|
| **1. Let it settle** | It drops slightly, then stays still |
| **2. Turn one wheel slowly** | Only that wheel turns, in the right direction |
| **3. Drive straight** | One wheel turn moves our base about 0.52 m (`π × 0.165`) |
| **4. Turn on the spot** | Wheels turn opposite ways, and the castors follow |
| **5. Stop from full speed** | It stops without tipping or bouncing |

Compare the last three with the real robot when you can. A simulation is only useful once you know how far it is from reality.

## 8. Change the design without starting again

![Two layers: the exported robot file underneath, and your own scene file on top](images/04-layers.svg)

Your scene links to the robot file instead of copying it. When the design changes:

1. Edit the CAD, create a new version and export again.
2. Replace the old files in the **same folder**.
3. When Isaac Sim says the files have changed, press **Fetch**.
4. Run the five tests again.

Make your own changes in the scene, not inside `robot.usda`. The next export overwrites that file.

## 9. When something goes wrong

| What you see | Look at this first |
|---|---|
| Robot arrives as one solid lump | Moving parts merged, or inside a subassembly |
| A joint is missing | Unsupported mate, or the joint is not enabled |
| Robot flies apart | Colliders overlapping |
| Robot falls through the floor | No collider on the robot or the floor |
| Wheels turn, but it doesn't move | Chassis fastened to ground, wheels not touching the floor, or too little friction |
| It bumps along a flat floor | Wheel collider is a rough mesh, not a cylinder |
| It curves when it should go straight | Wheel sizes, joint directions, or a stuck castor |
| Wheels far too fast or slow | Degrees and radians mixed up |
| Joints shake | Stiffness too high, damping too low, or very light parts holding heavy ones |
| Your edits vanished after an update | They were made inside the exported file |

## 10. Checklist

**In Onshape**

- [ ] Every moving part is separate and at the top level
- [ ] Only revolute, slider and fastened mates are used
- [ ] Each castor has two revolute mates
- [ ] Limits are set where the real robot stops
- [ ] Every part has a mass, and the total matches the real robot
- [ ] Motor joints are driven, with force and speed limits
- [ ] A mobile chassis is not fastened to ground
- [ ] The audit has no errors, and a version is saved

**In Isaac Sim**

- [ ] Wheels use cylinder colliders, and no colliders overlap
- [ ] There is one articulation root
- [ ] All five tests pass
- [ ] Your changes are saved in the scene, not in the robot file

## Help us improve this guide

Found a mistake, or a better way? Open an issue in this repository, or email [contact@envoyai.tech](mailto:contact@envoyai.tech). Please include your Isaac Sim version and a screenshot.

## Sources and notes

- PTC: SimReady Publisher documentation, September 2026
- PTC: [From the Onshape Labs, the SimReady Publisher](https://www.onshape.com/en/blog/nvidia-omniverse-publisher-onshape-labs-robotics-development), July 2026
- NVIDIA: [Articulate a Basic Robot](https://docs.isaacsim.omniverse.nvidia.com/latest/robot_setup_tutorials/tutorial_gui_simple_robot.html)
- NVIDIA: [Rig a Mobile Robot](https://docs.isaacsim.omniverse.nvidia.com/latest/robot_setup_tutorials/rig_mobile_robot.html)

Checked against these sources on 31 December 2026. The example numbers are calculated from our base's specifications. They are not simulation results.

This is an independent guide by Envoy. It is not made or approved by PTC or NVIDIA. Onshape is a trademark of PTC Inc. NVIDIA, Isaac Sim and Omniverse are trademarks of NVIDIA Corporation. Simulation does not replace safety testing on a real robot.
