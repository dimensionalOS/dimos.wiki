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
- DONE: restarting modules merged
- DONE: tools streaming, needs review
- TODO: integrate antim labs sim 
- TODO: python API review (https://github.com/dimensionalOS/dimos/blob/paul/feat/porcelain-api-with-connect/docs/usage/python-api.md)
- for python api think about transport topic echo -- pulling hot frame async, or a blocking topic listen for N seconds, or for N messages



Highest Priority team-wide
- Trajectory controller (test on both webrtc and DDS via unitree SDK) 
- Python API 
- New dimOS native nav stack
- Websocket transport to get ready for hosted services 
- Rust bindings for low-level onboard real time modules 
   - what interface do we assume we have from OEM? if we have rclpy / DDS serialization, then just rust bindings should work
   - want a minimal dimOS install (target hardware is RK3588 running linux) where i can run a single module
   - good example is rust mapper running onboard, rest running offboard
   - or we have rust downsampler that republishes pointclouds to websocket to ec2 server for hosted memory
- agibot x2 integration 2 week target using ROSTransport, no nav yet 
- Orbslam stereo nav stack