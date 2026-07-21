# API Proposal

(caveat: this is what I'm working towards, there could be some differences when I get to implementing everything)

Terms:

- cockpit: the UI part of the frontend
- relay: the deno app which runs hosted (or locally) and serves the cockpit and relays data between robot and UI
- relay bridge: the DimOS module which encodes data from DimOS to be send to/from the relay

## How to start

Normally, nothing happens:

    dimos run unitree-go2

You can start a local relay:

    dimos run run --local-relay unitree-go2

Or connect to a remote one:

    dimos run run --relay http://re.lay unitree-go2

## Cockpit panels/pages

The cockpit contains:

- panels
- layout elements (columns and rows)
- pages (full page panels)

The cockpit is a fully built webapp which can only be configured from the backend. We can't ship local code to a remote site, so the cockpit can only be configured through some config (in the blueprints). (Locally, we may want to allow for custom panels/pages, but in hosted mode we can't allow users to build their own frontend code that we run on our site. We can only allow to to customize the interface from pre-built elements.)

The cockpit and relay are built into the `dimos` package, so running from the package should work as well

## Cockpit layout configuration

Each robot knows what it requires, so the cockpit layout is configured also where the robot is defined: in the blueprints.

That is, if a robot has two cameras, we need to define a cockpit layout which supports two video feeds.

Here's an example of a very simple layout.

```python
from dimos.web.cockpit import Map2D, Row, Col, Stats, Teleop, Video, cockpit

unitree_go2_cockpit = autoconnect(
    unitree_go2,
    cockpit(
        layout=Row(
            Video("color_image", max_hz=15),
            Col(
                Map2D(costmap="global_costmap", pose="odom"),
                Teleop(max_linear=0.8),
                shares=[3, 1],
            ),
            shares=[2, 1],
        ),
        pages=[Stats()],
    ),
)
```

- Row/Col are just layouts.

- Video/Map2D/Teleop are panels.

- Stats is a page (a full page panel accessible through a tab)

- Panels contain implicit channel declarations. Video says it needs to listen to the `/color_image` topic and Map2D says it needs the `/global_costmap` channel and the `/odom` topic.

- Video even contains an implicit transformation: it throttles the images to 15 frames per second.

The above is equivalent to this:

```python
from dimos.web.cockpit import Map2D, Row, Col, Stats, Teleop, Video, cockpit

unitree_go2_cockpit = autoconnect(
    unitree_go2,
    cockpit(
        layout=Row(
            Video("color_image"),
            Col(
                Map2D(costmap="global_costmap", pose="odom"),
                Teleop(max_linear=0.8),
                shares=[3, 1],
            ),
            shares=[2, 1],
        ),
        pages=[Stats()],
        channels=[
            Channel("color_image", encoding="jpeg.v1", max_hz=15),
            Channel("global_costmap", encoding="pointcloud.v1"),
            Channel("odom", encoding="pose.v1"),
        ],
    ),
)
```

Or, to put it another way, simply declaring the need for a topic in any panel adds it to `cockpit.channels` with all-default values. Some panels have shortcuts to control the stream (like `max_hz` example). But obviously, if two panels have conflicts this will error out, and you'll have to declare the channel transformation explicitly in `cockpit.channels`.

To reduce the number of voxels in a 3D voxel map you could do something like this:

```python
cockpit(
    layout=[Voxels3d('global_map', voxel_size=0.2, max_points=50000, max_hz=1)]
)
```

Again, this is the same as:

```python
cockpit(
    layout=[Voxels3d('global_map')],
    channels=[Channel('global_map', encoding="voxels.v1", voxel_size=0.2, max_points=50000, max_hz=1)]
)
```

`encoding=...` represents the encoding method for the messages. These are strings, with versions, because they need to referece the precise decoding used in the frontend. Since the frontend code is fixed, you need to reference pre-registered encodings. That is, you can't add your own encoding, on the fly because there's no way to decode on the frontend.

Each encoding could take addition params. For example "jpeg.v1" can also take `quality=75` (the JPEG quality).

We can have alternative encoders for a format. So `jpeg.pillow.v1` could use Pillow instead of TurboJPEG (just an illustrative example).

We can have a generic `json.v1` encoder which just does `msg.__dict__`. It could also maybe take `omit=['field1', 'field2']` to drop some fields.

All the encodings are in a separate place, not methods on the classes themselves. This should be separate.

## Over the wise

An example of how this looks over the wire. In the protocol we send a 'hello' messages to establish a connection. It would look something like this:

```json
{
  "version": 1,
  "robot": {"id": "go2-lab", "name": "go2-lab", "model": "unitree_go2"},
  "channels": [
    {"id": "color_image", "dir": "rx", "encoding": "jpeg.v1", "delivery": "latest", "maxHz": 14, "params": {"quality": 75}},
    {"id": "odom", "dir": "rx", "encoding": "pose.v1", "delivery": "reliable", "maxHz": 20},
    {"id": "global_costmap", "dir": "rx", "encoding": "costmap.zlib.v1", "delivery": "latest", "maxHz": 5},
    {"id": "cmd_vel", "dir": "tx", "encoding": "twist.v1", "params": {"maxLinear": 0.8, "watchdogMs": 300}}
  ],
  "panels": [
    {"id": "p0", "type": "video", "channels": {"image": "color_image"}},
    {"id": "p1", "type": "map2d", "channels": {"costmap": "global_costmap", "pose": "odom"}},
    {"id": "p2", "type": "teleop", "channels": {"cmd": "cmd_vel"}}
  ],
  "layout": {"row": ["p0", {"col": ["p1", "p2"], "shares": [3, 1]}], "shares": [2, 1]},
  "pages": []
}
```
