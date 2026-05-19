high priority
NAV, TELEOP, PHYSICAL CI

lower priority
vla/manip
stereo nav/mono nav

**all** wednesday
- DONE release dev -> main/master

**FDE**
- meet in the morning, review FDE tagged issues, make sure those are delegated
  https://github.com/dimensionalOS/dimos/issues?q=is%3Aissue%20state%3Aopen%20label%3AFDE

  
**Pim** ACT end of May grabbing boxes off tables
- TODO PR Teleop G1
- TODO PR Pointing (getting ready?)

- DEFER PR Groot policy (ready, sorting comments)

- MEET Sim (next week)

```python
g1.point_to(PoseStamped)
```
- ... sim work (we want to load textured meshes) 

**Kratos**
- MEET ivan 1 on 1
- TODO jeff nav help

**Sam**
- DONE 90% of tests running in GH runner. External PRs can run against these and parellise.
- DONE Linter also running on GH runner.
- DONE Self hosted runner only runs remaining (currently 140) tests which need ROS, LFS or something similar. Only runs on internal PRs.
- DONE deps split (base very light, no torch dep)

- TODO Tightening up security of the workflows.
- TODO CI cleanup (flakey tests)
- TODO @stash give AWS access to runners
- TODO auto deployments on github tags
- TODO github auto tests for external contributors?
  
**Ivan**
- DONE release notes for stash
- DONE agents review - mem2 integration, module writing?
- DONE REVIEW tool streaming
- DONE MEET on drones, multi-body blueprint
- DONE MEET on precision vs speed control spec (multi body)
- DONE review antim labs simulation
- DONE figure out nav project + bona, make a roadmap 6 weeks to POC
- DONE april tags
- TODO mid360 dimos nav (loop closure working, april tag )
- TODO nav
  
**Dan**
- DONE april tag localizer
  
**Jeff**
- DONE merge, nav hoping by end of Tue
- TODO testing & issue fixes
- TODO move out of fastlio plz
- MEET nav
  
**Mustafa**
Do not iterate on controllers, we are designing architecture, not tuning controllers

- TODO SPEED STUFF
  Module that takes path, and live tunable precision,
  follows path at max speed for requested precision
  (given the controller used)

- MEET Ivan


**Someone**
- TODO Parallel/Sequential  
  for trial issue?
  @rpc(thread="body")
  @rpc(thread="body")
  @rpc(thread="sound")

**Mario**
- finetuning local models
- TODO MEET on this
  
**Paul**
- REVIEW Extracting connections to separate modules (testing PR)

- REVIEW Remove rpyc
  
- DONE compose feedback for antim labs with Ivan

- TODO Navigate through unknown areas.

- TODO Agents review - mem2 integration, module writing?
  https://github.com/dimensionalOS/dimos/issues/1970
  
  Probably connection.py needs to reetry connection as it's flakey

- DEFER blueprint multibody
  
**Ruthwik**
- TODO teleop with Stash

**Andrew**
- DONE dtop multiprocess
- DEFER o3d on jetson
- DONE rust module stuff
- DONE voxel raytracing
- TODO voxel raytracing tune
- TODO 3D path planning

**Ezen**
- TODO done guys are vibing demos
- TODO holybro setup
- TODO what's up with comms?

Good for us to have multi body support but idk when (month?)

---

## Control

- **Trajectory controller**
  - Obstacle avoidance
  - Multistory
  - Integration of third party hardware
  - Self charging
  - Is manip supposed to use this?

---

## Core

- Process per module? What's the memory footprint?

---

## Agents

**What works:**
- Mostly CLI start/stop blueprints

**TODOs:**
- Sequential — decorators maybe?
- Streaming — tool msg streaming?

**HumanCLI IS MCP**
- Interface to MCP client — a dumb internal agent loop if people don't want to use OpenClaw/Claude

**Delete non-MCP agent** (agent3 :D)

**PY API — explain why:**
- REPL
- memory2
- We are cheating with security demo

**Example tasks for a robot:**
- Tell an agent to walk around a car in a circle and take photos of it
- Security demo without a security module
- Security demo without a patrol module!

```python
deployed_blueprint = UnitreeGo2Blueprint()

class Module():
    def start()
        robot.detect("person").pipe(robot.cmd_vel)

deployed_blueprint.deploy(Module)

while True:
    deployed_blueprint.camera.detect(PersonDetector)
    deployed_blueprint.follow()
    time.sleep(1)

Memory.navto(car)

while True:
   robot.lidar.freespace()
   # some motion trigonometry
   # print out possible motion
   # agent tells you to execute

# big thing is memory
```

**Halting problem etc** — agent will write horrible things, none of them should crash dimos

---


## Manipulation

- Humanoid
- Sim

---

## DDS (Go2/G1) — always with backpack

- High level
- Low level ctrl for policies
- TODO: what's up with the internal lidar?

---

## Hardware

**Backpack:**
- Need to decide on Jetson
- DONE Ivan: link your Seeed Studio industrial
- TODO Mustafa: adopt for Jetson
- End of week roughly

**Charging:** TBD

---

## Community Comms

Ruthwik
