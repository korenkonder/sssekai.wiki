# Getting the assets
The game loads its assets on-demand. 
However, you can use `abcache` to download *everything* at once, instead of extracting it from your own device.
### Notes:
- You'll need the game's **version number** (i.e. `3.6.0`) and its **app hash** (i.e. for `3.6.0`, 5e9fea31-2613-bd13-1723-9fe15156bd66) to download the assets. See the table below for details.
- The files may take up *a lot* of storage space (e.g. it's ~45GB for `3.6.0`). Make sure enough is reserved since there's no free space checks in the script
### Game Versions And Their Hashes
- This table will probably remain not up-to-date and/or incomplete. PRs are welcome for additions.

|platform|version|appHash|
|-|-|-|
|android|3.6.0|7558547e-4753-6ebd-03ff-168494c32769|
|ios|3.6.0|7558547e-4753-6ebd-03ff-168494c32769|
|android|3.5.0|5e9fea31-2613-bd13-1723-9fe15156bd66|
|ios|3.5.0|5e9fea31-2613-bd13-1723-9fe15156bd66|
#### Bonus: How to extract appHash from the Android releases
- Acquire the game's APK file.
- Run [dump_android_pjsk_appHash.py](https://github.com/mos9527/sssekai/blob/main/sssekai/scripts/dump_android_pjsk_appHash.py) on it. For example:
```bash
python dump_android_pjsk_appHash.py pjsk_360.apk
```
- Which prints
```
7558547e-4753-6ebd-03ff-168494c32769 production_android
7558547e-4753-6ebd-03ff-168494c32769 production_android
7558547e-4753-6ebd-03ff-168494c32769 production_ios
```
### Downloading the assets
- Caches the game data into `D:\Sekai`
  ```powershell
  sssekai abcache --cache-dir D:\Sekai
  ```
- Download game data from a specific version into `D:\Sekai`
  ```powershell
  sssekai abcache --cache-dir D:\Sekai --platform android --version "3.5.0" --appHash "5e9fea31-2613-bd13-1723-9fe15156bd66"
  ```
# Using the assets
**NOTE:** Please read the latest `sssekai -h` help text before continuing on.
## Spine2D Related Files
NOTE: You'll need Spine2D SDK 4.x to load these.
|Path|Purpose (Assumed)|
|-|-|
|area_sd|[Spine2D](https://esotericsoftware.com/) model files Can be extracted with `sssekai spineextract`|
## CriWare Related Files
NOTE: USM/HCA files, mainly. For the videos `usmdemux` can handle it by itself. For audio tracks try [vgmstream](https://github.com/vgmstream/vgmstream)
|Path|Purpose (Assumed)|
|-|-|
|live/2dmode/original_mv|Video, Original PV/MVs for selected tracks. Can be extracted with `sssekai usmdemux`. Filenames are the MV IDs which can be queried by `mvdata`.|
|live/2dmode/sekai_mv|Video, PV/MVs tailor made for proseka, for selected tracks. Can be extracted with `sssekai usmdemux` Filenames are the MV IDs which can be queried by `mvdata`.|
|music/short|Audio, Preview track for the songs.|
|music/long|Audio, Songs that plays in rhythm game or PV viewer.|
|music/jacket|Images, The cover art for the songs.|
## SUS (Chart) Files
You can find them in `music/music_score` in [SUS Format](https://gist.github.com/kb10uy/c171c175ba913dc40a73c6ce69da9859)

OSS Viewers exist for this format. For example:
- https://github.com/paralleltree/Ched
- https://github.com/crash5band/MikuMikuWorld
## Live2D Related Files
NOTE: [Cubism's Live2D edtior comes with a viewer](https://www.live2d.com/en/cubism/download/editor/) which you can use to view these things
|Path|Purpose (Assumed)|
|-|-|
|live2d/model|[Cubism Live2D](https://www.live2d.com/) model files. Can be extracted with `live2dextract`|
|live2d/motion|Animation files for the models. Again, Can be extracted with `live2dextract`|
## 3D Assets
NOTE: Assets flagged with * can be imported by [sssekai_blender_io](https://github.com/mos9527/sssekai_blender_io) into [Blender](https://www.blender.org/)
|Path|Purpose (Assumed)|
|-|-|
|live_pv/mvdata|Metadata for the PVs. You can query them by name/id with `mvdata`|
|live_pv/model|3D Assets for real-time rendered PVs|
|live_pv/model/character|*Character models|
|live_pv/model/characterv2|*Also character models. (w/ *slightly more modern* NPR techniques e.g. SDF Face shadows, eye specular and so on)|
|live_pv/model/stage|*Stage models.|
|live_pv/model/stage_decoration|*Stage decoration models (of course). Per-PV. Can be queried by `mvdata`|
|live_pv/model/music_item|*PV Props. Bone weights are missing for some reason.|
|model3d/model/stage_object|*PV Props, again. With the same aforementioned issues.|