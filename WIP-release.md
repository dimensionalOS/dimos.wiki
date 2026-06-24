<div align="center"><img width="1000" alt="banner_bordered_trimmed" src="https://github.com/user-attachments/assets/64f13b39-da06-4f58-add0-cfc44f04db4e" /></div>

<div align="center">The Agentive Operating System for Physical Space</div>

<div align="center"><a href="https://discord.gg/dimos">https://discord.gg/dimos</a></div>

## Highlights

160 commits, 17 contributors, 969 files changed.

A new CMU-style navigation stack (`cmu_nav`) replaces the old ROS rosnav: terrain-aware planners, native C++ pose-graph loop closure, and nav blueprints for the G1, the i2rt FlowBase, and the new Alfred base. Mapping gains a Rust voxel ray-tracing mapper with per-voxel normals, relocalization against prebuilt maps, and a 3D multi-level-surface planner. FAST-LIO and the new Point-LIO can record and replay Livox pcaps offline. The G1 gets a GR00T whole-body walking policy. Manipulation gains a Viser visualizer, Pink IK, and structured skill error codes. Teleoperation goes remote over Cloudflare and streams camera into the Quest headset. Foxglove is gone; Rerun is now the only viewer.

## ⚠️ Breaking Changes

- Foxglove viewer support removed (~15k lines); Rerun is the sole viewer backend. ([#2122](https://github.com/dimensionalOS/dimos/pull/2122))
- `nav_stack` renamed to `cmu_nav` -> update imports and config paths. ([#2558](https://github.com/dimensionalOS/dimos/pull/2558))
- RPyC removed as a transport and dependency. ([#2094](https://github.com/dimensionalOS/dimos/pull/2094))
- Docker modules removed (`DockerModuleConfig`, `WorkerManagerDocker`); GraspGen now runs as a plain Python module and `PickAndPlace.generate_grasps` raises `NotImplementedError` until Docker returns as a `NativeModule`. ([#2224](https://github.com/dimensionalOS/dimos/pull/2224))
- Robot catalogue (`RobotConfig`) removed; hardware metadata now comes from a `_hardware.py` factory. ([#2550](https://github.com/dimensionalOS/dimos/pull/2550))
- Manipulation viz config: `visualization_backend` / `visualization_options` replaced by a single `visualization` block (`none` / `meshcat` / `viser`). ([#2475](https://github.com/dimensionalOS/dimos/pull/2475))

## 🚀 Upgrade

```bash
pip install -U 'dimos[base,unitree,sim]'
```

Perception ships in the `base` extra again ([#2111](https://github.com/dimensionalOS/dimos/pull/2111)), so you no longer opt into it separately. Add `manipulation`, `mapping`, `drone`, `apriltag`, or `unitree-dds` as needed.

## ✨ New Features

### Navigation

The new `cmu_nav` stack is the headline of this release.

- New CMU-style navigation stack (`cmu_nav`, formerly `nav_stack`) replacing ROS rosnav: far/local/simple planners, terrain analysis, path follower, native C++ pose-graph optimization, and a movement manager. ([#1791](https://github.com/dimensionalOS/dimos/pull/1791)) by [@jeff-hykin](https://github.com/jeff-hykin)
- Per-platform nav blueprints: `unitree-g1-nav-simple` raytracing nav for the G1 ([#2327](https://github.com/dimensionalOS/dimos/pull/2327)), the i2rt FlowBase base from WASD teleop to full MID-360 + FastLio2 + click-to-drive ([#2090](https://github.com/dimensionalOS/dimos/pull/2090)), and `alfred-nav` for the new Alfred wheeled base ([#2100](https://github.com/dimensionalOS/dimos/pull/2100)). by [@jeff-hykin](https://github.com/jeff-hykin), [@mustafab0](https://github.com/mustafab0)
- 3D multi-level-surface (MLS) path planner that places nodes on map surfaces and plans over a cached graph, plus a `path-planner-eval` blueprint to score any planner against synthetic and mesh-derived scenarios. ([#2310](https://github.com/dimensionalOS/dimos/pull/2310), [#2302](https://github.com/dimensionalOS/dimos/pull/2302)) by [@aclauer](https://github.com/aclauer)
- `vis_throttle` works out of the box and nav logging is much quieter (FastLIO, PGO, A\*). ([#2108](https://github.com/dimensionalOS/dimos/pull/2108), [#2095](https://github.com/dimensionalOS/dimos/pull/2095)) by [@jeff-hykin](https://github.com/jeff-hykin)

### Mapping, SLAM & relocalization

- Rust voxel ray-tracing mapper that clears stale voxels along rays so global maps handle moving objects (`dimos run mid360-fastlio-ray-trace`); per-voxel normals and a recency gate keep grazing rays from eroding floors, stairs, and slopes. ([#2163](https://github.com/dimensionalOS/dimos/pull/2163), [#2462](https://github.com/dimensionalOS/dimos/pull/2462), [#2275](https://github.com/dimensionalOS/dimos/pull/2275)) by [@aclauer](https://github.com/aclauer)
- Publishes a `local_map` slice of the global map around the robot for downstream nav. ([#2257](https://github.com/dimensionalOS/dimos/pull/2257)) by [@aclauer](https://github.com/aclauer)
- Pose-graph loop closure and global map reconstruction, plus a `dimos map` tool to visualize mem2 maps, run offline loop closure, and export relocalization pointclouds. ([#2242](https://github.com/dimensionalOS/dimos/pull/2242), [#2241](https://github.com/dimensionalOS/dimos/pull/2241), [#2306](https://github.com/dimensionalOS/dimos/pull/2306)) by [@leshy](https://github.com/leshy)
- Go2 relocalization against a prebuilt map: load a saved map, publish `map->world`, and plan on the global costmap. ([#2160](https://github.com/dimensionalOS/dimos/pull/2160)) by [@arkluc](https://github.com/arkluc)
- Point-LIO native module as an alternative to FAST-LIO, plus a Virtual Mid-360 that records and replays Livox pcaps offline; FAST-LIO supports the same pcap record/replay. ([#2486](https://github.com/dimensionalOS/dimos/pull/2486), [#2498](https://github.com/dimensionalOS/dimos/pull/2498)) by [@jeff-hykin](https://github.com/jeff-hykin)
- PyO3 Python bindings and a mem2 transform pipeline for the Rust ray-tracer and 3D planner. ([#2351](https://github.com/dimensionalOS/dimos/pull/2351), [#2368](https://github.com/dimensionalOS/dimos/pull/2368)) by [@aclauer](https://github.com/aclauer)

### Robot support

- A-750 arm: initial support with a `keyboard-teleop-a750` blueprint and gripper bindings. ([#1911](https://github.com/dimensionalOS/dimos/pull/1911)) by [@adob](https://github.com/adob)
- G1 GR00T whole-body walking policy as a first-class coordinator task (`unitree-g1-groot-wbc`); `--simulation` selects 500 Hz hardware vs 50 Hz Mujoco, and Twists on `/g1/cmd_vel` drive it. ([#2300](https://github.com/dimensionalOS/dimos/pull/2300), [#2239](https://github.com/dimensionalOS/dimos/pull/2239)) by [@Nabla7](https://github.com/Nabla7)
- Go2 `move()` now sends calibrated SPORT Move velocities (real m/s and rad/s) instead of raw joystick deflections. ([#2567](https://github.com/dimensionalOS/dimos/pull/2567)) by [@mustafab0](https://github.com/mustafab0)
- Support for current Unitree firmware (G1 >= 1.5.1, Go2 >= 1.1.15) via an optional `aes_128_key`; `connect()` now fails fast with an actionable error instead of hanging. ([#2476](https://github.com/dimensionalOS/dimos/pull/2476)) by [@KrishnaH96](https://github.com/KrishnaH96)

### Manipulation

- Viser visualizer with a MoveIt-style plan/preview/execute UI; the loose viz options collapse into one validated `visualization` config. ([#2475](https://github.com/dimensionalOS/dimos/pull/2475)) by [@TomCC7](https://github.com/TomCC7)
- Pink IK backend (`kinematics_name=pink`) for faster IK, and a visualization protocol routed through `WorldMonitor` with trajectory-timed preview playback. ([#2481](https://github.com/dimensionalOS/dimos/pull/2481), [#2460](https://github.com/dimensionalOS/dimos/pull/2460)) by [@TomCC7](https://github.com/TomCC7)
- Skills return a structured `SkillResult` (success, message, error_code, duration) with domain error enums, exposed to the LLM as JSON for structured retries; all 18 skills migrated. ([#2091](https://github.com/dimensionalOS/dimos/pull/2091)) by [@mustafab0](https://github.com/mustafab0)
- xArm teleop syncs to the robot's real joint state at startup and moves to a default pose on activate/deactivate. ([#2425](https://github.com/dimensionalOS/dimos/pull/2425)) by [@TomCC7](https://github.com/TomCC7)

### Teleoperation

- Hosted teleoperation over WebRTC via a Cloudflare Realtime SFU: a `HostedTeleopModule` (cmd/state datachannels + camera video) that drops into existing blueprints, with recording and latency/jitter/loss stats (`dimos run teleop-hosted-go2 teleop-recorder`). ([#2411](https://github.com/dimensionalOS/dimos/pull/2411)) by [@ruthwikdasyam](https://github.com/ruthwikdasyam)
- Stream a robot or sim camera (MuJoCo, RealSense, Go2) into the Quest VR headset during teleop. ([#2198](https://github.com/dimensionalOS/dimos/pull/2198)) by [@ruthwikdasyam](https://github.com/ruthwikdasyam)

### Perception & fiducials

- AprilTag 3D detector plus a camera-calibration CLI that generates `camera_info.yaml`, with a `desk-marker-tf` blueprint; calibration also works with the Go2 (live topic source, fisheye model). ([#2107](https://github.com/dimensionalOS/dimos/pull/2107), [#2123](https://github.com/dimensionalOS/dimos/pull/2123)) by [@bogwi](https://github.com/bogwi), [@leshy](https://github.com/leshy)
- `dimos apriltag` generates print-ready ArUco/AprilTag PDFs with packing and a size ruler. ([#2037](https://github.com/dimensionalOS/dimos/pull/2037)) by [@leshy](https://github.com/leshy)
- ArUco detections emit standard `vision_msgs/Detection3DArray`, so markers flow through filtering, tracking, spatial memory, TF frames, and Rerun. ([#2278](https://github.com/dimensionalOS/dimos/pull/2278)) by [@bogwi](https://github.com/bogwi)

### memory2 & recording

- MCAP/DDS as a memory2 store, so Go2 DDS recordings query like any mem2 stream and render to `.rrd`. ([#2314](https://github.com/dimensionalOS/dimos/pull/2314)) by [@leshy](https://github.com/leshy)
- Time windowing on `Stream` (`from_time`/`to_time`, `from_timestamp`/`to_timestamp`). ([#2315](https://github.com/dimensionalOS/dimos/pull/2315)) by [@leshy](https://github.com/leshy)
- Recorder overwrite modes (`overwrite`/`backup`/`error`, default `backup`) so re-recording no longer silently clobbers prior runs. ([#2248](https://github.com/dimensionalOS/dimos/pull/2248)) by [@arkluc](https://github.com/arkluc)

### Core, modules & tooling

- Rust module API reworked with proc macros (declare inputs/outputs/setup/teardown as attributes) and a faster runtime; crates renamed to `dimos-module` / `dimos-module-macros`. ([#2080](https://github.com/dimensionalOS/dimos/pull/2080)) by [@aclauer](https://github.com/aclauer)
- `native_config` macro and a `ModuleConfig` validation trait cut native-module config boilerplate; native modules honor real log levels and Rust modules use `tracing` driven by the dimos log level. ([#2503](https://github.com/dimensionalOS/dimos/pull/2503), [#2325](https://github.com/dimensionalOS/dimos/pull/2325), [#2235](https://github.com/dimensionalOS/dimos/pull/2235)) by [@aclauer](https://github.com/aclauer)
- Exclusive capabilities for agent skills: `@skill(uses=[...])` plus a capability registry so the MCP server refuses or briefly waits on conflicting skills (e.g. two movement commands at once). ([#2279](https://github.com/dimensionalOS/dimos/pull/2279)) by [@paul-nechifor](https://github.com/paul-nechifor)
- `dedicated_worker` lets a heavy module claim an exclusive worker instead of sharing one. ([#2185](https://github.com/dimensionalOS/dimos/pull/2185)) by [@paul-nechifor](https://github.com/paul-nechifor)
- `robot_id` in `GlobalConfig` (`--robot-id` / `ROBOT_ID`) so multiple robots can share one API key for hosted teleop. ([#2490](https://github.com/dimensionalOS/dimos/pull/2490)) by [@spomichter](https://github.com/spomichter)
- TF lookups can wait for not-yet-available transforms via `forward_tolerance`. ([#2229](https://github.com/dimensionalOS/dimos/pull/2229)) by [@arkluc](https://github.com/arkluc)
- New lightweight `dimsim` simulator selectable with `--simulation=dimsim`. ([#1735](https://github.com/dimensionalOS/dimos/pull/1735)) by [@paul-nechifor](https://github.com/paul-nechifor)

## 🐛 Bug Fixes

- FAST-LIO Mid-360 scan voxel default lowered to 0.1 m to stop Go2 odometry divergence (notably on stairs). ([#2466](https://github.com/dimensionalOS/dimos/pull/2466)) by [@jeff-hykin](https://github.com/jeff-hykin)
- Global mapper VRAM leak fixed by releasing Open3D's CUDA cache per frame. ([#2031](https://github.com/dimensionalOS/dimos/pull/2031)) by [@leshy](https://github.com/leshy)
- RealSense color-only mode (`enable_depth=False`) no longer crashes; falls back to an identity color TF. ([#2561](https://github.com/dimensionalOS/dimos/pull/2561)) by [@ruthwikdasyam](https://github.com/ruthwikdasyam)
- Native module builds fixed on Linux, and native modules now compile during the build step before replay starts. ([#2459](https://github.com/dimensionalOS/dimos/pull/2459), [#2207](https://github.com/dimensionalOS/dimos/pull/2207)) by [@jeff-hykin](https://github.com/jeff-hykin)
- LCM segfault fixed via a patched `lcm-dimos-fork`; dropped LCM packets now surface as warnings with larger default buffers for high lidar throughput. ([#2343](https://github.com/dimensionalOS/dimos/pull/2343), [#2200](https://github.com/dimensionalOS/dimos/pull/2200)) by [@paul-nechifor](https://github.com/paul-nechifor), [@jeff-hykin](https://github.com/jeff-hykin)
- Packaging: runtime data files (yaml/json/urdf/...) reliably shipped in the wheel, and a wrongly-dropped dependency restored. ([#2104](https://github.com/dimensionalOS/dimos/pull/2104), [#2551](https://github.com/dimensionalOS/dimos/pull/2551)) by [@paul-nechifor](https://github.com/paul-nechifor)
- Perception is back in the `base` install. ([#2111](https://github.com/dimensionalOS/dimos/pull/2111)) by [@paul-nechifor](https://github.com/paul-nechifor)
- `--simulation` flag restored and backwards compatible (bare, or `=mujoco` / `=dimsim`). ([#2103](https://github.com/dimensionalOS/dimos/pull/2103)) by [@paul-nechifor](https://github.com/paul-nechifor)
- RealSense switched to `realsense-extended` with Jetson wheels, fixing RealSense on the G1's Jetson. ([#2322](https://github.com/dimensionalOS/dimos/pull/2322)) by [@jeff-hykin](https://github.com/jeff-hykin)
- Drone agentic blueprint startup fixed (`DroneTrackingModule` / `OsmSkill` accept wiring kwargs). ([#2345](https://github.com/dimensionalOS/dimos/pull/2345)) by [@knikou01](https://github.com/knikou01)
- CUDA-only security demo removed from the Go2 agentic flow that was breaking it everywhere. ([#2251](https://github.com/dimensionalOS/dimos/pull/2251)) by [@spomichter](https://github.com/spomichter)
- Manipulation tears down cleanly when planning init fails; keyboard teleop accepts `LfsPath`/`Path` model paths. ([#2520](https://github.com/dimensionalOS/dimos/pull/2520), [#2186](https://github.com/dimensionalOS/dimos/pull/2186)) by [@TomCC7](https://github.com/TomCC7), [@mustafab0](https://github.com/mustafab0)

## ⚡ Performance

- 3D MLS planner builds its graph artifact in ~200 ms on a 2M-voxel map and plans in ~0.28 ms. ([#2310](https://github.com/dimensionalOS/dimos/pull/2310)) by [@aclauer](https://github.com/aclauer)
- Rust module runtime sped up via separate publish/receive tokio tasks and constant-time routing. ([#2080](https://github.com/dimensionalOS/dimos/pull/2080)) by [@aclauer](https://github.com/aclauer)

## 🔒 Security

- Upgrade vulnerable dependencies flagged by Dependabot. ([#2040](https://github.com/dimensionalOS/dimos/pull/2040)) by [@paul-nechifor](https://github.com/paul-nechifor)
- Enable uv cooldown to avoid immediately-published package versions (supply-chain protection). ([#2115](https://github.com/dimensionalOS/dimos/pull/2115)) by [@Dreamsorcerer](https://github.com/Dreamsorcerer)

## 👥 New Contributors

- [@bogwi](https://github.com/bogwi) made their first contribution in [#1884](https://github.com/dimensionalOS/dimos/pull/1884)
- [@Mgczacki](https://github.com/Mgczacki) made their first contribution in [#2050](https://github.com/dimensionalOS/dimos/pull/2050)
- [@swstica](https://github.com/swstica) made their first contribution in [#2071](https://github.com/dimensionalOS/dimos/pull/2071)
- [@arkluc](https://github.com/arkluc) made their first contribution in [#2145](https://github.com/dimensionalOS/dimos/pull/2145)
- [@adob](https://github.com/adob) made their first contribution in [#1911](https://github.com/dimensionalOS/dimos/pull/1911)
- [@KrishnaH96](https://github.com/KrishnaH96) made their first contribution in [#2224](https://github.com/dimensionalOS/dimos/pull/2224)
- [@knikou01](https://github.com/knikou01) made their first contribution in [#2345](https://github.com/dimensionalOS/dimos/pull/2345)
- [@TomCC7](https://github.com/TomCC7) made their first contribution in [#2425](https://github.com/dimensionalOS/dimos/pull/2425)

**Full Changelog**: https://github.com/dimensionalOS/dimos/compare/v0.0.12...v0.0.13