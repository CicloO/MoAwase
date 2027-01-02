# MoAwase User Guide

[中文指南](guide.zh-CN.md) · [日本語ガイド](guide.ja.md) · [Back to README](../README.en.md)

MoAwase is a local MMD motion and camera retargeting tool that adapts `.vmd`/`.pmm` motions, poses (`.vpd`), and cameras made for a source model to fit your target model. This guide covers file preparation, standard workflow, and advanced features.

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

A standard conversion requires 3 files (expression, camera, and music are optional):

| File | Format | Purpose |
| --- | --- | --- |
| **Motion** | `.vmd`, `.vpd`, or `.pmm` | Character motion, poses, or an MMD project with dancers and camera |
| **Source model** | `.pmx` | Original model the motion was authored for (sets floor, leg, and contact reference) |
| **Target model** | `.pmx` | Model to retarget the motion onto |
| **Expression** (optional) | `.vmd` | Replaces the motion's built-in expression (in the **Person** card; see [Expression](#expression)) |
| **Camera** (optional) | `.vmd` or `.pmm` | Reframed to match the target model's proportions |
| **Music** (optional) | `.wav`, `.mp3`, `.ogg`, `.opus`, `.flac`, `.m4a`, `.aac` | Preview audio sync only; never written into saved files |

### Model & Bone Requirements

- **`.pmx` only**: Save legacy `.pmd` models as `.pmx` in PmxEditor first.
- **Standard Japanese bone names**: Models must contain at least:
  - Torso & head: `センター` (or `Center`), `下半身`, `上半身`, `頭`
  - Legs & feet: `左/右足`, `左/右ひざ`, `左/右足首`
  - Arms & hands: `左/右腕`, `左/右ひじ`, `左/右手首`
- **Finger bones**: Models missing standard finger bones still convert, but hand contact is skipped with the warning *"One model is missing finger bones, so hand contact is skipped."*

### Picking the Source Model (and What If You Don't Have It?)

- **Verify the recorded model name**: Loading a `.vmd` displays its stored **Made for** name under **Motion**. If it differs from the chosen source model, it turns orange; if a matching model exists in **Recent**, a one-click selection button appears under **Source model**.
- **Skeleton-only models** (e.g. `VMDサイジング用ボーン`): Supported directly. MoAwase estimates soles, body surfaces, and head height from average proportions (hand contacts may deviate by a few centimeters), drawing only the skeleton in preview.
- **No source model available**: Load **Motion** and **Target model**, click **Estimate source by height** in **Source model** (remove any loaded source model with `×` first), and set an approximate height (`80–220 cm`, default `158 cm`). Closer heights yield more accurate stride and hand placement.

---

## 2. Your First Conversion Step by Step

### 1. Launch MoAwase

- Extract the archive and double-click `MoAwase.exe` (64-bit Windows 10/11, portable; goes online only when you click **Check for updates**).
  - Because the binary is unsigned, Windows SmartScreen may show *Windows protected your PC* on first launch—click **More info** → **Run anyway**.
  - If Microsoft WebView2 is missing (normally preinstalled on Windows 11), install it via the prompt and relaunch.

> Settings and recent files are stored in `%LOCALAPPDATA%\MoAwase`. Delete this folder to reset everything.

### 2. Drop Your Files

- Drag the motion, source `.pmx`, target `.pmx`, and any optional expression, camera, or music files into the window together.
- When two `.pmx` files are dropped together, MoAwase matches them against the model name stored in the motion: a match fills **Source model** and the other fills **Target model** (otherwise they are assigned in drop order).
- Verify **Source model** and **Target model** in the **Person** card; if swapped, click **Change** or pick from **Recent**.

### 3. Convert & Inspect

- Click **Convert** at the bottom left (a 3-minute dance typically takes 10–30 seconds).
- Inspect the synchronized **Source** / **Retargeted** / **Direct** viewports on the right. Press `Space` to play and check foot contact and hand clearance.

### 4. Save & Load in MMD

- **Direct rendering**: Keep the default **Full** version and click **Save VMD**.
- **Hand-editing in MMD**: Under **Finishing → Keyframes**, select a preset (e.g. **Standard**), click **Reduce**, confirm **Reduced** is active, and click **Save VMD**.
  - **Use the version buttons above Save to switch between Full, Reduced, and Held (each displays its keyframe count and file size). The active version is the one saved.**
- In MMD, load and select the target model, move the timeline to **frame 0** (clear any existing motion first), and drop the saved `.vmd` onto the model.

### Converting Poses (`.vpd`)

- Drop one or more `.vpd` files into **Motion**, assign both models, and click **Convert** (pose files store their original model name too).
- Each pose occupies 1 frame; step through them with `‹` `›` or the arrow keys. Poses are independent.
- Click **Save VPD** to export one `pose_target.vpd` per pose. Choose the output folder once; collisions are auto-numbered so nothing is overwritten.
- Partial poses (e.g. fingers or one arm) export only those bones.
- Keyframe reduction, limited animation, physics recording, and checks apply to motions only and remain disabled for poses.

> **Recent files**: Retains the 30 most recent entries per file type (models, motions, expressions, cameras, camera rigs, music). Only paths are stored and the latest file is read from disk each time. Customizations in **Avoided materials…** are saved per model automatically.

---

## 3. Options & When to Tune Them

The left sidebar holds five collapsible cards: **Person**, **Camera**, **Project**, **Settings**, and **Finishing** (keyframes, physics, and limited animation; available after conversion and applied across all characters). Collapsed cards show summaries; unavailable controls appear greyed out with missing requirements shown. Modified sections show a **Reset** button; settings and collapse states persist across sessions.

> **Note**: Changing options under **Hands** or **Feet & hips** requires clicking **Convert again** (reverting restores the previous result immediately). Changes to **Expression**, **Bones**, **Framing & keys**, **Keyframes**, **Limited animation**, or **Physics** tolerance do not require re-converting. Adding or replacing a camera after conversion changes the button to **Match camera**, updating only the camera while keeping the motion.

### Expression

The preview displays the motion's built-in expression. To replace it, load an expression `.vmd` into **Expression** inside the **Person** card, or drop it onto the window (expression-only files route here automatically). Multi-character scenes assign expressions per character.

| Option | Default | What it does |
| --- | --- | --- |
| **Replace: Same name / All** | Same name | **Same name** replaces only morphs present in both files, keeping the motion's other morphs; **All** discards the motion's expression and uses the expression file exclusively. |
| **Keep lip sync** | Off | Retains `あ い う え お ん` lip sync from the motion; falls back to the expression file if the motion has none. |
| **Keep gaze** | Off | Retains `両目`, `左目`, and `右目` bone rotations from the motion; falls back to the expression file if they do not move there. |

- Adding, removing, or modifying expression options after conversion applies immediately without re-converting; click `×` to restore the original expression.
- Morphs match by name; morphs absent on the target model are skipped (the count is shown, with names on hover).
- Expression files longer than the motion are truncated at the motion's end.
- **Expression swap only (same model)**: Click **Same as source** under **Target model**, load the expression file, and convert; body keyframes remain unchanged.

### Hands

| Option | Range / Default | What it does & when to adjust |
| --- | --- | --- |
| **Keep contact** | Toggle / On | Preserves hand-to-body, face-touch, hip-rest, clasped-hand, heart, and fingertip contacts on corresponding target spots (same-hand thumb-to-finger pinches always align regardless). Turn off if a gesture looks strained; does not affect clipping avoidance. |
| **Avoid clipping** | Toggle / On | Pushes hands, forearms, and elbows out when sinking into the body or clothes. Independent of **Keep contact**. |
| **Chibi head** | Toggle / Automatic | Reduces head tilt/nod on large-headed models to prevent clipping into shoulders and chest. Auto-enabled for chibi models; override manually if misdetected. Requires **Avoid clipping**. |
| **Avoided materials…** | Dialog | Inspect and customize materials and arm clearances for clipping avoidance and contact (see below). |
| **Allowed depth** | `0–10 cm` (step `0.5`) / `0 cm` | Depth hands and forearms may penetrate before being pushed out (requires **Avoid clipping**). Raise to `2–5 cm` if arms are pushed too far from the original pose. |
| **Arm spread** | `-10°` to `+30°` / `0°` | Rotates hanging arms outward around the chest's front-back axis (negative pulls inward) before contact and clipping avoidance; raised arms are unaffected. Use to create clearance for puffy skirts, puff sleeves, or bulky coats. |
| **Finger spacing** | By bones (default) / By gaps | **By bones** matches source bone spacing (recommended for most models); **By gaps** matches visible gaps to reduce intersection on thicker target fingers (may over-spread if source fingers are very thin). Thumbs always use bones. |

#### Using the "Materials to avoid" Dialog

Click **Avoided materials…** to open the 3D inspector. Switch between **Target model**, **Target · physics**, and **Source model**, plus **Front**, **Side**, and **Back** views at the top. Colors indicate:

- **Orange** (non-selectable): Actively avoided parts—hands, elbow spheres, forearms, and the elbow-side upper arm—drawn at their solved thickness.
- **Green (Avoid & contact)**: Body and close-fitting clothes. Hands avoid these and may touch them when **Keep contact** is on; self-clipping of these surfaces is not solved.
- **Blue (Avoid only)**: Skirts, ribbons, and moving cloth. Hands and forearms are pushed out, but **Keep contact** will not snap hands onto them.
- **Purple (Treat as body — arm pieces only)**: Manual only. The opposite hand can rest on a purple sleeve, and arm thickness includes the sleeve so it avoids the torso (relaxed when hands clasp). Use when detached sleeves clip into the torso; thick sleeves flare elbows farther, so apply selectively.
- **Gray (Ignore)**: Loose or swinging parts excluded by default—puffy skirts, capes, backpacks, physics hair, wide sleeves, and hidden materials.

Coincident duplicate faces (e.g. "hair+") merge into the underlying material and appear as "with hair+". Transparent texture areas are hidden and click-through.

**Tuning tips**:
- **Change levels**: Click faces on the 3D model or entries in the right-hand list. Materials spanning torso and sleeves split automatically into close-to-body, arm, loose/wide, and loose/wide sleeve pieces for independent editing.
- **Inspect inner layers**: Click **Show** beside a material in the list to temporarily hide outer clothing.
- **Cloth swing** (`0–40 cm`, default `16 cm`): Maximum joint sway for physics cloth to still count as close-fitting. Raising it classifies more physics cloth as close-fitting; manually blue-marked wide skirts within this limit block hands completely, while cloth swinging farther pushes hands out at most ~`5 cm` from the body.
- **Elbow sphere** (`0–15 cm`, auto-sized to model elbow): Keeps the orange elbow sphere clear of the torso without moving the hand. Raise for bulky sleeves rubbing the body, lower if elbows flare too wide, or set to `0 cm` to disable.
- **Upper arm length** (`0–100%`, default `50%`): Portion of the upper arm from elbow toward shoulder kept clear of the torso (`0%` disables upper-arm avoidance). Try ~`70%` for broad- or large-chested models; closer to the shoulder leaves little room to move.
- **Upper arm radius / Forearm radius** (`0–15 cm`, defaults to bare-arm thickness excluding coats/sleeves; upper arm slightly thicker than forearm): Clearance thickness; raise if arms or sleeves still rub, lower if pushed too wide. The upper arm avoids torso and head; the forearm also avoids skirts. With a free hand, the arm shifts outward while keeping forearm orientation and moving the hand along (up to ~`30°`); when the hand contacts body or face, only the elbow swivels and the hand stays fixed. Set **Upper arm length** to `0%` to keep hands stationary.
- Nearly straight arms cannot clear by swiveling the elbow, so the whole arm opens outward and the hand moves with it, except when both hands are close together. Areas already touching the body in the source motion are permitted to stay in contact.
- **Target · physics**: Used exclusively by [Avoid moving cloth](#avoid-moving-cloth).
- Click **Reset auto-detect** to revert all edits on the current model.

### Feet & Hips

| Option | Range / Default | What it does & when to adjust |
| --- | --- | --- |
| **Limit ankle twist** | Toggle / On | Eases extreme ankle twist or roll beyond human range (common in sitting or cross-legged motions where boots hide it on the source but bare ankles expose it on the target); normal motion is unchanged, and planted feet ease less so soles do not spin on the floor. Turn off to follow the source strictly. |
| **Tiptoe height** | `40%–130%` (step `5%`) / `100%` | Scales tiptoe lift; rigid shoes without bending toes pivot on their tips automatically. Lower to `60%–85%` if high heels lift too far or bend knees excessively; raise if flat shoes lift too little. |
| **Hip height** | `-10` to `+10 cm` (step `0.5`) / `0 cm` | Raises or lowers hips while keeping feet planted. Lower bends knees deeper; higher caps once legs straighten. |
| **Stride** | `70%–120%` (step `1%`) / `100%` | Scales floor travel. Travel is already scaled by leg length (`100%` fits target proportions); adjust only to fit a small stage or expand movement. |

### Bones (Adjustable After Conversion Without Re-Retargeting)

Changes bone representation while keeping visual motion identical:

- **Standard bones only** (same-model mode only; cross-model retargeting already outputs standard bones): Bakes helper bones, control bones, grants (付与親), outer parents (外部親), and bone morphs into standard/semi-standard bones (`全ての親`, `センター`, `グルーブ`, `腰`, `上半身/2/3`, `首`, `頭`, `下半身`, `肩/肩P`, `腕/腕捩/ひじ/手捩/手首`, fingers, `両目/左目/右目`, `足IK親/足ＩＫ/つま先ＩＫ/足D/ひざD/足首D/足先EX`), dropping helper tracks and those bone morphs to produce a portable VMD.
- **Legs (As is / IK / FK)**: Converts between `足ＩＫ`/`つま先ＩＫ` and direct joint rotations (FK, disabling leg IK).
- **Arms (As is / IK / FK)**: Available when the target has arm IK bones; converts between arm IK and FK.

> **Process a motion without switching models**: Load motion and source model, then click **Same as source** under **Target model** to run keyframe reduction, standard-bone baking, IK/FK conversion, or camera matching alone.

---

## 4. Preview, Comparison & Checks

### Viewport & Playback Controls

Left to right by default: **Source (gray)**, **Retargeted (green)**, and **Direct (orange)** share one synchronized camera. In standard views the character stays centered while the floor grid moves underneath.

- **Left drag**: Orbit ｜ **Scroll**: Zoom ｜ **Right drag**: Pan
- **`Space`**: Play / Pause ｜ **`←` / `→`**: Step 1 frame ｜ **`Shift + ←` / `→`**: Step 10 frames
- Playback interpolates between frames at monitor refresh rate (except across cuts); exported files are unaffected.
- Drag the timeline (hover to inspect time/frame), type a frame number to seek, or select `1×`, `0.5×`, or `0.25×` playback speed (audio scales in sync).

### Music Sync

Select or drop audio into the **Music** bar to preview beat sync; audio is never exported and changing it requires no re-conversion. Loading a `.pmm` loads its project audio automatically (if found at its saved path or beside the `.pmm`) without replacing user-selected audio. Set **Delay** (seconds) to fix offset: positive if music starts early, negative if late.

### Top Toolbar

- **Figure toggles**: Click **Source**, **Retargeted**, or **Direct** to toggle panes individually; click **Result only** for single-pane view and click again to restore all three.
- **Guides**: Toggles height ruler, wrist heights, hand trails, and floor-contact rings.
  - **Contact rings**: **Solid** (with forefoot/heel pads) = planted (`≤ 4 mm` off floor); **Dashed** = airborne (fades up to `150 mm`, hidden beyond); **Orange** = sunk `> 6 mm`. Zoom in or switch to **Feet** view for millimeter readouts.
- **Views**: `Front`, `Side`, `Feet`, `Camera` (enabled when a camera is loaded).

### Look and physics

Shading, outlines, and **Follow** apply to every visible figure. **Physics**, **Recorded**, and **Reset** appear in **Result only**; once physics is recorded, physics controls also appear side-by-side with the source model, playing only the recording (no live simulation).

- **Follow**: Tracks the dancer by default; turn off to lock the camera and inspect floor travel (unused in Camera view).
- **Physics**: Simulates hair and skirts live with Bullet (CPU-intensive, off by default; toggleable during playback). Auto-enables to play the recording after recording physics; turning it off hides both live and recorded physics.
- **Recorded**: Available after recording. On plays recorded physics; off switches to live simulation for comparison (**Result only**).
- **Reset**: Resets all rigid bodies to their bones (like MMD's physics reset) when cloth snags or flips after seeking; disabled when physics is off or playing a recording.
- **Shading**: `Clay`, `Monochrome` (texture luminance), or `Full color`. Shadows, toon, and sphere maps are omitted; supports png, jpg, bmp, tga, gif, and webp (unsupported formats like dds fall back to material color).
- **Outline** (disabled in `Clay`): `0–2 px` (default `0.5`), applied only to materials with the PMX edge flag; far left disables outlines.

### Checks Panel

Click **Checks** at the right end of the playback bar to expand (collapsed by default):

- **Left / Right foot curves**: Plots sole height (`±60 mm`) during planted intervals for Direct (orange) vs. Retargeted (green). Click or drag to seek.
- **Metrics table**: Compares **Direct** vs. **Retargeted** across five metrics—**Max float** (`mm`), **Max floor sink** (`mm`), **Sliding steps** (slides `> 25 mm` / total holds), **Hands in body** (frames `> 10 mm` deep), and **Framing error** (`%`, when a camera is loaded).

---

## 5. Camera Matching & Camera Rigs

Drop a camera `.vmd` or camera-bearing `.pmm` into the window for automatic detection.

### How Matching Works

- By default, **only camera target position and distance change**; rotation, FOV, interpolation curves, keyframe timing, and remaining bytes remain intact.
- Dense (every-frame or every-2nd-frame) cameras add no extra shake, and cuts remain crisp.
- Wide shots do not pull back indefinitely for taller targets, keeping the camera inside the stage.
- Head height is normally unaffected by ahoge and hat brims; if an entire large hat is weighted to `頭` and shrinks the figure in frame, adjust **Figure size**.

### Framing & Camera Keyframes

Switch to **Camera** view (`Stacked` 16:9, `Side by side` 16:9, or `Portrait` 9:16 preview layouts; framing is always solved for 16:9):

- **Figure size** (`50%–150%`, default `100%`): Lower pulls back to fit tall hats or long props. Previews live while dragging and re-solves cleanly on release without touching character motion.
- **Camera height** (`-20%` to `+20%`, default `0%`): Positive shifts framing upward for more headroom (% of frame height).
- **Keyframes** (`As is` / `Reduced` / `Fewest`): Reduces dense cameras or baked camera rigs with negligible visual change, crisp cuts, and no extra shake; already-sparse cameras stay unchanged.

### Camera Made for Another Model or Motion

Expand **Camera made for another model or motion?** under the **Camera** card (single-character mode only):

- Load the camera's reference **Camera model** and/or **Camera motion** (supply only what differs).
- **Match a camera to an already-polished motion**: Load the motion in **Motion**, click **Same as source** in **Target model**, supply the camera's original model or motion below, click **Reduce keyframes & match camera**, then save only the camera with **Save camera**.

### Camera Rigs (Bone-Following Cameras)

When a `.pmm` camera follows a camera rig (e.g. `カメラ用IKボーン`, `水平遅延追従IKカメラボーン`):

- MoAwase detects the rig and parent links automatically. A rig-only `.pmm` without dancers fills only the **Camera** card without clearing loaded characters.
- If prompted with `Needs xxx.pmx`, drop that rig `.pmx` into the window.
- Click **Save camera** to export a matched standard camera `.vmd`; to preserve the camera rig for further editing, use **Save project…** under [Project Card Tools](#project-card-tools).

---

## 6. Multi-Character Motions & MMD Projects (.pmm)

### Multi-Character Retargeting

- **Load from `.pmm`**: Drop a multi-character `.pmm` into **Motion**. Dancing characters get separate tabs automatically (stages and light controllers are ignored), importing motions, outer parents (外部親), IK toggles, and camera.
  - Source models are located automatically via project paths, the project folder, and **Recent**; drag any missing `.pmx` onto the window to auto-assign by filename.
- **Add manually**: Click **`+`** in the **Person** card header to add tabs (`×` removes the active tab), then load motion, source, and target per character.
- **Convert & save**:
  - Assign a target model to every tab (or click **Same as source** to keep a model) and click **Convert**.
  - Floor travel scales uniformly to keep partner spacing intact; foot lift and hip height follow each character's build; hand contact and clipping avoidance account for the partner's body.
  - All settings apply globally except **Avoided materials…**, which is saved per character.
  - **Save VMD** exports one numbered `.vmd` per character. Outer parents bake into standard FK arms, requiring no outer-parent setup in MMD.

### Project Card Tools

The **Project** card (and **Save project…** after conversion) provides three `.pmm` workflows and **never overwrites original project files**:

1. **Converted project** (requires a `.pmm` motion or camera + completed conversion): Replaces dancers with target models and converted motions while keeping stages, lighting, and accessories intact. Choose **Whole project** or **Camera rig & dancers only**, and **Keep camera rig** or **Standard camera**.
2. **Merge camera rig** (requires a rigged `.pmm` in **Camera**): Imports the camera rig and camera into another `.pmm` without altering its contents. After single-character conversion, choose **Matched** or **Unchanged**.
3. **Fill camera follow**: Loading a camera `.vmd` in MMD clears bone-follow links. Bind the first following keyframe in MMD, save the `.pmm`, and open it here to fill **Unbound only** or **All like the first bound**.

**Binding table & `.emm`**: Remapped attachments list as **Attached / Original parent / New parent**; inspect and edit any orange **Auto-guessed; please verify** rows. A matching `.emm` (MME effect assignment) is updated and saved automatically (any unrelated existing `.emm` is backed up as `.bak` first).

> Note: Exported `.pmm` files have been verified by re-loading in MoAwase, not yet opened one-by-one in MMD. Inspect framing and outer-parent links in MMD before final use.

---

## 7. Keyframe Reduction & Limited Animation

### Keyframe Reduction

Retargeting outputs a **Full** version (keys on almost every frame; highest fidelity, larger file, harder to hand-edit). After conversion, open **Finishing → Keyframes** to generate a **Reduced** version without altering **Full**:

- **Tolerance (`2–40 mm`, default `8 mm`) & presets**: Select **Finest (`2 mm`)**, **Fine (`4 mm`)**, **Standard (`8 mm`)**, **Fewer (`15 mm`)**, or **Fewest (`30 mm`)**, or drag the slider, then click **Reduce**.
  - The value approximates wrist deviation (within 95% of frames); the head, torso, and resting hands stay tighter to prevent jitter, and planted feet remain grounded.
- **No re-conversion needed**: Adjust tolerance and click **Reduce again**; recently computed values turn the button into **Switch to this version** for instant switching. In same-model mode, already-sparse tracks retain their original keyframes and curves.

### Limited Animation (Stepped Poses)

Under **Finishing → Limited animation**, generate a **Held** version that holds poses for several frames like 2D animation. All bones and characters share one stepping timeline so feet and touching hands stay aligned; morphs and camera stay smooth:

| Style | Behavior & best use |
| --- | --- |
| **Balanced** (default) | Denser drawings during fast movement, longer holds when slow. Closest to original timing; general default. |
| **Even** | Fixed hold length per drawing for a steady stop-motion feel. |
| **Snappy** | Extends **Balanced** by dropping the fastest frames of each swing (**Omit** `2–8` frames, default `4`; ~`5` feels sharpest) for punchy hits and flicks. |
| **Pose to pose** | Holds the slowest key poses and keeps only minimal in-betweens; bold and rhythmic. |

- **Changes do not rebuild automatically**: Click **Hold again** to apply; recently computed settings turn the button into **Switch to this version** for instant recall. **Omit** appears only for **Snappy**.
- **Hold** (`2–12` frames) varies in meaning and default by style, with edits remembered separately:

  | Style | What **Hold** controls | Effect when raised | Default |
  | --- | --- | --- | --- |
  | Balanced | **Average** frames per drawing (sets total drawings; shorter in fast parts, longer in slow parts) | Fewer drawings, longer slow holds | `3` |
  | Even | **Exact** frames held per drawing | Stronger stepped feel | `3` |
  | Snappy | Average, like **Balanced** (**Omit** controls dropped swing frames separately) | Fewer drawings, choppier overall | `2` |
  | Pose to pose | **In-betweens** between poses only (key pose holds depend on the motion and are usually much longer) | Fewer in-betweens, closer to pose-to-pose jumps | `2` |

  For the first three styles at 30 fps, `2` frames ≈ 15 drawings/s and `3` frames = 10 drawings/s (close to traditional animation on threes). **Pose to pose** depends on the motion and omits the rate readout.
- **Reset**: Restores **Hold** and **Omit** for the current style only without switching styles.
- **Stepped physics**: Live MMD physics can jitter on sudden stepped stops. Record once under [Physics](#8-recording-physics--loading-in-mmd) and save physics while **Held** is selected so hair and skirts step in sync with the poses; recording order does not matter and no re-recording is needed.

---

## 8. Recording Physics & Loading in MMD

Under **Finishing → Physics**, bake Bullet simulation for hair, skirts, and ribbons into a standalone `.vmd`:

1. Complete motion conversion.
2. Click **Record physics** (typically 1–2 minutes for a full song across multiple CPU cores). Switching motion versions requires no re-recording.
3. Adjust **Tolerance** (`0–20 mm`, default `5 mm`; `0` keeps every frame) or pick **Finest (`1 mm`)**, **Fine (`2 mm`)**, **Standard (`5 mm`)**, **Fewer (`10 mm`)**, or **Fewest (`20 mm`)**, then click **Reduce physics again** without re-simulating (recent values show **Switch to this version**). Ignored by **Held**, which keys every drawing.
   - Physics simulates at 60 fps—same playback speed, smoother motion, and suited to 60 fps playback in MMD.
   - Across cuts and teleports, hair and skirts follow cleanly instead of flinging out (same in live preview).
   - **Gravity** (default `9.8`) and **Direction** (default X `0`, Y `-1`, Z `0`, downward) mirror MMD's gravity settings so values copy over directly:
     - Lower floats more, higher hangs heavier, `0` is weightless, negative inverts gravity.
     - Viewed from the front: `+X` right, `+Y` up, `+Z` away (e.g. X = `0.3` leans cloth right); only direction matters, not vector length.
     - Preview updates immediately; recorded physics requires **Record again**. MMD's gravity *noise* has no equivalent.
4. Check the preview and click **Save physics**. The status line notes the bone-naming mode (see [Section 9](#9-checking--fixing-bone-names)). If no bone needs a new name, the file works with your target model as is; otherwise it contains the new names and must be used with the renamed copy from **Save model copy**. Motion and physics reduce independently and mix freely:

   | Combination | Steps |
   | --- | --- |
   | Full motion + reduced physics | Select **Full** and click **Save VMD**; keep physics **Tolerance** and click **Save physics** |
   | Reduced motion + full physics | Select **Reduced** and click **Save VMD**; set physics **Tolerance** to `0` and save |
   | Held motion + synced held physics | Select **Held**, then save both VMD and physics |

5. **Load in MMD**: Load the converted dance `.vmd` first, return to **frame 0**, then drop the physics `.vmd` onto the same model.
   - Every recorded keyframe writes MMD's physics-off flag so loading it over the dance disables live physics on those bones alone, yielding repeatable playback and renders.

### Avoid moving cloth

Standard clipping avoidance cannot track physics-driven skirts or capes. Click **Finishing → Physics → Avoid moving cloth** to keep hands and arms clear of simulated cloth positions.

- Records physics automatically if not yet recorded; otherwise reuses the existing recording.
- Modifies arms only; body and feet remain identical. Hands resting on moving cloth do not jitter with it, at the trade-off of occasional slight penetration.
- Kept separately so **the regular result is never overwritten**. Switch between **Still cloth** and **Moving cloth** above Save (the active one is saved); recorded physics works with both.
- **Moving materials to avoid…** stores its own selection: skirts are enabled by default; wings, tails, and hair are excluded; unmodified materials inherit from **Target model**. After editing, click **Avoid cloth again** (regular results stay untouched).
- `Hands in cloth: 18 → 0 frames` beside the button compares before and after; legs clipping skirts are not handled.
- Works whether or not a model includes hand-to-skirt rigid-body collision; MoAwase never alters model physics parameters.

> **Important notes**
> - If the model contains bone names MMD cannot target in VMD, a notice stays at the lower left after recording until you export a renamed `.pmx` via **Save model copy**. Use that copy in MMD, and click **Save physics** again after changing naming modes or editing names.
> - **Verification status**: Physics recording has been verified against the file format and by re-loading inside MoAwase, **not yet tested inside MMD itself**. If any recorded bone still jitters or stays motionless in MMD, verify you loaded the renamed model copy and report the issue.

---

## 9. Checking & Fixing Bone Names

VMD limits bone names to **15 bytes (Shift-JIS)**. Bones that exceed 15 bytes, duplicate another name, are empty, contain non-Shift-JIS characters (such as simplified Chinese), or are garbled cannot receive VMD tracks (especially recorded physics) in MMD.

Open **Finishing → Physics → Check bone names** (available once a target model is loaded):

- **Keep meaning** (default): Preserves side markers and numbering while stripping redundant leading zeros (`HairFront_00_L_JNT` → `左HairFront_0`). Overlong names shorten in order until they fit:
  1. Remove underscores between words and before numbers: `里スカートA_10_0` → `里スカートA10_0`.
  2. Convert katakana to half-width: `外スカート1_0_10` → `外ｽｶｰﾄ1_0_10`.
  3. Trim characters from word ends (underscores between numbers always stay).

  Only names MMD cannot use are changed. Bones differing only in side or number form a group: if one exceeds the limit, the whole group updates consistently (marked **One like it is too long**). Simplified Chinese converts to Shift-JIS kanji, and common mojibake is repaired.
- **Match MMD Tools**: Produces the exact names of Blender MMD Tools 4.5.13 *"Fix Bone Issues"* for Blender round-tripping.
- Any **New name** in the table can be edited manually with live validation for empty, overlong, unsupported, or duplicate names.
- Click **Save model copy** to export a `.pmx` **byte-identical except for bone names**; the original model is never altered.
- **Save location**: Save in the **target model's original folder** so MMD resolves textures properly.

---

## 10. FAQ

**Q: How do I update MoAwase?**
Click **Check for updates** beside the version number at the bottom of the sidebar. When an update is found, review the notes and click **Update and reopen** to download, verify, and replace the binary while preserving settings and recent files (if unsaved results exist, save first, then click **Reopen**). MoAwase connects to GitHub only here and never uploads your files. If GitHub is unreachable, download the archive elsewhere and replace `MoAwase.exe` manually; if placed in a write-protected folder such as `Program Files`, move it first.

**Q: Can I stop a conversion halfway?**
Yes. During computation (converting, reducing, stepping, recording physics, or avoiding moving cloth), the lower-left main button becomes **Cancel**. Files and prior results stay untouched.

**Q: What if I close the window before saving?**
MoAwase prompts before closing. Opened motions, models, and projects are protected and can never be overwritten by a save.

**Q: "Most bones in this motion are missing from the source model"?**
Fewer than half of the VMD's bone tracks exist in the chosen **Source model**. Verify you selected the right source model (not an accessory or stage `.pmx`).

**Q: The model name under Motion turned orange ("differs from source")—is that an error?**
No, only a reminder. Edits, outfit swaps, or renamed variants of the same base body with matching bone structure normally convert fine.

**Q: "Not a PMX model" or "Missing required bones"?**
Only `.pmx` is supported—convert `.pmd` to `.pmx` in PmxEditor first. For missing bones, check the required standard Japanese bone names under [Model & Bone Requirements](#model--bone-requirements).

**Q: Hands still clip into a skirt or coat.**
Open **Settings → Hands → Avoided materials…**. If the garment is gray (wide skirts and loose outerwear are ignored by default), click to turn it **blue**, close, and click **Convert again**; increase **Cloth swing** if a very loose skirt still passes through. For physics-driven skirts or capes, use [Avoid moving cloth](#avoid-moving-cloth).

**Q: Hair or skirts clip through the body in preview or MMD.**
Conversion does not simulate physics; MMD handles it live by default. For a quick preview, enable **Physics** in **Result only**; to bake motion, see [Section 8](#8-recording-physics--loading-in-mmd). Judge final behavior in MMD.

**Q: Recorded physics VMD doesn't move anything in MMD.**
Usually caused by bone names over 15 Shift-JIS bytes or containing unsupported characters. Export a renamed copy via **Check bone names** ([Section 9](#9-checking--fixing-bone-names)), load that copy in MMD, then re-save and load the physics VMD.

**Q: Knees bend more than in the original dance.**
Models with high heels or shorter legs bend their knees more to keep soles planted. Lower **Tiptoe height** or adjust **Hip height** under [Feet & Hips](#feet--hips).

**Q: Why is the saved VMD larger than the original?**
The default **Full** version writes near-every-frame keys. Run **Finishing → Keyframes → Reduce** and save the **Reduced** version to shrink file size and key count (see [Keyframe Reduction](#keyframe-reduction)).

**Q: How do I reset saved settings and recent files?**
Close MoAwase and delete `%LOCALAPPDATA%\MoAwase`.

---

## 11. Known Limitations

- **Floor & prop poses**: Sitting, kneeling, lying down, and hand-to-floor contacts have no dedicated solver—only foot height is preserved (motions on chairs or elevated stages keep their original elevation).
- **Physics differences**: Conversion does not simulate physics; Bullet preview and recorded physics do not match MMD frame-for-frame.
- **Unretargeted tracks**: Keyframed skirt, hair, and accessory tracks are not retargeted; facial morphs match by name and morphs missing on the target are omitted.
- **Multi-character boundaries**: Only hand contact and avoidance against a partner's body are solved—not body-to-body collisions or standing on a partner. Extreme height differences (~2×) may prevent hands from reaching.
- **Chibi proportions**: Short-armed chibi models performing overhead reaches place arms beside the head rather than above it.
- **Standard-bone baking**: Aside from `全ての親`, `センター`, `グルーブ`, and IK targets, bones receive rotation only; translations applied to upper body or arms by helper bones do not transfer.
- **Camera & `.pmm` projects**:
  - Framing is solved for 16:9 (9:16 Portrait is preview-only). Physics-lagged camera rigs are simulated, but subtle handheld jitter does not match MMD frame-for-frame.
  - `.pmm` read/write supports MMD 9 format (`Polygon Movie maker 0002`) only.
  - Recorded physics VMDs and exported `.pmm` projects have not yet been comprehensively verified inside MMD.
- **Precision ceiling**: Automatic retargeting is built for rapid adaptation and cannot replace frame-by-frame manual polishing for a specific model.
