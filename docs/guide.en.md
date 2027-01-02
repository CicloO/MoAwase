# MoAwase User Guide

[中文指南](guide.zh-CN.md) · [日本語ガイド](guide.ja.md) · [Back to README](../README.en.md)

MoAwase is an MMD motion and camera retargeting tool. It adapts a `.vmd` or `.pmm` dance motion and camera created for one model so that they fit your target model cleanly. This guide covers everything from file preparation to advanced features.

## Contents

- [1. Preparing Your Files](#1-preparing-your-files)
- [2. Your First Conversion Step by Step](#2-your-first-conversion-step-by-step)
- [3. Options & When to Tune Them](#3-options--when-to-tune-them)
- [4. Preview, Comparison & Checks](#4-preview-comparison--checks)
- [5. Camera Matching & Camera Rigs](#5-camera-matching--camera-rigs)
- [6. Multi-Character Motions & MMD Projects (.pmm)](#6-multi-character-motions--mmd-projects-pmm)
- [7. Keyframe Reduction & Limited Animation](#7-keyframe-reduction--limited-animation)
- [8. Recording Physics & Loading in MMD](#8-recording-physics--loading-in-mmd)
- [9. Checking & Fixing Bone Names](#9-checking--fixing-bone-names)
- [10. FAQ](#10-faq)
- [11. Known Limitations](#11-known-limitations)

---

## 1. Preparing Your Files

A standard retargeting run takes 3 files (camera and music are optional):

| File | Format | Purpose |
| --- | --- | --- |
| **Motion** | `.vmd`, `.vpd`, or `.pmm` | Character motion, poses, or an MMD project with dancers and camera |
| **Source model** | `.pmx` | The model the motion was originally made for (sets floor, leg, and contact reference) |
| **Target model** | `.pmx` | The model you want to dance this motion |
| **Expression** (optional) | `.vmd` | Replaces the motion's own expression; see **Expression** under the settings |
| **Camera** (optional) | `.vmd` or `.pmm` | Reframed to match the target model's proportions |
| **Music** (optional) | `.wav`, `.mp3`, `.ogg`, `.opus`, `.flac`, `.m4a`, `.aac` | Preview audio sync only; never written into saved files |

### Model & Bone Requirements

- **`.pmx` only**: Legacy `.pmd` models must first be saved as `.pmx` in PmxEditor.
- **Standard Japanese bone names**: Models must include at least:
  - Torso & head: `センター` (or `Center`), `下半身`, `上半身`, `頭`
  - Legs & feet: `左/右足`, `左/右ひざ`, `左/右足首`
  - Arms & hands: `左/右腕`, `左/右ひじ`, `左/右手首`
- **Fingers**: Models missing finger bones can still be retargeted, but hand contact placement will be skipped (shown as a warning note).

### Picking the Source Model (and What If You Don't Have It?)

- **Check the model name stored in the VMD**: Once a motion is loaded, the **Motion** box shows the model name recorded inside the VMD. If it differs from your chosen source model, it turns orange as a reminder. If a matching model is already in your recent history, a one-click button appears in the **Source model** box.
- **Skeleton-only models** (such as `VMDサイジング用ボーン` bundled with many distributions): Supported directly. MoAwase wraps the skeleton in an average-proportion mannequin to estimate soles, body surfaces, and head height (hand contacts may be off by a few centimeters). The preview draws only the skeleton.
- **No source model at all**: Load the **Motion** and **Target model**, then click **Estimate source by height** in the Source model box (if another source model is loaded, remove it with × first) and set an approximate height (`80–220 cm`, default `158 cm`). The closer the height is to the original dancer, the better steps and hand placement match.

---

## 2. Your First Conversion Step by Step

### 1. Launch MoAwase

- Unzip the release and double-click **`MoAwase.exe`** (64-bit Windows 10/11, no install; it goes online only when you click *Check for updates*).
  - Because the app is unsigned, Windows SmartScreen may warn *Windows protected your PC* on first launch—click **More info** → **Run anyway**.
  - If Microsoft WebView2 is missing (Windows 11 usually includes it), follow the prompt to install it, then start MoAwase again.

> Settings and recent files are stored in `%LOCALAPPDATA%\MoAwase`. Deleting that folder resets everything.

### 2. Drop Your Files

- Drag the motion, source `.pmx`, and target `.pmx` (plus optional camera/music) into the window together.
- When dropping two `.pmx` files at once, MoAwase checks the model name stored in the VMD: a matching model automatically goes into **Source model** and the other into **Target model** (otherwise the first becomes Source and the second Target).
- Double-check that Source and Target are not swapped in the **Person** card.

### 3. Convert & Inspect

- Click the blue **Convert** button at the bottom left. A 3-minute dance typically takes 10–30 seconds.
- Three synchronized viewports appear on the right: **Source**, **Retargeted**, and **Direct**. Press `Space` to play and verify foot contact and hand clearance.

### 4. Save & Load in MMD

- For maximum fidelity (direct rendering), save the default **Full** version via **Save VMD**.
- If you plan to hand-edit the motion in MMD, first run a reduction preset (e.g. **Standard**) under **Finishing → Keyframes**, then save while **Reduced** is selected.
  - **The version buttons above Save switch between Full, Reduced, and Held. Whichever version is currently active is what gets saved.** Each one shows its keyframe count and file size.
- In MMD, load and select your target model, move the timeline to **frame 0**, and drag the saved `.vmd` onto the model (ideally with no existing motion data).

### Converting Poses (`.vpd`)

- Drop one or many `.vpd` files into **Motion** together, add both models, and click **Convert**. Pose files record the name of their original model, too.
- Each pose takes one frame. Step through them with `‹` `›` or the arrow keys. Poses never affect each other.
- **Save VPD** writes one file per pose, named `pose_target.vpd`. Choose a place once; the others go into the same folder, with a number added where a name is taken. Nothing is overwritten.
- A pose that contains only fingers or one arm is saved with that part alone.
- Keyframe reduction, limited animation, physics recording, and checks only make sense for motions and are greyed out.

> **Recent files**: Keeps up to 30 entries per file type. Only file paths are remembered, and MoAwase always reads the latest version on disk. Customizations made in **Avoided materials…** are saved per model and restored automatically.

---

## 3. Options & When to Tune Them

The left sidebar has five collapsible cards: **Person**, **Camera**, **Project**, **Settings**, and **Finishing** (keyframes, physics and limited animation, used after conversion and applied to all dancers at once). Collapsed cards list what is inside. Unavailable controls stay visible but disabled, stating what is needed. Modified sections display a **Reset** button; settings and open/closed states persist across sessions.

> **Note**: Changing anything under **Hands** or **Feet & hips** requires clicking **Convert again**; setting an option back to what it was restores the result at once. Changes to **Bones**, **Framing & keys**, **Keyframes**, **Limited animation**, or **Physics** tolerance apply without re-running retargeting. If you add or replace the camera after converting, the button becomes **Match camera**: only the camera is processed and the motion stays as it is.

### Expression

The preview shows the expression that the motion contains. To use another one, add an expression file (`.vmd`) under **Expression** in the **People** card, or drop it on the window: files that hold only an expression go there by themselves. With several people, each has their own.

| Option | Default | What it does |
| --- | --- | --- |
| **Replace: Same name / All** | Same name | **Same name** replaces only the morphs that both files have; the motion keeps its others. **All** drops the motion's own expression and uses the file alone. |
| **Keep lip sync** | Off | The mouth shapes `あ い う え お ん` stay as in the motion. If it has none, those of the file are used. |
| **Keep gaze** | Off | The eye bones `両目`, `左目` and `右目` stay as in the motion. If they do not move there, those of the file are used. |

- After a conversion, adding or changing the file or an option takes effect at once, without converting again. Click × to return to the motion's own expression.
- Morphs are matched by name. Those that the target model lacks are left out; the box says how many, and hovering over it lists them.
- An expression file that is longer than the motion is cut where the motion ends.
- To change only the expression for the same model, click **Same as source** under Target, add the expression file and convert. The keys of the body stay as they are.

### Hands

| Option | Range / Default | What it does & when to adjust |
| --- | --- | --- |
| **Keep contact** | Toggle / On | Preserves hand-to-body, hand-to-face, and hand-to-hand gestures (praying, hearts, finger-to-finger) at matching spots on the target. Same-hand thumb-to-finger pinches always stay aligned regardless. Turn off if a gesture looks strained; does not affect clipping avoidance. |
| **Avoid clipping** | Toggle / On | Pushes hands, forearms, and elbows out when they sink into the body or clothes. Independent of *Keep contact*. |
| **Avoided materials…** | Dialog | Inspect and edit which materials/regions hands avoid or touch (see below). |
| **Chibi head** | Toggle / Automatic | When a model with a very large head bows or tilts it, the head turns a little less and stays out of the shoulders and chest. On by itself for chibi models; change it if the guess is wrong. Requires *Avoid clipping*. |
| **Allowed depth** | `0–10 cm` (step `0.5`) / `0 cm` | Requires *Avoid clipping*. Hands and forearms are not pushed out until they penetrate deeper than this value. Raise to `2–5 cm` if arms get pushed out too far from the original motion. |
| **Arm spread** | `-10°` to `+30°` / `0°` | Rotates hanging arms outward around the chest's front-back axis (negative pulls inward) to clear puffy skirts or wide sleeves. Raised arms are unaffected. Applied before contact and clipping avoidance. |
| **Finger spacing** | By bones (default) / By gaps | *By bones* matches source finger bone spacing (recommended). *By gaps* matches visible gaps, spreading fingers wider—useful when thicker target fingers intersect, though thin-fingered sources may over-spread. Thumbs always use bones. |

#### Using the "Materials to avoid" Dialog

Switch between **Target model** and **Source model** (Front / Side / Back views) at the top of the viewport. Surface colors mean:

- **Orange** (automatic): Parts that actively give way—hands, elbow spheres, forearms, and the stretch of the upper arm next to the elbow, all shown at the thickness used for the calculation.
- **Green (Avoid & contact)**: Body and close-fitting clothes. Hands avoid these and may touch them when *Keep contact* is on.
- **Blue (Avoid only)**: Skirts, ribbons, and moving cloth. Hands and forearms avoid clipping into them, but *Keep contact* will not pull hands onto them.
- **Purple (Treat as body — arm pieces only)**: Manual only (never auto-selected). The opposite hand can rest on a purple sleeve, and the arm radius then includes the sleeve, so that it stays out of the torso as far as possible (relaxed when both hands clasp). Use it when a detached sleeve clips into the body. Thick sleeves push elbows out farther, so enable selectively.
- **Gray (Ignored)**: Loose or wide parts ignored by default—puffy skirts, capes, backpacks, physics hair, wide sleeves, hidden materials.

Faces drawn twice in the same place (often named like “hair+”) belong to the material below and are listed as “with hair+”. Places where the texture is transparent are not shown, and clicks go through them.

**Tips**:
- **Click faces on the 3D model or use the right-hand list** to cycle levels. A single material spanning torso and sleeves is automatically split into independent pieces so you can adjust just the sleeves.
- **Hide outer layers** using the **Show** toggle in the list to reach inner garments.
- **Cloth swing (`0–40 cm`, default `16 cm`)**: Physics cloth whose maximum joint sway falls within this distance counts as close-fitting. Manually added skirts within this limit block hands completely; skirts swinging farther push hands out at most ~5 cm from the body.
- **Elbow sphere (`0–15 cm`, sized automatically from the model's elbow)**: Keeps the orange elbow sphere out of the torso without moving the hand. Increase for bulky sleeves, decrease if elbows flare out, or set to `0 cm` to disable.
- **Upper arm length (`0–100%`, default `50%`)**: How much of the upper arm, measured from the elbow, stays out of the torso. Upper arms clip easily into models with a broad or large chest; try about `70%` for them. Closer to the shoulder there is hardly any room to give way. `0%` leaves the upper arm alone.
- **Upper arm radius and Forearm radius (`0–15 cm`, starting at the size of the arm itself, without coats or sleeves; the upper arm is usually a little thicker than the forearm)**: How thick the arm counts as. Increase if the arm still lies too close or a sleeve clips; decrease if it is pushed out too far. The upper arm stays out of torso and head, the forearm out of skirts as well. With a free hand the arm moves outward, the forearm keeps its direction and the hand goes along (up to about 30 degrees); when the hand lies on the body or face, only the elbow turns and the hand stays. To keep hands where they are, set **Upper arm length** to `0%`.
- Bent arms give way by turning the elbow while the hand stays in place. Straight arms have no elbow to turn and stay as they are by default. What already touches the body in the source motion may do so here too.
- Click **Reset auto-detect** to revert all edits on the current model.

### Feet & Hips

| Option | Range / Default | What it does & when to adjust |
| --- | --- | --- |
| **Tiptoe height** | `40%–130%` (step `5%`) / `100%` | Scales tiptoe lift. Lower (`60%–85%`) if high heels lift too aggressively or knees bend too much; raise if flat shoes do not lift enough. Rigid shoes without bending toes pivot on their tips. |
| **Limit ankle twist** | On / off, on by default | Some motions twist or roll the ankle very far, above all in sitting and cross-legged poses. Boots on the source model hide it; bare ankles on the target do not. When on, whatever goes beyond what a person can do is eased and normal movement stays as it is. Feet standing on the floor are eased less, so that soles do not turn on the ground. Turn it off to follow the motion exactly. |
| **Hip height** | `-10` to `+10 cm` (step `0.5`) / `0 cm` | Raises or lowers the hips while keeping feet planted. Lower bends knees more; higher stops once legs straighten. |
| **Stride** | `70%–120%` (step `1%`) / `100%` | Already scaled by leg length (`100%` fits target proportions). Adjust only to shrink or expand floor travel. |

### Bones (Adjustable After Conversion Without Re-Retargeting)

Changes which bones carry the pose without altering how the dance looks:

- **Standard bones only** (available only when Source and Target are the same model; retargeting between different models already outputs standard bones): Bakes helper bones, control bones, grants (付与親), outer parents (外部親), and bone morphs into standard/semi-standard bones (`全ての親`, `センター`, `グルーブ`, `腰`, `上半身/2/3`, `首`, `頭`, `下半身`, `肩/肩P`, `腕/腕捩/ひじ/手捩/手首`, fingers, `両目/左目/右目`, `足IK親/足ＩＫ/つま先ＩＫ/足D/ひざD/足首D/足先EX`), dropping helper tracks and bone morphs.
- **Legs (As is / IK / FK)**: Converts between `足ＩＫ`/`つま先ＩＫ` and direct joint rotations (FK, disabling leg IK).
- **Arms (As is / IK / FK)**: Shown when the target model has arm IK bones; converts between arm IK and FK.

> **Processing a motion without switching models**: Load your motion and source model, then click **Same as source** in Target model to run keyframe reduction, standard-bone baking, IK/FK conversion, or camera matching alone.

---

## 4. Preview, Comparison & Checks

### Viewport & Playback Controls

Left to right: **Source (gray)**, **Retargeted (green)**, and **Direct (orange)** share one synchronized camera. In normal views the character stays centered while the floor grid moves underneath.

- **Left drag**: Orbit ｜ **Scroll**: Zoom ｜ **Right drag**: Pan
- **`Space`**: Play / Pause ｜ **`←` / `→`**: Step 1 frame ｜ **`Shift + ←` / `→`**: Step 10 frames
- Scrub the timeline (hover to inspect time and frame), type a frame number directly, or slow playback to `0.5×` / `0.25×` (music slows down together).

### Music Sync

Choose or drop an audio file into the **Music** bar to check beat alignment during preview. Loading a `.pmm` also loads its audio if the file is still there or next to the project; music you chose yourself is kept. If audio and motion are out of sync, set **Delay** (in seconds): positive if the music plays too early, negative if too late.

### Top Toolbar

- **Viewport toggles**: Click *Source*, *Retargeted*, or *Direct* to hide/show individual panes; click **Result only** to focus on the converted model alone.
- **Guides**: Toggles height ruler, wrist heights, hand trails, and floor-contact rings.
  - **Contact rings**: **Solid** (with forefoot/heel pads) = planted within `4 mm`; **Dashed** = airborne (fades up to `150 mm`); **Orange** = sunk more than `6 mm` below floor. Zooming in or switching to **Feet** view displays exact millimeter offsets.
- **View presets**: `Front`, `Side`, `Feet`, and `Camera` (when a camera is loaded).

### Look and physics

Shading, outlines and Follow apply to every figure on screen; Physics, Recorded and Reset appear in **Result only**. Once physics is recorded they also appear beside the source model, where only the recording plays and nothing is simulated live:

- **Follow**: Locks the camera on the dancer by default; turn off to hold the view still and inspect floor travel.
- **Physics**: Simulates hair and skirts with Bullet. It is demanding, so it is off by default; you can switch it on during playback. Once physics is recorded it turns on by itself and plays the recording. When off, neither is shown.
- **Recorded**: Available after recording. When on, the recording plays; turn it off to simulate live and compare.
- **Reset**: Resets all rigid bodies back to their bones (like MMD's physics reset)—handy if cloth flips or snags after scrubbing. Greyed out while physics is off or a recording plays.
- **Shading**: `Clay`, `Monochrome` (texture luminance), or `Full color`. No shadows, toon, or sphere maps; supports png, jpg, bmp, tga, gif, webp (unreadable formats like dds fall back to material color).
- **Outline** (with Monochrome or Full color): `0–2 px` (default `0.5`), drawn only on materials with the PMX edge flag.

### Checks Panel

Click **Checks** at the right end of the playback bar to expand:

- **Left / Right foot curves**: Plots sole-to-floor distance (`±60 mm`) during planted frames for Direct (orange) vs. Retargeted (green). Click or drag anywhere on the graph to seek.
- **Metrics table**: Compares *Direct* vs. *Retargeted* on **Max float** (`mm`), **Max floor sink** (`mm`), **Sliding steps** (slides `>25 mm` / total planted holds), **Hands in body** (frames `>10 mm` deep), and **Framing error** (`%`, when a camera is loaded).

---

## 5. Camera Matching & Camera Rigs

Drop a camera `.vmd` or a `.pmm` containing a camera into the window.

### How Matching Works

- By default, **only target position and distance are modified**; rotation, FOV, interpolation curves, and keyframe timing stay byte-for-byte intact.
- Every-frame and every-other-frame cameras gain no extra shake, and cuts stay crisp.
- When the target model is taller than the source, wide shots will not pull back indefinitely, so the camera stays inside the stage.
- Head height is normally not thrown off by ahoge or hat brims (if an entire large hat is weighted to `頭`, adjust *Figure size*).

### Framing & Camera Keyframes

Switch to **Camera** view (`Stacked` 16:9, `Side by side` 16:9, or `Portrait` 9:16 preview layouts; framing is solved for 16:9):

- **Figure size (`50%–150%`, default `100%`)**: Lower pulls the camera back (e.g. to fit tall hats). Updates live while dragging, then re-solves cleanly on release without re-running motion retargeting.
- **Camera height (`-20%` to `+20%`, default `0%`)**: Positive values shift framing upward for more headroom (% of frame height).
- **Keyframes (`As is` / `Reduced` / `Fewest`)**: Thins dense cameras or baked camera rigs with almost no visible change, keeping cuts crisp and adding no shake. Already-sparse cameras remain unchanged.

### Camera Made for Another Model or Motion

Expand **"Camera made for another model or motion?"** (single-character mode):
- Drop the camera's original model into **Camera model** and/or its motion into **Camera motion** (leave empty if unchanged).
- **Matching a camera to an already-polished motion**: Load the polished motion in *Motion*, set the same model for *Source* and *Target* (**Same as source**), put the camera's original model/motion below, click **Reduce keyframes & match camera**, and save only the camera via **Save camera**.

### Camera Rigs (Bone-Following Cameras)

When a `.pmm` camera follows a camera rig (e.g. `カメラ用IKボーン`, `水平遅延追従IKカメラボーン`):
- MoAwase detects the rig and its parent links automatically. A camera-rig-only `.pmm` with no dancers loads into the **Camera** card without clearing your loaded characters.
- If prompted that a rig `.pmx` is missing, drag that `.pmx` into the window.
- Clicking **Save camera** exports a matched standard camera `.vmd`. To keep the camera rig editable, use **Save project…** below.

---

## 6. Multi-Character Motions & MMD Projects (.pmm)

### Multi-Character Retargeting

- **From a `.pmm` project**: Drop the `.pmm` into **Motion**. Dancing characters automatically get separate tabs (stages and light controllers are ignored), importing their motions, outer parents (外部親), IK toggles, and camera together.
  - MoAwase looks for source models automatically in the project's paths, its folder, and your recent files. Any missing models can be dragged in and matched by filename.
- **Manual setup**: Click **`+`** in the **Person** card header to add character tabs (`×` removes the active tab).
- **Solving & Saving**:
  - Assign a target model to every tab (use **Same as source** for anyone keeping their original model), then click **Convert**.
  - Floor travel is scaled the same for everyone so partners stay at matching distances; foot lifts and hip heights follow each character's build; hand contact and clipping avoidance take the partner's body into account.
  - Settings apply globally except **Avoided materials…**, which is per character.
  - **Save VMD** saves one numbered `.vmd` per character. Outer parents are baked into standard FK arms, so no outer-parent setup is needed in MMD.

### Project Card Tools

Found in the left **Project** card (and **Save project…** after conversion). **Original `.pmm` files are never overwritten**:

1. **Converted project** (requires a `.pmm` motion or rigged camera + fresh conversion): Swaps dancers with target models and converted motions while preserving everything else. Choose *Whole project* or *Camera rig & dancers only*, and *Keep camera rig* or *Standard camera*.
2. **Merge camera rig** (requires a `.pmm` with a camera rig in *Camera*): Imports the camera rig and camera into another existing `.pmm` without altering its contents. After single-character conversion, you can import either the *Matched* camera or *Unchanged*.
3. **Fill camera follow**: Loading a camera `.vmd` in MMD wipes bone-follow bindings. Bind one keyframe in MMD, save the `.pmm`, and open it here to restore either *Unbound only* or *All like the first bound*.

**Binding table & `.emm` effects**: Any remapped bone attachments appear in the table; auto-guessed rows are highlighted in orange for review. MoAwase automatically updates and saves a matching `.emm` (MME effect file), backing up any pre-existing unrelated `.emm` as `.bak`.

> Note: Exported `.pmm` files have been checked by reading them back into MoAwase, not yet opened one-by-one in MMD. Always inspect exported projects in MMD before final rendering.

---

## 7. Keyframe Reduction & Limited Animation

### Keyframe Reduction

Retargeting produces a **Full** version (keys on almost every frame, the most precise). To get an editable key count without losing the full version, open **Finishing → Keyframes**:

- **Tolerance (`2–40 mm`, default `8 mm`) & Presets**: **Finest (`2 mm`)**, **Fine (`4 mm`)**, **Standard (`8 mm`)**, **Fewer (`15 mm`)**, **Fewest (`30 mm`)**. Choose a preset or drag the slider, then click **Reduce**.
- The value is roughly how far the wrists may deviate (in 95% of frames). Head and torso are always kept tighter to avoid head jitter, and planted feet stay planted.
- Adjusting tolerance does not require re-retargeting—just click **Reduce again**. For values you have just used, the button becomes **Switch to this version**, with nothing to work out again. In same-model mode, already-sparse tracks keep their original keyframes and curves.

### Limited Animation (Stepped Poses)

Under **Finishing → Limited animation**, create a **Held** version that holds poses for several frames like 2D hand-drawn animation. All bones and all characters share one stepping schedule so planted feet and touching hands stay synced; facial morphs and camera stay smooth.

| Style | Behavior & best use |
| --- | --- |
| **Balanced** (default) | Denser drawings during fast movement, longer holds when slow. Closest to original timing; good general choice. |
| **Even** | Holds every drawing for the exact same number of frames for a steady stop-motion feel. |
| **Snappy** | Builds on *Balanced* by omitting the fastest frames of each swing (**Omit** slider `2–8`, default `4`, ~5 feels crisper) for punchy starts and stops. |
| **Pose to pose** | Holds the slowest key poses and leaves only a few in-betweens; bold and rhythmic. |

- **Changing a setting does not rebuild at once**: the button says "hold again" until you click it. For settings you have just used, the button becomes **Switch to this version** and brings it back at once. **Omit** only exists for *Snappy*.
- **Hold (`2–12` frames)** means something different in each style, so each has its own default and remembers your change separately:

  | Style | What *Hold* sets | When raised | Default |
  | --- | --- | --- | --- |
  | Balanced | The **average** frames per drawing. It decides how many drawings there are; fast parts are held shorter, slow parts longer | Fewer drawings, longer holds in slow parts | `3` |
  | Even | **Exactly** this many frames for every drawing | More obvious steps | `3` |
  | Snappy | An average, as in *Balanced*; the frames left out of swings are set by *Omit* | Fewer drawings, choppier overall | `2` |
  | Pose to pose | Only the **in-betweens** from one pose to the next. How long a pose is held depends on the motion and is usually much longer | Fewer in-betweens, closer to jumping from pose to pose | `2` |

  In the first three styles at 30 fps, `2` is about 15 drawings/s and `3` is 10 drawings/s (close to traditional animation on threes). In *Pose to pose* the number of drawings depends on the motion, so no rate is shown.
- **Reset** restores *Hold* and *Omit* of the current style and does not change the style.
- **With physics**: Stepped poses can make live MMD physics jitter on sudden stops—use **Record physics** and, while the *Held* version is selected, **Save physics**: hair and skirts are then held together with the poses. The order does not matter, and nothing has to be recorded twice.

---

## 8. Recording Physics & Loading in MMD

Under **Finishing → Physics**, MoAwase simulates hair, skirts, and ribbons with Bullet and bakes them into a separate `.vmd`:

1. Finish converting the motion.
2. Click **Record physics**. Simulation time scales with length and dynamic rigid body count (usually a minute or two for a whole song, using several CPU cores). Switching versions needs no new recording.
3. Adjust **Tolerance (`0–20 mm`, default `5 mm`; `0` keeps every frame)** afterwards, or click **Finest (`1 mm`)**, **Fine (`2 mm`)**, **Standard (`5 mm`)**, **Fewer (`10 mm`)** or **Fewest (`20 mm`)**, then click **Reduce physics again**; nothing needs to be recorded again. For settings you have just used, the button becomes **Switch to this version**. The *Held* version ignores it: it has a key for every drawing.
   - Physics is computed at 60 frames a second. That makes it smoother, not slower, and it stays accurate when MMD plays at 60 fps.
   - Across cuts and teleports, hair and skirts move along with the dancer instead of being flung about. The live preview does the same.
   - **Gravity** (default `9.8`) and **Direction** (default X `0`, Y `-1`, Z `0`, which is down): the same two settings as in MMD's gravity dialog, so you can copy the numbers over.
     - A lower value floats more, a higher one hangs more; `0` is weightless, and a negative value turns gravity around.
     - Seen from the front, +X is right, +Y is up and +Z is away from you. With X at `0.3`, for example, hair and skirts lean to the right. Only the direction counts, not its length.
     - The preview follows at once; recorded physics changes when you record again. MMD's gravity *noise* has no counterpart here.
4. The preview then plays the recording. When you are happy with it, click **Save physics**. Once saved, the status line says which naming mode the bones use (see **Check bone names**); if nothing was renamed, it works with the original model. Physics is a file of its own and is reduced separately, so any combination works:

   | You want | Do this |
   | --- | --- |
   | Full motion + reduced physics | Select *Full* and save the VMD; physics follows its own tolerance, so just click **Save physics** |
   | Reduced motion + full physics | Select *Reduced* and save the VMD; set the physics tolerance to `0` |
   | Held motion + physics held with it | Select *Held* and save both |

5. **Loading in MMD**: Load your converted dance `.vmd` first, move the timeline to **frame 0**, then drop the physics `.vmd` onto the same model.
   - Each recorded keyframe sets MMD's physics-off marker, designed to turn off live MMD physics only for those recorded bones so playback stays identical every run.

### Avoid moving cloth

Physics carries skirts and capes around, and the usual clipping avoidance does not know where they are. Click **Finishing → Physics → Avoid moving cloth**, and hands and arms stay clear of where the cloth really goes.

- Physics is recorded first if there is no recording yet; otherwise the existing one is used.
- Only the arms change; body and feet stay the same. A hand resting on moving cloth does not tremble with it, at the price of sometimes sinking in a little.
- The result is kept separately and **never replaces the earlier one**. Switch between **Still cloth** and **Moving cloth** above the save button: the one you see is the one you save. Saved physics works with both.
- **Moving materials to avoid…** is a choice of its own. Skirts count by default; wings, tails and hair do not. Materials you have not changed follow the *Target model* page. After a change, click **Avoid cloth again**; the usual result is not affected.
- “Hands in cloth: 18 → 0 frames” beside the button compares before and after. Legs passing through a skirt are not handled.
- On some models the hands push the skirt away by themselves; other authors leave that collision out so that the skirt does not shake. Both work, and MoAwase never changes the physics settings of a model.

> **Important notes**
> - If the model has bone names MMD cannot read in VMD, a note stays at the lower left after recording until you save a renamed copy of the `.pmx` from there. Use that copy in MMD, and re-save the physics VMD if you change naming modes or edit names.
> - **Verification status**: Physics recording has been checked against the file format and by reading it back and playing it inside MoAwase, but **has not yet been opened and verified inside MMD itself**. Please check results in MMD and report any issues.

---

## 9. Checking & Fixing Bone Names

VMD stores bone names in a **15-byte Shift-JIS** field. Bones with names over 15 bytes, duplicates, empty names, non-Shift-JIS characters (such as simplified Chinese), or garbled encoding cannot be targeted by VMD tracks (especially physics tracks).

Open **Finishing → Physics → Check bone names** (available once a target model is loaded):

- **Keep meaning** (default): Keeps side markers and numbering, without needless leading zeros (`HairFront_00_L_JNT` → `左HairFront_0`). If a name is too long, it is shortened in this order until it fits:
  1. Underscores between words and before the number go: `里スカートA_10_0` → `里スカートA10_0`.
  2. Katakana become half-width: `外スカート1_0_10` → `外ｽｶｰﾄ1_0_10`.
  3. Letters are cut from the end of words. Underscores between numbers always stay.

  Only names MMD cannot use are changed. Bones that differ only in side or number belong together: if one of them is too long, all of them change, so they still look alike; the list marks these “One like it is too long”. Simplified Chinese characters become Shift-JIS kanji, and common mojibake is repaired.
- **Match MMD Tools**: Produces the exact names generated by Blender MMD Tools 4.5.13 *"Fix Bone Issues"* when matching Blender workflows.
- Any new name in the table can be edited manually with live validation.
- Click **Save model copy** to write a `.pmx` that is **byte-identical except for bone names**; the original file is never altered.
- **Where to save**: Save the copy in the **same folder as the target model** so MMD can locate its textures.

---

## 10. FAQ

**Q: How do I update MoAwase?**
Click **Check for updates** next to the version number at the bottom of the settings. If there is a new version, you see what changed; **Update and reopen** then downloads it, verifies it, and replaces the program. Settings and recent files are kept. With an unsaved result, MoAwase does not reopen by itself: save first, then click **Reopen**. This is the only time MoAwase goes online, and your files are never uploaded. If GitHub cannot be reached, download the package elsewhere and replace `MoAwase.exe` yourself. It also cannot update itself in a folder that it may not write to, such as `Program Files`; move it elsewhere first.

**Q: Can I stop a conversion halfway?**
Yes. While something is being worked out, the main button in the lower left corner reads **Cancel**. Your files and any earlier result stay as they were.

**Q: What if I close the window before saving?**
MoAwase asks first. Motions, models, and projects that you opened can never be replaced by a saved file.

**Q: "Most bones in this motion are missing from the source model"?**
Fewer than half of the VMD's bone tracks exist in your chosen source model. Verify that you picked the right source model (and not an accessory/stage `.pmx`).

**Q: The model name under Motion turned orange ("differs from source")—is that an error?**
No, it is only a reminder. Edits, outfit swaps, or renamed versions of the same base body usually work fine.

**Q: "Not a PMX model" or "Missing required bones"?**
Only `.pmx` is supported—convert `.pmd` to `.pmx` in PmxEditor first. Ensure the model has standard Japanese bone names (`センター`, `下半身`, `上半身`, `頭`, `足`, `ひざ`, `足首`, `腕`, `ひじ`, `手首`).

**Q: Hands still clip into a skirt or coat.**
Open **Settings → Hands → Avoided materials…**. Wide skirts and loose outerwear are gray (ignored) by default—click them to turn them **blue**, close the dialog, and click **Convert again**. If a very loose skirt still lets hands pass through, increase **Cloth swing** in that dialog.

**Q: Hair or skirts clip through the body in preview or MMD.**
Retargeting does not animate physics bones; MMD simulates them live. Enable **Physics** in **Result only** for a rough look, or use **Record physics** if you want baked keyframes. Always judge final cloth/hair behavior in MMD.

**Q: Recorded physics VMD doesn't move anything in MMD.**
Usually caused by bone names exceeding 15 Shift-JIS bytes or containing unsupported characters. Save a renamed copy of the model via **Check bone names**, load that copy in MMD, then re-save and load the physics VMD.

**Q: Knees bend more than in the original dance.**
Models with high heels or shorter legs bend their knees more to keep soles grounded. Try lowering **Tiptoe height** or raising **Hip height** slightly.

**Q: Why is the saved VMD larger than the original?**
The default **Full** version writes dense frames. Run **Finishing → Keyframes → Reduce** and save the **Reduced** version for a much smaller, editable file.

**Q: How do I reset saved settings and recent files?**
Close MoAwase and delete the folder `%LOCALAPPDATA%\MoAwase`.

---

## 11. Known Limitations

- **Floor & prop poses**: Sitting, kneeling, lying down, and hands touching the floor are not specially solved—only foot height is preserved (motions on chairs or elevated stages keep their original elevation).
- **Physics differences**: Retargeting does not simulate physics; Bullet preview and recorded physics will not match MMD frame-for-frame.
- **Unretargeted tracks**: Keyframed skirt, hair, and accessory tracks are not retargeted; facial morphs are matched by name, and those the target lacks are left out.
- **Multi-character boundaries**: Partners' hands respect each other, but body-to-body collisions and standing on a partner are not solved; extreme height differences (~2×) may prevent hands from reaching.
- **Chibi proportions**: Short-armed chibi models performing overhead reaches place arms beside the head rather than above it.
- **Standard-bone baking**: Aside from `全ての親`, `センター`, `グルーブ`, and IK targets, bones receive rotation only—translations applied to upper body or arms by helper bones cannot transfer.
- **Camera & `.pmm` projects**:
  - Framing is computed for 16:9 (9:16 Portrait is preview-only). Camera rigs that lag behind by physics are simulated too, but subtle handheld jitter will not match MMD frame by frame.
  - `.pmm` read/write supports MMD 9 format (`Polygon Movie maker 0002`) only.
  - Recorded physics VMDs and exported `.pmm` projects have not yet been extensively verified inside MMD itself.
- **Precision ceiling**: Automatic retargeting is designed for fast adaptation and cannot match a motion manually polished frame-by-frame for a single model.
