# MoAwase

**Make an MMD motion created for another model fit yours**, along with its camera, multi-character projects, and physics.

[简体中文](README.md) · **English** · [日本語](README.ja.md)

[Full guide](docs/guide.en.md)

![Opening screen](docs/opening.en.png)

**MoAwase retargets an MMD motion made for one model to another**, along with its camera, multi-character projects, and physics.

When you apply a `.vmd` motion directly to a model with different height, leg length, heels, or proportions, feet often float, sink, or slide, and hands clip into the body. Drop in the motion (`.vmd` or `.pmm`) or poses (`.vpd`), the **source model**, and your **target model** (`.pmx`); MoAwase generates a new `.vmd` or `.vpd` ready to drag into MikuMikuDance.

The name combines **Mo**tion and *awase* (合わせ, "to align / match"). Everything runs locally in a single standalone file—no installation, no uploads, and no network access except when you click *Check for updates*.

![Comparison before and after](docs/preview.en.png)

The same frame: applied directly, the raised hand disappears into the hat and the hand on the hip sinks into the skirt. Retargeted, both stay outside.

<sub>Shown in the picture: source model YYB式初音ミク 10th (YYB); target model Sotheby 苏芙比 (*Reverse: 1999*, model edited by 矩阵映画).</sub>

## Key features

- **Grounded feet without sliding**: Aligns the actual contacting sole (heel, ball, toe tip), handling high heels, stiff shoes, and tiptoes.
- **Hand contact & clipping avoidance**: Keeps hands touching the face, body, or each other (praying, heart gestures, finger locks) at matching spots, while pushing clipping hands and forearms out with per-material controls and elbow clearance.
- **Camera matching & camera rigs**: Reframes cameras for the target's height without adding shake, ignores hats when finding head height, bakes bone-following camera rigs from `.pmm` into standard camera VMDs, and reduces dense camera keyframes.
- **Poses (`.vpd`)**: Load many at once, step through them, and save each as a new `.vpd`. Poses that contain only fingers stay that way.
- **Multi-character `.pmm` projects**: Reads dancers, outer parents (外部親), IK toggles, and cameras automatically; exports updated `.pmm` projects (with `.emm` effect mappings), merges camera rigs, and restores lost camera bone-follow links.
- **Bone baking & IK/FK conversion**: Bakes helper bones, control bones, outer parents, and bone morphs into standard bones (same-model mode); converts legs and arms between IK and FK.
- **Keyframe reduction & limited animation**: Thins full-frame output for manual editing while keeping head/torso steady and feet planted; includes 4 hand-drawn-style stepped-frame modes.
- **Physics baking & bone-name checker**: Records Bullet hair/skirt physics at 60 frames a second (smoother, at the same speed) to a separate VMD with MMD's physics-off flags, reduced on its own or held together with stepped frames, and calm across cuts; and fixes bone names that break VMD's 15-byte Shift-JIS limit (either keeping meaning or matching Blender MMD Tools exactly).
- **Avoid moving cloth**: Keeps hands out of skirts and capes wherever physics carries them. Only the arms change, hands resting on moving cloth do not tremble, and the result is kept beside the earlier one so you can switch at any time.
- **Side-by-side preview**: Synchronized Source / Retargeted / Direct viewports with audio sync, floor-contact rings, diagnostic metrics, plus textures and outlines in every viewport and live Bullet physics with adjustable gravity in *Result only*; recorded physics plays in all three. Audio from a `.pmm` is loaded automatically.
- **One-click updates**: *Check for updates* at the bottom of the settings downloads, verifies, and installs a new version. MoAwase never goes online on its own.

UI available in **English, 简体中文, 繁體中文, 日本語, 한국어, and Русский**, with light and dark themes.

## Getting started

1. Download and unzip the release on **64-bit Windows 10/11**, then double-click **`MoAwase.exe`**. (Because the executable is unsigned, Windows SmartScreen may show a warning—click *More info* → *Run anyway*.)
2. Drag the motion (`.vmd`, `.pmm`, or poses as `.vpd`), source `.pmx`, and target `.pmx` into the window (camera optional).
3. Click **Convert** (typically 10–30 seconds for a 3-minute song).
4. Review the comparison, optionally reduce keyframes under **Keyframes**, then click **Save VMD** and drop it onto your model at frame 0 in MMD.

> **The source model matters**: it is the model the motion was originally made for, and a wrong one gives inaccurate results. The Motion box shows the model name recorded in the file. If you cannot find the model, click *No source model? Estimate by height*.

See the **[full guide](docs/guide.en.md)** for every option and for troubleshooting.

## Requirements

| Item | Needed |
| --- | --- |
| System | 64-bit Windows 10 or 11 |
| Component | Microsoft WebView2 (usually part of Windows 11; you are offered the download if it is missing) |
| Models | `.pmx` with standard Japanese bone names (save `.pmd` as PMX in PmxEditor first) |
| Motions, poses, and projects | `.vmd`, `.vpd`, `.pmm` (MMD 9 format) |
| Network | Not needed. Files are processed on your computer only; GitHub is contacted only when you click *Check for updates* |

## Limitations

- Sitting, kneeling, lying down, and hands on the floor are not specially solved (though motions on elevated chairs/stages preserve their original height).
- Retargeting does not simulate physics; Bullet preview/recorded physics will not match MMD frame-for-frame.
- Multi-character retargeting handles hand interactions, not body-to-body collisions; large height differences may prevent hands from reaching.
- Recorded physics VMDs and exported `.pmm` projects have been verified against format specs and round-trip reads, not yet extensively opened in MMD itself.
- Automatic retargeting cannot match the precision of a motion hand-adjusted for one specific model.

## Verifying the download

SHA-256 of the released files:

| File | SHA-256 |
| --- | --- |
| `MoAwase_0.21.3.zip` | `C915E1451878C9148660FA06B7552B7878957C4B4E0131D37E1DAABCC691BCA8` |
| `MoAwase.exe` | `8AD5DDF57360DBEA55FF734EAD288ACAC09F9DD75C8B99FE77B437205DCD44A2` |

In PowerShell, `Get-FileHash FILENAME` shows it.

## License

© 2027 CicloO. All rights reserved.

1. The software is free to use. It may not be sold or used in other paid software or services.
2. Converted motions remain the work of their original authors. Follow the terms of every motion, camera, model, and piece of music you use; within those terms, works made with the software may be used commercially.
3. The unmodified original may be redistributed free of charge, crediting the author and the original release page.
4. If you draw on how this software works, please credit it: "Based on MoAwase by CicloO".
5. The software is provided as is. To the extent permitted by law, the author is not liable for the consequences of its use.
6. Third-party components and images remain under their own licenses.

## Credits

- The look of the interface is inspired by the visual design of the *Arknights* side story *The Masses' Travels* (众生行记). MoAwase is not affiliated with Hypergryph and uses no material from the game.
- The opening picture is adapted from the original illustration of Hatsune Miku: Hatsune Miku © Crypton Future Media, INC. 2007, [piapro.net](https://piapro.net), art by KEI, [CC BY-NC 3.0](https://creativecommons.org/licenses/by-nc/3.0/). Builds that contain it must not be sold.
- Sources and full licenses of the open-source components, font, and research paper used are in `第三方许可.txt` in the package.
