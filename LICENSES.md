# Licenses

Fret Legends is a private, non-commercial fan project built on **YARG**. Every license file from YARG and its
dependencies stays in the repo. This page lists each dependency, its license, and anything that limits use.

> **Non-commercial only.** As it stands, this game can **never be sold**. The flags below say why.
> ⚠️ = non-commercial or otherwise restricted. ❓ = license not yet checked against the source (check before relying on it).

## The base

| Component | License | Notes |
| --- | --- | --- |
| [YARG](https://github.com/YARC-Official/YARG) (this repo's base) | LGPL-3.0-or-later | `LICENSE` at the root. Modified YARG files stay LGPL. |
| [YARG.Core](https://github.com/YARC-Official/YARG.Core) (submodule) | LGPL-3.0 | `YARG.Core/LICENSE` |
| Moonscraper chart parser (inside YARG.Core) | BSD-3-Clause, © Alexander Ong | `YARG.Core/YARG.Core/MoonscraperChartParser/LICENSE`. The Moonscraper Chart Editor is also BSD-3; any code ported from it for our charter keeps that notice. |

## Packaged in the source (from YARG's README)

| Component | License | Flag |
| --- | --- | --- |
| [BASS](https://www.un4seen.com/) audio library (`Assets/Plugins/BassNative`) | Proprietary, free for non-commercial use | ⚠️ needs a paid license for any commercial use |
| [aperitif chatter.wav](https://freesound.org/s/449550/) by soundslikewillem | CC BY-NC 4.0 | ⚠️ non-commercial, attribution required |
| [Crowd after Encore.wav](https://freesound.org/s/193064/) by soundslikewillem | CC BY-NC 4.0 | ⚠️ non-commercial, attribution required |
| [Discord GameSDK](https://discord.com/developers/docs/game-sdk/sdk-starter-guide) | No license (Discord's terms) | ⚠️ unclear terms; can be removed if unused |
| [NuGet for Unity](https://github.com/GlitchEnzo/NuGetForUnity) | MIT | |
| [Unity Standalone File Browser](https://github.com/gkngkc/UnityStandaloneFileBrowser) | MIT | |
| [Lucide](https://lucide.dev/) icons | ISC | |
| Unbounded, Barlow, Noto Sans JP, Red Hat Display, Noto Sans Symbols 2 | SIL Open Font License | |
| [PolyHaven](https://polyhaven.com/) assets | CC0 | |
| [Haukcode.sACN](https://github.com/HakanL/Haukcode.sACN) | MIT | |
| [SQLite](https://sqlite.org/copyright.html) 3.39.0 (web build only: copied from Unity's Emscripten by `Tools/web/prepare_sqlite.py`) | Public domain | |
| YargAudio: Signalsmith Stretch 1.3.2, Signalsmith Linear 0.3.1 | MIT | full text in `Assets/StreamingAssets/YargAudio-Licenses.txt` |
| libVLC (`vlc/`, `Assets/Plugins/vlc`), video playback | LGPL-2.1+ ❓ | |

## Installed by Unity, NuGet or git (see `Packages/manifest.json`)

| Component | License |
| --- | --- |
| Unity packages (`com.unity.*`: URP, Input System, Addressables, Cinemachine, Animation Rigging, Timeline, ProBuilder…) | Unity Companion License / Unity terms |
| Unity Editor and runtime | Unity Personal terms ⚠️ (revenue limits apply if ever commercial) |
| [PlasticBand-Unity](https://github.com/TheNathannator/PlasticBand-Unity) (guitar controllers, incl. PS5 RiffMaster) | MIT ❓ |
| [HIDrogen](https://github.com/TheNathannator/HIDrogen) | MIT ❓ |
| [UniVRM](https://github.com/vrm-c/UniVRM) (VRM characters) | MIT |
| [DryWetMidi](https://www.nuget.org/packages/Melanchall.DryWetMidi) | MIT |
| [EasySharpIni](https://www.nuget.org/packages/EasySharpIni/) | ❓ |
| [Minis](https://github.com/keijiro/Minis) (YARG fork) | Unlicense ❓ |
| [DOTween](https://github.com/Demigiant/dotween) | Demigiant's own license (free version) ❓ |
| [UniTask](https://github.com/Cysharp/UniTask), [ZString](https://github.com/Cysharp/ZString), [CsprojModifier](https://github.com/Cysharp/CsprojModifier) | MIT |
| [SoftMaskForUGUI](https://github.com/mob-sakai/SoftMaskForUGUI) | MIT |
| [unity-toolbar-extender](https://github.com/marijnz/unity-toolbar-extender/) | MIT ❓ |
| [Unity-Dependencies-Hunter](https://github.com/AlexeyPerov/Unity-Dependencies-Hunter) | MIT ❓ |
| [tmpro-dynamic-data-cleaner](https://github.com/STARasGAMES/tmpro-dynamic-data-cleaner) | MIT ❓ |
| [Unity UI Rounded Corners](https://github.com/kirevdokimov/Unity-UI-Rounded-Corners) | MIT ❓ |
| [openvat-unity](https://github.com/sharpen3d/openvat-unity) | ❓ |
| [UnitySimpleFileBrowser](https://github.com/yasirkula/UnitySimpleFileBrowser) | MIT ❓ |

## Ours

| Component | License |
| --- | --- |
| Fret Legends additions (new code under `Assets/FretLegends/`, `Tools/`, `Tests/`) | Private for now; must stay LGPL-compatible where it modifies or links YARG |
| Fret Legends logo, splash and icon (`Assets/FretLegends/UI/`, drawn by `Tools/make_logo.py`) | Original; ours |
| Fonts Pirata One, Rubik Dirt, Bungee (`Assets/FretLegends/Fonts/`) | SIL Open Font License (license files next to them) |
| Font Rock Salt (`Assets/FretLegends/Fonts/`) | Apache 2.0 (license file next to it) |
| Fonts New Rocker, Barlow Condensed (`Assets/FretLegends/Fonts/`) | SIL Open Font License (license files next to them) |
| Font Ultra (`Assets/FretLegends/Fonts/`) | Apache 2.0 (license file next to it) |
| Test song "Garage Loop" (`TestSongs/`, made by `Tools/make_test_song.py`) | Original, synthesized by script; ours |
| [CHarter](https://github.com/amijaysiegel1-cell/CHarter) (auto-charting, called as an external program) | MIT |

Songs you load from your own folder are not part of the game and are never committed.
- **Alfa Slab One** (`Assets/FretLegends/Fonts/AlfaSlabOne-Regular.ttf`): SIL Open Font License 1.1, text in `AlfaSlabOne-OFL.txt`. HUD lettering.
- **Metal Mania** (`Assets/FretLegends/Fonts/MetalMania-Regular.ttf`): SIL Open Font License 1.1, text in `MetalMania-OFL.txt`. Song titles.
