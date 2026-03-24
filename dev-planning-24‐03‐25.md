
# Dimos Nav Jeff/Bona
https://github.com/dimensionalOS/dimos/issues/1651

## Clearing
Real-time 3D Reconstruction at Scale using Voxel Hashing

https://graphics.stanford.edu/~niessner/papers/2013/4hashing/niessner2013hashing.pdf

### how do we loop close on this?
This offers a global map, loop closure 

## Loop closure?

## Data structure
### idk, paper above does this

## Store/Load - Global map coordinate anchor
### idk yet

# ROS Docker Nav (priority, let's merge this first)
## Stash + Mustafa check if it works the way it works without docker and we merge if ok

## Docker PR
let's get it ready for review

# Core
## process per module? what's the mem footprint

# Agents

## What works?
- Mostly CLI start/stop blueprints

- TODO Sequential
  decorators maybe something?
  
- TODO Streaming?
  tool msg streaming?
  
## Humancli IS MCP
- interface to MCP client which is a dumb internal agent loop if poeple don't want to use openclaw/claude 

## Delete non MCP agent (agent3 :D)

## PY api - explain why
- REPL
- memory2

### we are cheating with security demo

## TODO list of example tasks for a robot

### tell an agent to walk around a car in a circle and take photos of it

### security demo without a security module

### security demo without a patrol module!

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

### halting problem etc
agent will write horrible things, none of them should crash dimos

# Control
## Trajectory controller
- with dimos obstacle avoidance
- without - let go2 go fast when it can

# Manipulation
- humanoid
- sim

# DDS (go2/g1) always with backpack
- high level
- low level ctrl for policies
- TODO sup with the internal lidar?

# Hardware
## BACKPACK
- need to decide on jetson
- TODO Ivan link your seedstudio industrial
- TODO Mustafa adopt for jetson
end of week roughly

## Charging

# Community
