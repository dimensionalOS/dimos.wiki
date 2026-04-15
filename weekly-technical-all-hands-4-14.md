Jeff: 
- TODO review cycles on native modules & dimos-viewer
- TODO rosnav refactor PR 

Mustafa: 
OUT

Ruthwik
- LAST WEEK: PRd in rerun speed fixes
- TODO: Hear back from rerun team to get gRPC API on FPS drop or some per frame render time 
- Benchmarks? Prev single map sending taking 300ms, now 10ms. Do we have a unit test for this in the repo 
- Trajectory controller? 
- TODO: evaluations for trajectory controller
- TODO: test trajectory controller with unitree SDK with DDS, make sure general across any DDS robot (inspo: https://github.com/ansh1113/dimos-trajectory-controller) 
- OPTIONAL: autoresearch experiment
- TODO: initial spec for VLA training, data collection, and inference modules

Andrew: 
- TODO: Rust bindings, async receiving, rust transport?, std way to send args to rust executable
- Support for larger messages pointcloud etc over Rust
- OPTIONAL: refactor 1 existing module to Rust, maybe mapping module? Add benchmark before and after

Paul: 
- DONE: restarting modules merged, needs review
- DONE: tools streaming, needs review
- TODO: integrate antim labs sim 
- 

Highest Priority team-wide
- Trajectory controller (test on both webrtc and DDS via unitree SDK) 
- Websocket transport