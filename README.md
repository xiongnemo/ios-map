English | [中文](README.zh.md)

# Map

A vector map for iOS: roads, water, buildings and place names drawn by the GPU at the screen's resolution, sharp at
any zoom, and the map turns with two fingers. It has two renderers, OpenGL ES and Metal, which draw the same map;
Settings switches between them. No MapKit.

It was written for [hakios-alioth](https://github.com/xiongnemo/hakios-alioth) -- iOS 16.5 on the Redmi K40 / POCO F3 /
Xiaomi Mi 11X -- where Apple's Maps shows nothing (its data needs Apple's servers to know the phone). It has been tried
on that port only.

- **Data**: [OpenFreeMap](https://openfreemap.org)'s vector tiles (OpenStreetMap data in the
  [OpenMapTiles](https://openmaptiles.org) schema; no account, no key). Tiles go to zoom 14; closer zooms enlarge them,
  which vectors do without blurring, up to zoom 21.
- **Drawing**: its own Mapbox Vector Tile decoder (`mvt.c`), polygons cut into triangles by a C port of Mapbox's
  earcut (`earcut.c`), lines widened in the vertex shader so they keep their width on screen, 4x multisampling. It
  draws only when something changes.
- **Styles**: light and dark (near black, easy on an OLED), following the system or fixed in Settings.
- **Names**: placed by importance without overlapping, with a halo; street names along their streets. In the
  system's language (`name:zh` on a Chinese system), or local names, Chinese first or English first.
- **Gestures**: drag (with inertia), pinch, rotate with two fingers, double-tap to zoom in, two-finger tap to zoom
  out, long-press for a pin. A compass appears when the map is turned; tap it for north up.
- **Location**: a blue dot with its accuracy circle; the location button cycles not following, following, and
  following with the heading.
- **Search**: [Nominatim](https://nominatim.org), when you press Return; a result moves the map there and drops a pin.
- **Settings**: a Map page in iOS's Settings (`Settings.bundle`) and the gear in the app: renderer, style, name
  language, frame rate on screen.
- The attribution stays in the corner: "© OpenFreeMap © OpenMapTiles © OpenStreetMap".

Bundle ID `com.anzupop.ios.map`, version 2.0; iOS 15.0 or later, iPhone, portrait and landscape. Objective-C and C,
the system's frameworks and zlib; no storyboard, no Swift.

## On the port

Measured on the phone on 2026-11-10 with the self-test below (a dense city centre at zoom 15, 6 tiles, 215,000
triangles):

| Renderer | Frame rate while turning and zooming | Notes |
|---|---|---|
| OpenGL ES 3.0 (Mesa freedreno), 4x MSAA | 62 fps | The port's GL presents in step with the display; drawing a frame takes 0.2 ms |
| Metal, 4x MSAA | 39-40 fps | The port's Metal then ran each draw call at `-commit` and waited for the GPU (about 1 ms each) |

Both draw the same map. Since then the port gives installed apps a Metal device, and its README reports Map at about
60 fps with Metal. When the app gets no Metal device, the Metal choice in Settings is grey and it draws with OpenGL ES.

Self-test: `map://test?renderer=gl|metal|both&at=LAT,LON,ZOOM` (default `both`). For each renderer it goes there,
waits for the tiles on screen, reads a frame back (how much is drawn, how many colours), holds still 4 s, then turns a
quarter and zooms in and out for 3 s and measures the frame rate. Results go to the console, lines starting
`mapcheck: `.

## Install

Download `Map-<version>.ipa` from [Releases](https://github.com/xiongnemo/ios-map/releases). It is not signed by
Apple. On the port:

- the kit's `assemble` already puts the latest release into the package's `apps` folder, which is installed at every
  boot; to add or update it by hand, put the `.ipa` in that folder (the one with `start.bat`);
- or, on the phone, open the **IPA Installer** app and give it the IPA's download link (or open the `.ipa` in Safari
  or Files and share it to IPA Installer).

On the port iOS's data is in RAM by default, so an app installed on the phone is gone after a restart; the `apps`
folder puts it back at every boot. It has not been tried on an iPhone or iPad.

## Data and service terms

- OpenFreeMap: only the tiles on screen are downloaded (at most 6 at a time), nothing is fetched in bulk; the
  User-Agent is `Map/2.0 (iOS; https://github.com/xiongnemo/ios-map)`; the attribution is always shown.
- Nominatim: at most one request a second, only when you press Return.
- The user default `TileURL` points the app at your own vector tile server (OpenMapTiles schema, `{z}`, `{x}`, `{y}`
  replaced). Follow that server's terms and attribution.

## Build

```sh
./build.sh                                                   # macOS with Xcode (what GitHub Actions runs)
CC=xnu-clang SDK=$THEOS/sdks/iPhoneOS16.5.sdk ./build.sh     # a clang that targets iOS and links with ld64, an iPhoneOS SDK
```

The IPA is `build/Map.ipa`; with `ldid` on the PATH it is signed ad hoc (it needs no entitlement). GitHub Actions
builds it on macOS on every push (the IPA is the run's artifact); a tag `v<version>` publishes it on Releases as
`Map-<version>.ipa`. The developer builds it in WSL 1 (Debian) on Windows 10 with hakios-alioth's toolchain
(`xnu-clang` after `source xnu-env.sh`) and Theos' iPhoneOS 16.5 SDK.

`tests/` has two programs for the computer: `mvtdump` prints what a tile holds, `tilepng` draws a tile as a PNG the
way the map cuts it (`cc -O2 -o tilepng tests/tilepng.c tessellate.c style.c mvt.c earcut.c -lm -lz`).

| File | What it is |
|---|---|
| `main.m` | The interface around the map: search, location, compass and settings buttons, scale bar, attribution, self-test |
| `MapView.m` | The map: camera, which tiles go where in a frame, gestures, the blue dot, pins |
| `MapSource.m` | TileJSON, downloads, gzip, cutting tiles into triangles in the background, the cache |
| `MapRendererGL.m` / `MapRendererMetal.m` | The OpenGL ES and Metal renderers (`MapRenderer.h`: what a frame draws) |
| `MapLabels.m` | Names: placement, collisions, the Core Text atlas |
| `mvt.c`, `earcut.c`, `tessellate.c`, `style.c` | Decoding, triangles, vertices, the styles |
| `Settings.bundle/`, `strings/` | The Settings page and the app's text, in English and Simplified Chinese |
| `mkicon.py` | Draws the icon (plain Python) |

## Licence

MIT (`LICENSE`). `earcut.c` is a port of Mapbox's [earcut](https://github.com/mapbox/earcut) 2.2.4, ISC licence (at
the top of the file).

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL), tiles ©
[OpenMapTiles](https://openmaptiles.org), served by [OpenFreeMap](https://openfreemap.org); search by Nominatim.
