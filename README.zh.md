[English](README.md) | 中文

# Map

一个 iOS 上的矢量地图：道路、水面、建筑、地名都由 GPU 按屏幕的分辨率现画，任何缩放下都清楚，两根手指可以把地图转起来。
绘制有两套，OpenGL ES 和 Metal，画出来的地图一样，在设置里切换。不用 MapKit。

它是为 [hakios-alioth](https://github.com/xiongnemo/hakios-alioth)（Redmi K40 / POCO F3 / 小米 Mi 11X 上的 iOS 16.5）写的：
苹果的“地图”要苹果的服务器认得这台手机才拿得到数据，在那里什么也显示不出来。目前只在这个移植上试过。

- **数据**：[OpenFreeMap](https://openfreemap.org) 的矢量瓦片（OpenStreetMap 的数据，[OpenMapTiles](https://openmaptiles.org)
  的格式，不要账号、不要 key）。数据最深到 14 级，更近的缩放把 14 级的瓦片放大，矢量放大不会糊，最多到 21 级。
- **绘制**：自己写的 Mapbox Vector Tile 解码（`mvt.c`），多边形用 Mapbox earcut 的 C 移植（`earcut.c`）切成三角形，
  线宽在顶点着色器里按屏幕上的点数推开，缩放时不变，四倍多重采样。只在有变化的时候画。
- **样式**：浅色和深色（深色接近黑，OLED 上不刺眼），跟随系统，也可以在设置里固定。
- **地名**：按重要程度放，不互相重叠，带光晕；路名沿着路放。语言跟随系统（中文系统用 `name:zh`），也可以选当地名、
  中文优先、英文优先。
- **手势**：拖动（有惯性）、捏合、双指旋转、双击放大、双指轻点缩小、长按放图钉。地图转了以后出现指北针，点一下转回正北。
- **定位**：蓝点和精度圈；定位按钮依次切换 不跟随 → 跟随 → 跟随并显示朝向。
- **搜索**：[Nominatim](https://nominatim.org)，按回车才查，选一个就移过去并放一个图钉。
- **设置**：iOS 的“设置”里有 Map 的一页（`Settings.bundle`），App 里的齿轮也能改：渲染器、样式、地名语言、显示帧率。
- 署名一直显示在角上：“© OpenFreeMap © OpenMapTiles © OpenStreetMap”。

包名 `com.anzupop.ios.map`，版本 2.0；最低 iOS 15.0，iPhone，竖屏和横屏。Objective-C 和 C，系统框架和 zlib；
没有 storyboard，不用 Swift。

## 在移植上

2026-11-10 在手机上用下面的自检量过（一处稠密的市中心，15 级，6 块瓦片，21.5 万个三角形）：

| 渲染器 | 转动和缩放时的帧率 | 说明 |
|---|---|---|
| OpenGL ES 3.0（Mesa freedreno），4 倍多重采样 | 62 帧/秒 | 移植的 GL 按屏幕的刷新节奏交帧，画一帧本身 0.2 ms |
| Metal，4 倍多重采样 | 39–40 帧/秒 | 当时移植的 Metal 在 `-commit` 时逐个绘制调用执行，每个都等 GPU（约 1 ms 一个） |

两种画出来的地图一样。之后移植给装上的应用都提供 Metal 设备，它的 README 里 Map 用 Metal 约 60 帧/秒。
拿不到 Metal 设备时，设置里 Metal 那一项是灰的，用 OpenGL ES 画。

自检：`map://test?renderer=gl|metal|both&at=纬度,经度,缩放`（默认 `both`）。每个渲染器各一遍：移到那里，等屏幕上的瓦片
都到齐，读回一帧（画了多少、有几种颜色），静止 4 秒，再转四分之一圈、放大缩小 3 秒，量帧率。结果写在控制台里，
每行以 `mapcheck: ` 开头。

## 安装

从 [Releases](https://github.com/xiongnemo/ios-map/releases) 下载 `Map-<版本>.ipa`。它没有苹果签名。在移植上：

- kit 的 `assemble` 组装时已经把最新的发布版下载进包里的 `apps` 文件夹，每次启动都会装上；要手动加或更新，
  把 `.ipa` 放进那个文件夹（有 `启动.bat` / `start.bat` 的那个）；
- 或者在手机上打开「IPA 安装」（IPA Installer）App，填 IPA 的下载地址（或者在 Safari /「文件」里打开 `.ipa` →「共享」→「IPA 安装」）。

移植默认把 iOS 的数据放在内存里，手机上装的应用重启后就没了；放在 `apps` 文件夹里的每次启动都会重新装上。
没有在 iPhone 或 iPad 上试过。

## 数据和服务的条款

- OpenFreeMap：只下载屏幕上看得到的瓦片（同时最多 6 块），不批量预取；User-Agent 是
  `Map/2.0 (iOS; https://github.com/xiongnemo/ios-map)`；一直显示署名。
- Nominatim：每秒最多一个请求，只在按回车时搜。
- 用户默认值 `TileURL` 可以换成自己的矢量瓦片服务器（OpenMapTiles 格式，`{z}`、`{x}`、`{y}` 会被替换），
  请遵守那个服务器的条款和署名要求。

## 编译

```sh
./build.sh                                                   # macOS，用 Xcode（GitHub Actions 就是这么编的）
CC=xnu-clang SDK=$THEOS/sdks/iPhoneOS16.5.sdk ./build.sh     # 一个面向 iOS、用 ld64 链接的 clang，加一份 iPhoneOS SDK
```

产物是 `build/Map.ipa`；PATH 上有 `ldid` 时做 ad hoc 签名（不需要任何授权）。每次推送 GitHub Actions 都在 macOS 上编一次，
IPA 作为那次运行的产物保存；打 `v<版本>` 标签时发布到 Releases，文件名 `Map-<版本>.ipa`。作者自己在 Windows 10 的
WSL 1（Debian）里编，用 hakios-alioth 的工具链（`source xnu-env.sh` 之后的 `xnu-clang`）和 Theos 的 iPhoneOS 16.5 SDK。

`tests/` 里的两个小程序在电脑上用：`mvtdump` 打印一块瓦片里有什么，`tilepng` 把一块瓦片按地图的切法画成 PNG
（`cc -O2 -o tilepng tests/tilepng.c tessellate.c style.c mvt.c earcut.c -lm -lz`）。

| 文件 | 作用 |
|---|---|
| `main.m` | 地图周围的界面：搜索、定位、指北针和设置按钮、比例尺、署名、自检 |
| `MapView.m` | 地图本身：相机、每帧画哪些瓦片画在哪里、手势、蓝点、图钉 |
| `MapSource.m` | TileJSON、下载、gzip、后台切三角形、缓存 |
| `MapRendererGL.m` / `MapRendererMetal.m` | OpenGL ES 和 Metal 的渲染器（`MapRenderer.h`：一帧要画什么） |
| `MapLabels.m` | 地名：放置、避让、Core Text 图集 |
| `mvt.c`、`earcut.c`、`tessellate.c`、`style.c` | 解码、切三角形、生成顶点、样式 |
| `Settings.bundle/`、`strings/` | “设置”里的页面和 App 的文字（英文、简体中文） |
| `mkicon.py` | 生成图标（纯 Python） |

## 许可

MIT（`LICENSE`）。`earcut.c` 移植自 Mapbox 的 [earcut](https://github.com/mapbox/earcut) 2.2.4，ISC 许可（见文件开头）。

地图数据 © [OpenStreetMap](https://www.openstreetmap.org/copyright) 贡献者（ODbL），瓦片 © [OpenMapTiles](https://openmaptiles.org)，
由 [OpenFreeMap](https://openfreemap.org) 提供；搜索用 Nominatim。
