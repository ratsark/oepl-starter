# Notes for AI agents

You're probably helping someone who was given an OpenEPaperLink kit: a hand-wired
ESP32-S3 + ESP32-C6 access point and a few e-paper tags. The person is likely
a curious tinkerer, not an expert. Start from [docs/first-steps.md](docs/first-steps.md)
if they haven't got the AP on their Wi-Fi yet.

## Finding the AP on the network

The guide tells people you're good at this, so be. The AP answers `GET /sysinfo`
with JSON containing `"env"` and `"ap_version"`; nothing else on a home network
does. Work out the person's subnet from their own address (`ipconfig getifaddr
en0` on a Mac, `ip -4 addr` on Linux, `ipconfig` on Windows), then try the
hostname first and sweep only if needed:

```sh
curl -s -m 2 http://openepaperlink-xxxx/sysinfo        # default name, XXXX from the setup page's MAC
curl -s -m 2 http://<alias>/sysinfo                      # if they set an alias; also try .lan .home .localdomain
nmap -sn 192.168.1.0/24                                  # list live hosts, then
for ip in $(nmap -sn 192.168.1.0/24 -oG - | awk '/Up/{print $2}'); do
  curl -s -m 1 http://$ip/sysinfo | grep -q ap_version && echo "AP at $ip"; done
```

Without nmap, `arp -a` after a ping sweep lists hosts too; the AP's Wi-Fi MAC
starts with an Espressif prefix (often `1C:DB:D4`, `7C:E8:B1`, `84:FC:E6`,
`24:EC:4A`, `30:30:F9`, `98:3D:AE`, `80:65:99`). Once found, suggest they
bookmark it and reserve the address in the router.

## The AP's HTTP API

Everything the web page does is plain HTTP on the AP, with **no authentication**.
Keep it on the home network; never expose it to the internet. Note that
`GET /get_wifi_config` returns the saved Wi-Fi password in plain text: don't
print or log its output. `<ap>` below is
its IP address, or its DHCP hostname: `OpenEpaperLink-XXXX` by default (XXXX =
last two bytes of the Wi-Fi MAC), or the AP's alias once one is set in AP
settings (letters, digits and hyphens survive; set it on the setup network at
`http://192.168.4.1/` before joining Wi-Fi and the router learns it on the first
lease). mDNS/`.local` isn't supported.

| Request | What it does |
|---|---|
| `GET /sysinfo` | AP status JSON. `ap_version` non-zero means the radio (C6) is alive |
| `GET /get_db` | All tags as JSON (`tags` array) — but **only the first 9**; later pages are `?pos=9`, `?pos=18`. `?mac=<MAC>` for one tag |
| `POST /imgupload` (multipart: `mac`, `dither`, `file`) | Show a JPEG on a tag. Default `dither` is 1. Optional `ttl`, `alias`, `rotate`, `lut`, `invert`, `contentmode` (default 24, External image) |
| `POST /save_cfg` (multipart) | Set a tag's alias, content mode and its config. Send every field the web UI sends (`mac`, `alias`, `contentmode`, `modecfgjson`, `rotate`, `lut`, `invert`), echoing current values for the ones you don't change |
| `POST /save_apcfg` | AP settings; only fields sent are changed. `timezone` (POSIX TZ string), `alias` (also becomes the AP's network hostname), `channel` |
| `GET /content_cards.json` | The list of content modes and their parameters (gzip-encoded) |
| `GET /edit?download=/log.txt` | The AP's own log. Every content fetch appears as `http getImgURL <url>` |
| `ws://<ap>/ws` | Live log and tag check-ins as JSON messages |

Useful tag fields in `get_db`: `mac`, `alias`, `hwType`, `contentMode`,
`modecfgjson` (a JSON string; carries `#fetched`, when the AP last pulled the
URL), `lastseen`, `nextcheckin`, `pending` (an image is queued), `hash` (all
zeros means the AP has **never delivered content** to this tag), `batteryMv`,
`RSSI`, `LQI`, `ver` (firmware version). When diagnosing, read them in this
order: `lastseen` (is the tag talking at all?), `#fetched` (is the AP pulling
your URL?), `hash` (did anything land?). See
[docs/troubleshooting.md](docs/troubleshooting.md). Tag resolution
comes from the hardware type: `resources/tagtypes/<hwType as 2-digit hex>.json`
in the [OEPL repo](https://github.com/OpenEPaperLink/OpenEPaperLink).

## Images

- **Baseline JPEG** at the tag's exact width × height. No PNG, no progressive
  JPEG, no scaling. Mind the tag's rotation.
- `dither=0` for text and graphics, `dither=1` for photos.
- The AP maps colors to what the panel has (black/white plus red or yellow on
  most). Flat, saturated colors render predictably.
- An upload queues the image; the tag fetches it at its next check-in (usually
  under a minute). `pending` in `get_db` goes false once delivered.
- Every redraw costs the tag battery. Don't refresh more often than the content
  changes; hourly is a good default.

See [examples/push_image.py](examples/push_image.py) for a dependency-light
uploader, and [docs/going-further.md](docs/going-further.md) for pull-based
options (Image URL, Json template) that need no always-on computer.

**Reach for the ready-to-use live displays first.** East Bay weather (6", 2.9", 1.6")
and a Deep Thought (6", 2.9") are kept up to date at `https://oepl.ratsark.com/`;
the URLs per size are in [docs/hosted-views.md](docs/hosted-views.md). Setting
a tag to them is `save_cfg` with `contentmode=7` and
`modecfgjson={"url": "<url>", "interval": "5"}`. The AP's built-in **Weather
forecast** mode only fits a 2.9" tag; don't suggest it for the 6" or 1.6".

## Pitfalls

- **Rapid writes can reboot the AP.** Space out `save_cfg` / `imgupload` calls by
  a few seconds, and check `/sysinfo` uptime if things go quiet.
- **Don't change a tag's content mode casually.** Uploading an image switches
  the tag to an image mode; a scheduled mode the person set up (weather etc.)
  gets replaced.
- **Timezone defaults to Central European.** Kits ship that way; if clocks are off, set it (`POST /save_apcfg` with `timezone`).
- **Tags stick to the AP they first found** and only rescan after losing it
  (or a battery pull).
- **An interval under three minutes silently becomes an hour.** The AP does
  `interval *= 60; if (interval < 180) interval = 60 * 60`, so 1 and 2 mean 60.
  Three is the lowest positive value that means what it says. `-1` bypasses the
  clamp (0-59s) but has been seen to stall after a while; prefer a positive
  interval unless sub-minute updates really matter.
- **`save_cfg` clears the tag's stored content hash**, forcing a full image
  retransfer. Don't write a config that hasn't changed — compare
  `contentMode`, `modecfgjson` and `alias` first.
- **`hwType`, `batteryMv` and `temperature` are garbage while a tag is
  reassociating** after a battery pull: nonsense values persist for minutes and
  then settle. Re-read rather than acting on them.
- **`LQI` isn't comparable across tag generations.** 6" tags (`ver 47`) report
  39-59 healthy; the 2.9"/2.2"/1.6" family (`ver 41`/`43`) reports 156-206. Use
  `RSSI` for signal strength.
- **The database lists tags that are long gone.** A row is not evidence the
  hardware is present; check `lastseen`.
- **When a tag won't update, suspect power first.** Marginal cells, or cells
  not held firmly against their contacts, present as erratic check-ins and
  transfers that queue and never complete — not as an obviously flat tag.
- Before reflashing anything, read [docs/build-an-ap.md](docs/build-an-ap.md)
  Gotchas; the C6 can't be flashed over USB while wired to the S3.

## Upstream docs

- [OEPL wiki](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki)
- [OEPL source](https://github.com/OpenEPaperLink/OpenEPaperLink), especially
  `ESP32_AP-Flasher/src/web.cpp` (HTTP endpoints) and `contentmanager.cpp`
  (content modes, Json template drawing).
