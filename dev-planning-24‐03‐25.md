# DimOS Nav — Jeff/Bona

Issue: https://github.com/dimensionalOS/dimos/issues/1651

- **Clearing** — Real-time 3D Reconstruction at Scale using Voxel Hashing
  - Paper: https://graphics.stanford.edu/~niessner/papers/2013/4hashing/niessner2013hashing.pdf
  - Offers a global map + loop closure
  - How do we loop close on this? TBD
- **Loop closure** — TBD
- **Data structure** — paper above covers this
- **Store/Load — Global map coordinate anchor** — TBD

---

# ROS Docker Nav (priority — merge first)

- Stash + Mustafa: check if it works the same way without docker, merge if OK
- Docker PR: get it ready for review

---

# Core

- Process per module? What's the memory footprint?

---

# Agents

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

# Control

- **Trajectory controller**
  - With dimos obstacle avoidance
  - Without — let Go2 go fast when it can

---

# Manipulation

- Humanoid
- Sim

---

# DDS (Go2/G1) — always with backpack

- High level
- Low level ctrl for policies
- TODO: what's up with the internal lidar?

---

# Hardware

**Backpack:**
- Need to decide on Jetson
- TODO Ivan: link your Seeed Studio industrial
- TODO Mustafa: adopt for Jetson
- End of week roughly

**Charging:** TBD

---

# Community Outreach
