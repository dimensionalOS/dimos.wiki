# Device Naming & Tailscale Onboarding
 
How we name devices, label them, and add them to the tailnet.
 
---
 
## TL;DR — adding a device
 
```bash
# 1. Join tailnet with the right tag
sudo tailscale up --reset --advertise-tags=tag:edge --hostname=orin-nx-0042
```
 
Open the login URL it prints, approve, done. Verify from your laptop with `ssh username@orin-nx-0042`.
 
> Tagging changes device ownership, which forces a reconnect. Expected — reconnect using the new hostname.
 
> **Don't do this over SSH on a device you can't physically reach**, at least not until you've done it once on a device sitting in front of you.
 
---
 
## Naming convention
 
Format: `<class>-<assetID>`
 
Lowercase, hyphens only (underscores aren't DNS-safe), asset ID zero-padded to 4 digits.
 
| Class | Pattern | Example |
|---|---|---|
| Jetson Orin NX | `orin-nx-<id>` | `orin-nx-0042` |
| Jetson Orin Nano | `orin-nano-<id>` | `orin-nano-0043` |
| Jetson Thor | `thor-<id>` | `thor-0044` |
| Asus NUC | `nuc-<id>` | `nuc-0045` |
| Pi-class SBC | `rpi5-<id>` | `rpi5-0046` |
| Unitree Go2 | `go2-<id>` | `go2-0047` |
| Unitree G1 | `g1-<id>` | `g1-0048` |
| Laptop | `lt-<firstname>-<id>` | `lt-mustafa-0049` |
| Robot onboard compute | `<robot>-<id>` | `g1-0048-head` |
 
**Rules:**
 
- **Asset IDs correspond to last 4 digits of the AssetID label on the device.** One counter for all hardware. Never reused.
- **Robot onboard compute inherits the robot's name.** `g1-0048-head` tells you which compute on the robot if multiple pc on a robot are exposed.
- **No site or owner in the hostname.** Devices move and get reassigned;. That info lives in the inventory sheet.
- **No company prefix.** Everything is already in the `dimensional` tailnet.
---
 
## Physical labels
 
Every device gets a label matching its hostname:
 
```
orin-nx-0042
DMSL-0042
```
 
The asset ID stays with the physical unit forever, even if the device is wiped, repurposed, or renamed.
 
---
 
## Tags
 
| Tag | Use for |
|---|---|
| `tag:edge` | Compute you develop or deploy on — Jetsons, NUCs, Pis |
| `tag:robot` | Robots and their onboard compute — Go2, G1 |
| *(no tag)* | Personal laptops |
 
### Why tag at all
 
**Tagged devices don't expire.** A device joined under your personal account has an auth key that expires in ~180 days, after which it silently drops off the tailnet and needs interactive re-auth *at the device*.
 
Tag-owned devices have non-expiring keys. They also survive their setup person leaving the company.
 
**Tagged devices are SSH-able by the team.** Our policy grants all members SSH to any tagged device. That's how shared hardware becomes actually shared.
 
### Laptops stay untagged
 
No ACL rule grants access to untagged personal devices, so nobody can SSH into anyone else's laptop. Leave your laptop as-is.
 
### Adding new tags
 
Before proposing one, ask: **does this change who can access what?**
 
If no, it's metadata — put it in the inventory sheet, not in Tailscale.
 
Tags we'll likely add eventually:
- `tag:infra` — shared services (build server, NAS, subnet router). Tighter ACL because the blast radius is the whole team.
- `tag:prod` — anything at a customer site where a careless command has real consequences.
---
 
## Headless setup (optional)
 
If a device has no monitor or you're scripting a fleet rollout, an auth key skips the browser step:
 
Admin console → Settings → Keys → Generate auth key
- Reusable: **ON**
- Expiry: **90 days**
- Ephemeral: **OFF** (ephemeral devices vanish when offline — wrong for robots)
- Tags: **tag:edge** (or `tag:robot`)
```bash
sudo tailscale up --auth-key=tskey-auth-xxxxx --hostname=orin-nx-0042
```
 
Store keys in the team password manager. Separate keys per tag so a leaked key has bounded blast radius.
 
Any member can generate these as needed — nothing to set up in advance.
 
---
 
## Current policy
 
Defined in Admin Console → Access Controls:
 
```json
"tagOwners": {
    "tag:shared": ["autogroup:admin"],
    "tag:edge":   ["autogroup:member"],
    "tag:robot":  ["autogroup:member"],
},
 
"ssh": [
    {
        "action": "check",
        "src":    ["autogroup:member"],
        "dst":    ["autogroup:self"],
        "users":  ["autogroup:nonroot", "root"],
    },
    {
        "action": "accept",
        "src":    ["autogroup:member"],
        "dst":    ["autogroup:tagged"],
        "users":  ["autogroup:nonroot", "root"],
    },
]
```
 
**Any member can tag devices** — you don't need an admin to onboard hardware.
 
`tag:shared` is legacy. It carried no information (everything fleet-side is shared) and will be removed once existing devices are migrated to `tag:edge` / `tag:robot`.
 
The general access rules currently allow all connections. Tightening that is a separate change, to be announced before it happens.
 
---
 
## Questions
 
Ping Mustafa. If something breaks after a rename, say so immediately — rollback is quick.