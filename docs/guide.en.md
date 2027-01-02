# MoAwase User Guide

[中文指南](guide.zh-CN.md) · [日本語ガイド](guide.ja.md) · [Back to README](../README.en.md)

MoAwase is a local MMD motion and camera retargeting tool. It adapts `.vmd`/`.pmm` motions, poses (`.vpd`), and cameras created for a source model so that they fit your target model naturally. This guide walks through file preparation, a first conversion, and every advanced feature in order.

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

A standard conversion takes 3 files (expression, camera, and music are optional):

| File | Format | Purpose |
| --- | --- | --- |
| **Motion** | `.vmd`, `.vpd`, or `.pmm` | A character motion, pose file, or MMD project containing dancers and a camera |
| **Source model** | `.pmx` | The model the motion was originally made for; it sets the reference for floor height, leg length, and hand contacts |
| **Target model** | `.pmx` | The model you want to dance this motion |
| **Expression** (optional) | `.vmd` | Replaces the motion's built-in expression; can be split into expression, lip sync, and gaze files. Located in the **Person** card (see [Expression](#expression)) |
| **Camera** (optional) | `.vmd` or `.pmm` | Reframed to match the target model's proportions |
| **Music** (optional) | `.wav`, `.mp3`, `.ogg`, `.opus`, `.flac`, `.m4a`, `.aac` | Plays in preview for beat sync only; it is never written into saved files |

### Model & Bone Requirements

- **`.pmx` models only**: If your model is a legacy `.pmd`, open it in PmxEditor and save it as `.pmx` first.
- **Standard Japanese bone names**: Every model must include at least these bones, or it cannot be loaded:
  - Torso and head: `センター` (or `Center`), `下半身`, `上半身`, `頭`
  - Legs and feet: `左/右足`, `左/右ひざ`, `左/右足首`
  - Arms and hands: `左/右腕`, `左/右ひじ`, `左/右手首`
- **Finger bones**: If either the source or target model is missing standard finger bones, MoAwase still converts the motion, but it skips hand contact placement and shows *"One model is missing finger bones, so hand contact is skipped."*

### Picking the Source Model (and What If You Don't Have It?)

- **Check the model name stored in the VMD**: After you load a `.vmd`, the **Motion** box displays the **Made for** model name saved inside the file. If that name differs from your chosen source model, the text turns orange as a reminder. If a matching model is already in **Recent**, a one-click button appears in the **Source model** box.
- **Skeleton-only models** (such as `VMDサイジング用ボーン` bundled with many distributions): You can use one directly as the source model. MoAwase estimates the soles, body surfaces, and head height from average proportions, and draws only the skeleton in the preview. Because the body shape is estimated, hand contacts on the body may be off by a few centimeters.
- **When you cannot find the source model**: Load the **Motion** and **Target model** first, then click **Estimate source by height** in the **Source model** box. If another source model is already loaded, remove it with the `×` button in its upper-right corner first. Use the slider to set a height close to the original model (`80–220 cm`, default `158 cm`); the closer the height, the more accurate your stride and hand placement will be.

---

## 2. Your First Conversion Step by Step

### 1. Launch MoAwase

- Extract the zip archive and double-click `MoAwase.exe` (64-bit Windows 10 or 11, no installation required). MoAwase stays offline unless you click **Check for updates**.
  - Because the program has no commercial digital signature, Windows SmartScreen may warn *Windows protected your PC* on first launch. Click **More info** → **Run anyway**.
  - If Windows reports that Microsoft WebView2 is missing (Windows 11 usually includes it), follow the prompt to install it and reopen MoAwase.

> Settings and recent files are stored in `%LOCALAPPDATA%\MoAwase`. Deleting that folder resets MoAwase to its defaults.

### 2. Drop Your Files

- Drag the motion, source `.pmx`, target `.pmx`, and any optional expression, camera, or music files into the window together.
- When you drop two `.pmx` files at once, MoAwase checks them against the model name stored in the motion. A matching model goes into **Source model** and the other goes into **Target model**; if neither matches, they are assigned in the order you dropped them.
- Check the **Person** card on the left to make sure **Source model** and **Target model** are not swapped. If they are, click **Change** or pick the right one from **Recent**.

### 3. Convert & Inspect

- Click **Convert** in the lower-left corner. A typical 3-minute dance takes about 10–30 seconds.
- When conversion finishes, three synchronized viewports appear on the right: **Source**, **Retargeted**, and **Direct**. Press `Space` to play and inspect foot grounding and hand clearance.

### 4. Save & Load in MMD

- **For direct rendering**: Keep the default **Full** version for maximum fidelity and click **Save VMD**.
- **For further hand-editing in MMD**: Open **Finishing → Keyframes**, pick a preset (such as **Standard**), and click **Reduce**. Once the preview switches to **Reduced**, click **Save VMD**.
  - **The version buttons above Save let you switch between Full, Reduced, and Held at any time, and show each version's keyframe count and file size. Whichever version you are previewing is the one that gets saved.**
- Open MMD, load and select your target model, make sure the timeline is on **frame 0**, and drag the saved `.vmd` onto the model. Clearing any old motion data on the model first is recommended.

### Converting Poses (`.vpd`)

- Drop one or more `.vpd` files into **Motion**, choose your source and target models, and click **Convert**. Pose files record their original model name as well.
- Each pose occupies 1 frame, and you can step through them with `‹` `›` or the left/right arrow keys. Poses are independent and do not affect one another.
- Click **Save VPD** to export each pose as its own `pose_target.vpd` file. You only choose the output folder once; the rest save into the same folder, with numbers added automatically on name conflicts so nothing is overwritten.
- If a pose moves only the fingers or one arm, the exported file contains only those bones and leaves the rest of the model untouched.
- Keyframe reduction, limited animation, physics recording, and checks apply only to motions and stay greyed out for poses.

> **Recent files**: MoAwase remembers the 30 most recent entries for each file type (models, motions, expressions, cameras, camera rigs, and music). It stores only file paths and reads the latest file from disk each time. Any edits you make in **Avoided materials…** are saved per model automatically.

---

## 3. Options & When to Tune Them

The left sidebar contains five collapsible cards: **Person**, **Camera**, **Project**, **Settings**, and **Finishing**. **Finishing** holds keyframes, physics, and limited animation; it is used after conversion and applies to all characters at once in multi-character scenes. Collapsed cards summarize what is inside, and unavailable controls turn grey while showing what is missing. Modified sections display a marker beside their title and a **Reset** button; your settings and card open/closed states are saved automatically.

> **Which changes require converting again?**
> - Changing any option under **Hands** or **Feet & hips** requires clicking **Convert again** to take effect. If you change an option back to its previous value, the earlier result is restored immediately.
> - Changes to **Expression**, **Bones**, **Framing & keys**, **Keyframes**, **Limited animation**, or **Physics** tolerance do not require converting again.
> - If you add or replace a camera after conversion, the main button becomes **Match camera**, which recalculates only the camera and leaves the motion unchanged.

### Expression

By default, the preview plays the expression stored in the motion file. To use a different expression, drop the expression `.vmd` onto the window, or load it under **Expression** in the **Person** card. There are three slots, and you can fill just one or two of them:

- **Expression**: Blinks, brows, blushes, and so on. If the file also contains lip sync or gaze, those are used too.
- **Lip sync**: A separate lip sync file.
- **Gaze**: A separate gaze file, meaning rotations of `両目`, `左目`, and `右目`.

MoAwase places each file in the right slot based on its contents, and you can drop several files at once. When **Lip sync** or **Gaze** holds a file, the lip sync or gaze inside the **Expression** file is no longer used. In multi-character scenes, each dancer can have separate files.

| Option | Default | What it does |
| --- | --- | --- |
| **Replace: All / Same name** | All | In the parts being replaced, **All** keeps nothing from the motion and uses only the files. **Same name** also follows the files but keeps any of the motion's morphs that they do not contain. |
| **Keep face** | Automatic | Keeps the motion's own morphs other than lip sync. |
| **Keep lip sync** | Automatic | Keeps the motion's own `あ い う え お ん` lip sync. |
| **Keep gaze** | Automatic | Keeps the motion's own `両目`, `左目`, and `右目` rotations. |
| **Gaze range** | 100% | How far the eyes turn; works without an expression file too. 100% matches it to both models, and 0% looks straight ahead. |

- **The Keep switches follow your files**: Parts missing from the files stay as in the motion, and their switch turns on automatically. Parts missing from the motion come from the files, and their switch stays off. In both cases the switch is greyed out; you can choose only when both sides have that part, and the files are used by default.
- Adding, removing, or replacing expression files, or changing these options, after a conversion takes effect right away without converting again. Click `×` to restore the motion's original expression.
- Replacement covers all morphs, plus the rotation of the `両目`, `左目`, and `右目` bones. If any of these eye bones turns in the file, all three are replaced together.
- Morphs are matched by name. Morphs missing from the target model are skipped; the box shows how many are missing, and hovering over it lists their names.
- If the expression file is longer than the motion, it is trimmed where the motion ends.
- **Swapping expressions on the same model**: Click **Same as source** in **Target model**, load the expression file, and convert. All body keyframes remain untouched.
- Eyes turn at different rates from model to model, and irises and eye openings differ in size, so the same `両目` keyframes can look too far or not far enough. Conversion adjusts them so the iris travels the same share of the eye as in the source motion.
- On some models `両目` is driven by another bone such as `両目調整`. The eye keyframes are then written to the first bone in that chain.

#### Expression strength

The same morph keyframes can close the eyes too far, open them too wide, or move the brows too much or too little on another model. Conversion adjusts them so the eyelids, brows, and mouth move as far as in the source motion. Eyes that were closed still close completely, even when several morphs close them together.

To fine-tune the result, click **Adjust expressions** after converting. The window lists the morphs the motion uses, grouped as in MMD: eyes, brows, mouth, and others.

- Drag a group's slider to adjust the whole group, or a morph's slider to adjust just that one. The two multiply. Double-click a slider to return to 100%.
- Click a morph's name to jump to the frame where it is strongest and zoom the preview in on the face.
- Changes take effect right away without converting again. Closed eyes stay closed.
- To turn off the automatic adjustment, clear **Match to the model**.
- Changing the target model clears these adjustments.

### Hands

| Option | Range / Default | What it does & when to adjust |
| --- | --- | --- |
| **Keep contact** | Toggle / On | Keeps hand-to-body, face-touch, hip-rest, clasped-hand, heart, and fingertip contacts at matching spots on the target model. Turn it off if a gesture looks strained; doing so does not affect clipping avoidance. |
| **Avoid clipping** | Toggle / On | Automatically pushes hands, forearms, and elbows outward when they sink into the body or clothing. It works independently of **Keep contact**. |
| **Chibi head** | Toggle / Automatic | Reduces head nodding and tilting on large-headed models so the head does not clip into the shoulders or chest. It turns on automatically for chibi models, and you can override it manually; requires **Avoid clipping**. |
| **Avoided materials…** | Dialog | Opens a 3D window where you can inspect and customize materials and arm clearance settings (explained below). |
| **Allowed depth** | `0–10 cm` (step `0.5`) / `0 cm` | Lets hands and forearms sink up to this depth before pushing them out (requires **Avoid clipping**). Raise it to `2–5 cm` if arms get pushed too far away from the original pose. |
| **Arm spread** | `-10°` to `+30°` / `0°` | Rotates hanging arms outward around the chest's front-back axis (negative pulls inward) without affecting raised arms. Use it to create room for puffy skirts, puff sleeves, or bulky coats; it runs before contact and clipping avoidance. |
| **Finger spacing** | By bones (default) / By gaps | **By bones** matches the source model's finger bone spacing and suits most models. If thicker target fingers intersect each other, try **By gaps**. |

> Same-hand thumb-to-finger pinches are unaffected by **Keep contact** and always align. Thumbs also always use **By bones**; if the source model has very thin fingers, **By gaps** may spread fingers wider than expected.

#### Using the "Materials to avoid" Dialog

Click **Avoided materials…** to open the 3D material inspector. Use the top toolbar to switch between **Target model**, **Target · physics**, and **Source model**, as well as **Front**, **Side**, and **Back** views. Surface colors mean:

- **Orange** (non-selectable): Parts that actively give way—hands, elbow spheres, forearms, and the elbow-side portion of the upper arm—drawn at the exact thickness used for solving.
- **Green (Avoid & contact)**: Body and close-fitting clothes. Hands avoid these surfaces and can also touch them when **Keep contact** is on; self-clipping of these surfaces is not solved.
- **Blue (Avoid only)**: Skirts, ribbons, and moving cloth. Hands and forearms are pushed out when they penetrate these surfaces, but **Keep contact** will not pull hands onto them.
- **Purple (Treat as body — arm pieces only)**: Manual only; never selected automatically.
  - Marking a sleeve purple does two things: the opposite hand can rest on it, and the sleeve's thickness is included in the upper- and forearm radius so the sleeve avoids sinking into the torso (relaxed when both hands clasp).
  - Use this when detached sleeves clip into the torso. Because thick sleeves push elbows out farther, enable it only where needed.
- **Gray (Ignore)**: Loose or swinging parts ignored by default, such as puffy skirts, capes, backpacks, physics hair, wide sleeves, and hidden materials.

Duplicate faces drawn in the same spot (often named like "hair+") are merged into the underlying material and listed as "with hair+". Transparent parts of a texture are hidden and allow clicks to pass through.

**Common adjustments**:

- **Change a material's color**: Click a surface on the 3D model or click its entry in the right-hand list. If one material spans both the torso and sleeves, MoAwase splits it automatically into close-to-body, arm, loose/wide, and loose/wide sleeve pieces so you can adjust them separately (for example, turning off only coat sleeves).
- **See layers hidden under outerwear**: Click **Show** beside a material in the list to hide outer clothing temporarily.
- **Cloth swing** (`0–40 cm`, default `16 cm`): Sets the maximum swing distance within which physics cloth still counts as close-fitting.
  - Raising this value classifies more physics clothing as close-fitting.
  - When you manually mark a wide skirt blue, skirts swinging within this limit (such as dresses with petticoats) block hands completely; cloth swinging farther than this limit pushes hands out at most about `5 cm` from the body.
- **Elbow sphere** (`0–15 cm`, sized automatically from the model's elbow): Keeps the orange elbow sphere out of the torso without moving the hand. Raise it if bulky sleeves cause the elbow to rub the body, lower it if elbows flare out too far, or set it to `0 cm` to disable elbow avoidance.
- **Upper arm length** (`0–100%`, default `50%`): Controls how much of the upper arm, measured from the elbow toward the shoulder, stays out of the torso. On models with a broad or large chest where upper arms clip easily, try around `70%`; closer to the shoulder there is little room to move. Setting it to `0%` disables upper-arm avoidance.
- **Upper arm radius / Forearm radius** (`0–15 cm`): Sets the clearance thickness of the arms. The default matches the bare arm itself, excluding coats and sleeves (the upper arm is usually slightly thicker than the forearm).
  - When to adjust: Raise these values if the arms stay too close or sleeves clip into the body; lower them if the arms are pushed too wide.
  - What they avoid: The upper arm avoids the torso and head, while the forearm also avoids skirts.
  - Whether the hand moves: When the hand is free in the air, the arm moves outward while keeping the forearm's orientation, and the hand moves along (up to about `30°`). When the hand touches the body or face, only the elbow swivels and the hand stays put. To keep hands from moving at all, set **Upper arm length** to `0%`.
- **Straight arms and original contacts**: Nearly straight arms cannot clear by swiveling the elbow, so the whole arm opens outward and the hand moves with it, except when both hands are close together. Parts that already touch the body in the source motion are allowed to stay in contact.
- **Target · physics**: This tab is used exclusively by [Avoid moving cloth](#avoid-moving-cloth).
- If you want to undo your edits on the current model, click **Reset auto-detect**.

### Feet & Hips

| Option | Range / Default | What it does & when to adjust |
| --- | --- | --- |
| **Limit ankle twist** | Toggle / On | Gently pulls back ankle twisting or rolling that goes beyond human range while leaving normal movement unchanged. Sitting and cross-legged poses often look awkward on models with bare ankles; turn this off if you want to follow the source motion strictly. |
| **Tiptoe height** | `40%–130%` (step `5%`) / `100%` | Scales how high the dancer rises onto tiptoes. High-heeled models have less ankle margin, so lower this to `60%–85%` if heels lift too far or knees bend too much; raise it slightly if flat shoes do not lift enough. |
| **Hip height** | `-10` to `+10 cm` (step `0.5`) / `0 cm` | Raises or lowers the hips while keeping both feet in place. Lowering bends the knees deeper, while raising stops once the legs straighten. |
| **Stride** | `70%–120%` (step `1%`) / `100%` | Scales floor travel distance. Travel is already scaled by leg length so `100%` matches the target model's proportions; adjust only to fit a small stage or widen movement. |

> When **Limit ankle twist** is on, feet planted on the floor are eased less so the soles do not twist in place. Rigid shoes whose toes cannot bend automatically pivot on their tips when rising onto tiptoes.

### Bones (Adjustable After Conversion Without Re-Retargeting)

These options change only which bones drive the motion; the visual pose stays the same:

- **Standard bones only**: Available only when the source and target are the same model (cross-model retargeting already outputs standard bones only). When enabled, MoAwase bakes helper bones, control bones, grants (付与親), outer parents (外部親), and bone morphs into standard and semi-standard bones (`全ての親`, `センター`, `グルーブ`, `腰`, `上半身/2/3`, `首`, `頭`, `下半身`, `肩/肩P`, `腕/腕捩/ひじ/手捩/手首`, fingers, `両目/左目/右目`, `足IK親/足ＩＫ/つま先ＩＫ/足D/ひざD/足首D/足先EX`), dropping helper tracks and those bone morphs to produce a portable VMD.
- **Legs (As is / IK / FK)**: Converts between `足ＩＫ`/`つま先ＩＫ` control and pure joint rotations (FK, automatically turning leg IK off).
- **Arms (As is / IK / FK)**: Available only when the target model has arm IK bones; converts between arm IK and FK.

> **Processing a motion without switching models**: Load your motion and source model, then click **Same as source** in the **Target model** box. You can then run keyframe reduction, standard-bone baking, IK/FK conversion, or camera matching on its own.

---

## 4. Preview, Comparison & Checks

### Viewport & Playback Controls

By default, the right side shows three synchronized panes from left to right: **Source (gray)**, **Retargeted (green)**, and **Direct (orange)**. Dragging any pane rotates all three together. In normal views, the character stays centered while the floor grid moves underneath to show travel.

- **Left drag**: Orbit ｜ **Scroll**: Zoom ｜ **Right drag**: Pan
- **`Space`**: Play / Pause ｜ **`←` / `→`**: Step 1 frame ｜ **`Shift + ←` / `→`**: Step 10 frames
- Preview playback interpolates between frames at your monitor's refresh rate (except across cuts). Exported files are not affected.
- Drag the timeline to scrub, or hover over it to inspect timestamps and frame numbers. You can also type a frame number directly to jump, or choose `1×`, `0.5×`, or `0.25×` speed (music slows down in sync).

### Music Sync

Choose or drop an audio file into the **Music** bar below the timeline to preview beat alignment. Audio is never written into saved files, and changing the track requires no re-conversion. When you load a `.pmm` project, MoAwase loads its audio automatically if the file exists at the project's path or beside the `.pmm`, without replacing music you chose yourself. If the audio and dance are out of sync, set **Delay** (in seconds): use a positive number if the music starts too early, or a negative number if it starts too late.

### Top Toolbar

- **Figure toggles**: Click **Source**, **Retargeted**, or **Direct** at the top left to show or hide each pane individually. Click **Result only** to focus on the converted model alone, and click it again to restore all three panes.
- **Guides**: Toggles the height ruler, wrist heights, hand trails, and floor-contact rings.
  - **Contact rings**: A **solid** ring (with forefoot/heel pads) means the foot is planted within `4 mm` of the floor; a **dashed** ring means the foot is airborne (fading as it rises, hidden above `150 mm`); an **orange** ring means the foot sinks more than `6 mm` below the floor. Zooming in or switching to **Feet** view displays exact millimeter values.
- **Views**: Switch between `Front`, `Side`, `Feet`, and `Camera` (enabled once a camera is loaded).

### Look and physics

Shading, outlines, and **Follow** apply to every character on screen. **Physics**, **Recorded**, and **Reset** appear in **Result only** view. Once physics has been recorded, the physics toggle also appears when viewing side-by-side with the source model, but it plays only the recorded result and does not run live simulation.

- **Follow**: On by default so the camera tracks the dancer. Turn it off to lock the view in place and inspect floor travel (not used in Camera view).
- **Physics**: Simulates hair and skirts live with Bullet. Because it is demanding on the CPU, it is off by default, and you can toggle it during playback. After you record physics, it turns on automatically to play the recording; turning it off hides both live and recorded physics.
- **Recorded**: Available after physics is recorded. Turn it on to play the recorded physics, or turn it off in **Result only** view to run live simulation and compare the two.
- **Reset**: Resets all rigid bodies back to their bones so they settle again, just like MMD's physics reset. Click it if cloth snags or flips after jumping frames; it is disabled while physics is off or while a recording is playing.
- **Shading**: Choose `Clay`, `Monochrome` (texture brightness in one tone), or `Full color` (original textures). Shadows, toon maps, and sphere maps are not drawn; supported formats are png, jpg, bmp, tga, gif, and webp (unreadable formats such as dds fall back to material color).
- **Outline** (unavailable in `Clay`): `0–2 px` (default `0.5`). Drawn only on materials with the PMX edge flag enabled; slide all the way left to turn off.

### Checks Panel

Click **Checks** at the right end of the playback bar to expand it (collapsed by default):

- **Left / Right foot curves**: Plots sole height above the floor (`±60 mm`) during the source motion's planted intervals, comparing **Direct** (orange) against **Retargeted** (green). Click or drag anywhere on the graph to jump to that frame.
- **Metrics table**: Compares **Direct** and **Retargeted** across five metrics—**Max float** (`mm`), **Max floor sink** (`mm`), **Sliding steps** (slides over `25 mm` / total planted holds), **Hands in body** (frames deeper than `10 mm`), and **Framing error** (`%`, shown when a camera is loaded).

---

## 5. Camera Matching & Camera Rigs

Drop a camera `.vmd` or a `.pmm` project containing a camera into the window, and MoAwase will recognize it automatically.

### How Matching Works

- By default, MoAwase **changes only the camera's target position and distance**. Rotation, field of view (FOV), interpolation curves, keyframe timing, and all other bytes in the file stay untouched.
- Every-frame and every-2nd-frame cameras do not gain extra shake, and cuts stay crisp.
- When the target model is taller than the source model, wide shots do not pull back indefinitely, preventing the camera from passing outside stage walls.
- Head height is normally unaffected by ahoge or hat brims. If an entire large hat is weighted to the `頭` bone and makes the dancer look too small in frame, adjust **Figure size**.

### Framing & Camera Keyframes

After conversion, switch to **Camera** view. You can preview in `Stacked` (16:9), `Side by side` (16:9), or `Portrait` (9:16 side-by-side) layouts; framing itself is always solved for 16:9.

- **Figure size** (`50%–150%`, default `100%`): Lower values pull the camera back so tall hats or long props fit inside the frame. The preview updates live as you drag and re-solves cleanly when you release, without affecting character motion.
- **Camera height** (`-20%` to `+20%`, default `0%`): Dragging right shifts framing upward and adds headroom above the character (measured as a percentage of frame height).
- **Keyframes** (`As is` / `Reduced` / `Fewest`): Reduces dense keyframes from every-frame cameras or baked camera rigs with almost no visible change, keeping cuts crisp and adding no shake. Already-sparse cameras remain unchanged.

### Camera Made for Another Model or Motion

Expand **Camera made for another model or motion?** at the bottom of the **Camera** card (available in single-character mode):

- Load the original **Camera model** and/or **Camera motion** that the camera was created for. You only need to fill in whichever one differs.
- **Matching a camera to an already-polished motion**: Load the polished motion in **Motion**, click **Same as source** in **Target model**, and put the camera's original model or motion below. Click **Reduce keyframes & match camera**, then save only the camera with **Save camera**.

### Camera Rigs (Bone-Following Cameras)

When a `.pmm` camera follows a camera rig (such as `カメラ用IKボーン` or `水平遅延追従IKカメラボーン`):

- MoAwase detects the rig and its follow links automatically. If a `.pmm` contains only a camera rig and no dancers, dropping it fills only the **Camera** card and leaves your loaded characters untouched.
- If the interface displays `Needs xxx.pmx`, drag that rig `.pmx` into the window.
- After conversion, clicking **Save camera** exports a matched standard camera `.vmd`. If you want to keep the camera rig editable, use **Save project…** under [Project Card Tools](#project-card-tools).

---

## 6. Multi-Character Motions & MMD Projects (.pmm)

### Multi-Character Retargeting

- **Load from a `.pmm` project**: Drop a multi-character `.pmm` into **Motion**. MoAwase detects the dancing characters automatically and creates a tab for each (ignoring stages and light controllers), importing their motions, outer parents (外部親), IK toggles, and camera together.
  - MoAwase searches for source models automatically in the project's paths, the project folder, and **Recent**. For any model not found, drop its `.pmx` onto the window and it will be matched by filename.
- **Add characters manually**: Click **`+`** in the upper-right corner of the **Person** card to add a tab, then load a motion, source model, and target model for each dancer. Click **`×`** to remove the current character.
- **Convert and save**:
  - Assign a target model to every tab, then click **Convert**. If a dancer does not need a model swap, click **Same as source** on that tab.
  - Floor travel scales uniformly for everyone so partners stay at the right distance. Foot lifts and hip height follow each character's own build, and hand contact and clipping avoidance take the partner's body into account.
  - All settings apply globally except **Avoided materials…**, which is configured and saved per character.
  - Clicking **Save VMD** saves one numbered `.vmd` per character. Outer-parent effects are baked into standard FK arms, so you do not need to rebind outer parents in MMD.

### Project Card Tools

The **Project** card on the left (and **Save project…** after conversion) offers three `.pmm` export workflows and **never overwrites your original project files**:

1. **Converted project** (available after converting a `.pmm` motion or camera): Replaces the dancers in the original project with your target models and converted motions while leaving stages, lights, and accessories untouched. Choose **Whole project** or **Camera rig & dancers only**, and either **Keep camera rig** or **Standard camera**.
2. **Merge camera rig** (available when **Camera** holds a `.pmm` with a camera rig): Copies the camera rig and camera into another existing `.pmm` project without changing what is already there. After a single-character conversion, you can import either the **Matched** camera or keep it **Unchanged**.
3. **Fill camera follow**: Loading a camera `.vmd` in MMD clears bone-follow bindings on every keyframe. In MMD, bind the first keyframe that should follow a bone and save the `.pmm`; then open that project here to fill **Unbound only** or **All like the first bound**.

**Binding table & `.emm` effects**: At the bottom of the dialog, each remapped attachment is listed under **Attached / Original parent / New parent**. Check any orange rows marked **Auto-guessed; please verify** and adjust them if needed. MoAwase updates and saves the matching `.emm` (MME effect assignment) automatically, backing up any unrelated existing `.emm` as `.bak` first.

> Note: Exported `.pmm` projects have been verified by reading them back into MoAwase, not yet opened one-by-one in MMD. Check framing and outer-parent bindings in MMD the first time you use one.

---

## 7. Keyframe Reduction & Limited Animation

### Keyframe Reduction

Conversion produces a **Full** version with keyframes on almost every frame. It has the highest accuracy, but the file is larger and harder to hand-edit in MMD. After conversion, open **Finishing → Keyframes** to build a **Reduced** version without touching **Full**.

- **Tolerance (`2–40 mm`, default `8 mm`) and presets**: Pick a preset—**Finest** (`2 mm`), **Fine** (`4 mm`), **Standard** (`8 mm`), **Fewer** (`15 mm`), or **Fewest** (`30 mm`)—or drag the slider, then click **Reduce**.
  - This number is roughly how far the wrists may deviate; 95% of frames stay within it. The head, torso, and resting hands are kept tighter to avoid jitter, and planted feet remain grounded.
- **No need to convert again**: After changing tolerance, click **Reduce again**. If you return to a value you computed recently, the button changes to **Switch to this version** and switches immediately without recalculating. In same-model reduction-only mode, tracks that are already sparse keep their original keyframes and curves.

### Limited Animation (Stepped Poses)

Under **Finishing → Limited animation**, you can generate a **Held** version that holds each pose for several frames like 2D hand-drawn animation. All bones and characters share one stepping timeline so feet and touching hands never drift apart, while facial morphs and the camera stay smooth.

| Style | Behavior & best use |
| --- | --- |
| **Balanced** (default) | Uses more drawings during fast movement and longer holds when slow. Closest to the original timing and a good everyday default. |
| **Even** | Holds every drawing for the exact same number of frames for a steady stop-motion look. |
| **Snappy** | Builds on **Balanced** by omitting the fastest frames of each swing, giving punchy starts and stops for hits and arm flicks. |
| **Pose to pose** | Finds the slowest key poses and holds them as long as possible with only a few in-betweens; bold and rhythmic. |

> The **Omit** slider (`2–8` frames, default `4`; around `5` feels sharpest) appears only when **Snappy** is selected.

- **Changing settings does not rebuild right away**: The button turns into **Hold again**, and nothing is recalculated until you click it. For recently computed settings, the button becomes **Switch to this version** for an instant switch.
- **Hold** (`2–12` frames) controls something different in each style, so each style has its own default and remembers your changes separately:

  | Style | What **Hold** controls | Effect when raised | Default |
  | --- | --- | --- | --- |
  | Balanced | The **average** frames per drawing (sets total drawings; fast parts are held shorter, slow parts longer) | Fewer drawings, longer holds in slow parts | `3` |
  | Even | **Exactly** how many frames every drawing is held | Stronger stepped feel | `3` |
  | Snappy | An average, like **Balanced**; dropped swing frames are controlled separately by **Omit** | Fewer drawings, choppier overall | `2` |
  | Pose to pose | Only the **in-betweens** between two poses; key pose holds depend on the motion and are usually much longer | Fewer in-betweens, closer to jumping straight from pose to pose | `2` |

  For the first three styles at 30 fps, `2` frames gives about 15 drawings/s and `3` frames gives 10 drawings/s (close to traditional animation on threes). Because **Pose to pose** depends on the motion, no rate is shown beside the button.
- **Reset**: Restores **Hold** and **Omit** for the current style only without changing the style.
- **Stepping physics together**: Playing a stepped motion with live MMD physics can make hair and skirts jitter on sudden stops. Record physics once under [Physics](#8-recording-physics--loading-in-mmd), then switch to **Held** and save physics so hair and skirts stop and move in sync with the poses. Recording order does not matter and you do not need to record twice.

---

## 8. Recording Physics & Loading in MMD

Under **Finishing → Physics**, MoAwase uses Bullet physics to bake hair, skirt, and ribbon motion into a separate `.vmd` file:

1. Finish converting the motion first.
2. Click **Record physics**. Simulation time depends on motion length and the model's rigid body count; a full song typically takes 1–2 minutes across multiple CPU cores. Switching motion versions afterward does not require recording again.
3. After recording, you can adjust **Tolerance** (`0–20 mm`, default `5 mm`; `0` keeps every frame) or pick a preset—**Finest** (`1 mm`), **Fine** (`2 mm`), **Standard** (`5 mm`), **Fewer** (`10 mm`), or **Fewest** (`20 mm`)—then click **Reduce physics again** without re-simulating. Recently computed values show **Switch to this version**. The **Held** version ignores this slider because it places one key per drawing.
   - **60 fps simulation**: Physics simulates at 60 frames per second. Playback speed stays identical to the dance, motion looks smoother, and it is suited to 60 fps playback in MMD.
   - **Cuts and teleports**: Across camera cuts or teleports, hair and skirts move cleanly with the dancer instead of flinging out (live preview behaves the same way).
   - **Gravity settings**: **Gravity** (default `9.8`) and **Direction** (default X `0`, Y `-1`, Z `0`, pointing down) match the two settings in MMD's gravity dialog so you can copy values straight over.
     - Lower values float more, higher values hang heavier, `0` is weightless, and negative values invert gravity.
     - Seen from the front, +X is right, +Y is up, and +Z is away from you (for example, setting X to `0.3` leans hair and skirts to the right). Only the direction counts, not the length of the vector.
     - The preview updates immediately; to apply new gravity values to recorded physics, click **Record again**. MMD's gravity *noise* has no equivalent here.
4. Check the recording in the preview, then click **Save physics** in the lower-left corner.
   - After saving, the status line shows which bone-naming mode the file uses (see [Section 9](#9-checking--fixing-bone-names)). If no bone needs renaming, the physics file works with your target model as is. If any bones were renamed, the file uses the new names and must be paired with the renamed copy from **Save model copy**.
   - Physics and dance motion are separate files reduced independently, so you can mix any combination:

   | Combination | Steps |
   | --- | --- |
   | Full motion + reduced physics | Switch to **Full** and click **Save VMD**; keep your physics **Tolerance** and click **Save physics** |
   | Reduced motion + full physics | Switch to **Reduced** and click **Save VMD**; set physics **Tolerance** to `0` and save physics |
   | Held motion + synced held physics | Switch to **Held**, then save both VMD and physics |

5. **Load in MMD**: Load your converted dance `.vmd` first, move the timeline back to **frame 0**, and drop the physics `.vmd` onto the same model.
   - Every recorded keyframe writes MMD's physics-off marker, so loading it over the dance disables live MMD physics only on those recorded bones and makes every playback and render identical.

### Avoid moving cloth

Because physics carries skirts and capes around, standard clipping avoidance does not know where they are on each frame. Click **Finishing → Physics → Avoid moving cloth** so hands and arms stay clear of where the cloth actually moves.

- If you have not recorded physics yet, MoAwase records it automatically; otherwise it reuses your existing recording.
- Only the arms change; the body and feet stay the same. A hand resting on moving cloth will not tremble with it, at the price of occasionally sinking in slightly.
- The result is saved separately, so **your regular result is never overwritten**. Switch between **Still cloth** and **Moving cloth** above the Save button—whichever one you preview is the one you save. Saved physics works with both.
- **Moving materials to avoid…** has its own separate selection: skirts are enabled by default while wings, tails, and hair are excluded, and any materials you do not change follow the **Target model** page. After editing, click **Avoid cloth again**; your regular result stays unaffected.
- `Hands in cloth: 18 → 0 frames` beside the button compares before and after. Legs passing through a skirt are not handled.
- Some models have hands that push skirts away, while other authors omit that collision so skirts do not shake. Both work, and MoAwase never changes a model's physics settings.

> **Important notes**
> - If your target model contains bone names that MMD cannot read in VMD, a notice stays in the lower-left corner after recording until you export a renamed `.pmx` with **Save model copy**. Load that renamed copy in MMD, and click **Save physics** again if you switch naming modes or edit bone names.
> - **Verification status**: Physics recording has been verified against the file format and by reading it back inside MoAwase, but **it has not yet been opened and tested inside MMD itself**. If any recorded bone still jitters or stays motionless in MMD, make sure you are using the renamed model copy and please report what happened.

---

## 9. Checking & Fixing Bone Names

The VMD format limits each bone name to **15 bytes (Shift-JIS)**. If your target model has bones over 15 bytes, duplicate names, empty names, non-Shift-JIS characters (such as simplified Chinese), or garbled encoding, MMD cannot bind VMD tracks—especially recorded physics—to those bones.

Once a target model is loaded, open **Finishing → Physics → Check bone names**:

- **Keep meaning** (default): Preserves side markers and numbering while stripping needless leading zeros (for example, `HairFront_00_L_JNT` → `HairFront_0_L`). Sides follow the original name: `左` / `右` stay as they are, `L` / `R` stay in place, and `Left` / `Right` are shortened to `L` / `R`. If a name is still too long, MoAwase shortens it in this order and stops as soon as it fits:
  1. Remove underscores between words and before numbers: `里スカートA_10_0` → `里スカートA10_0`.
  2. Convert katakana to half-width: `外スカート1_0_10` → `外ｽｶｰﾄ1_0_10`.
  3. Trim characters from word ends (underscores between numbers always stay).

  Only names that MMD cannot use are changed. Bones that differ only in side or number belong to one group: if even one is too long, the whole group updates together so their names stay consistent (marked **One like it is too long** in the list). Simplified Chinese characters convert to Shift-JIS kanji, and common mojibake is repaired.
- **Match MMD Tools**: Uses the exact rules of Blender MMD Tools 4.5.13 *"Fix Bone Issues"*, suited to workflows moving back and forth between Blender and MMD.
- You can manually edit any **New name** in the table, with live checks for empty, overlong, unsupported, or duplicate names.
- Click **Save model copy** to export a `.pmx` copy of your target model that is **byte-identical except for bone names**; the original target model file is never altered.
- **Where to save**: Save the copy in the **target model's original folder** so MMD can find its textures.

---

## 10. FAQ

**Q: How do I update MoAwase?**
Click **Check for updates** next to the version number at the bottom of the sidebar. If a new version is available, review the changes and click **Update and reopen** to download, verify, and replace the program while keeping your settings and recent files. If you have unsaved results, MoAwase will not restart automatically—save first, then click **Reopen**. This is the only time MoAwase connects to GitHub, and your files are never uploaded. If GitHub cannot be reached, download the archive elsewhere and replace `MoAwase.exe` manually; if MoAwase sits in a write-protected folder like `Program Files`, move it to another folder first.

**Q: Can I stop a conversion halfway?**
Yes. While MoAwase is converting, reducing keyframes, stepping poses, recording physics, or avoiding moving cloth, the main button in the lower-left corner becomes **Cancel**. Canceling leaves your files and any earlier result untouched.

**Q: What if I close the window before saving?**
MoAwase asks for confirmation before closing. In addition, any motion, model, or project file you opened is protected and cannot be overwritten by a save.

**Q: "Most bones in this motion are missing from the source model"?**
Fewer than half of the motion's bone names exist in your chosen **Source model**. Check that you selected the right source model and did not accidentally load a non-humanoid `.pmx` such as a stage or accessory.

**Q: The model name under Motion turned orange ("differs from source")—is that an error?**
No, it is only a reminder to double-check. Edits, outfit swaps, or renamed versions of the same base body usually convert fine as long as the bone structure matches.

**Q: "Not a PMX model" or "Missing required bones"?**
MoAwase supports `.pmx` only—convert `.pmd` models to `.pmx` in PmxEditor first. If bones are missing, check your model against the required standard Japanese bone names under [Model & Bone Requirements](#model--bone-requirements).

**Q: Hands still clip into a skirt or coat.**
Open **Settings → Hands → Avoided materials…** and check whether the garment is gray (wide skirts and loose coats are ignored by default). Click it to turn it **blue**, close the dialog, and click **Convert again**. If the skirt swings a lot and hands are pushed out only slightly, raise **Cloth swing** inside that dialog; for skirts or capes that swing widely with physics, use [Avoid moving cloth](#avoid-moving-cloth).

**Q: Hair or skirts clip through the body in preview or MMD.**
Motion conversion does not simulate physics; MMD calculates hair and skirts live by default. For a quick preview inside MoAwase, click **Result only** and enable **Physics**; to bake the motion into keyframes, see [Section 8](#8-recording-physics--loading-in-mmd). Always judge final cloth and hair behavior in MMD.

**Q: Recorded physics VMD doesn't move anything in MMD.**
The most common cause is physics bone names longer than 15 Shift-JIS bytes or containing unsupported characters. Follow [Section 9](#9-checking--fixing-bone-names) to save a renamed copy of your target model via **Check bone names**, load that renamed copy in MMD, and then re-save and load the physics VMD.

**Q: Knees bend more than in the original dance.**
Target models with high heels or shorter legs naturally bend their knees more to keep their soles on the floor. Under [Feet & Hips](#feet--hips), try lowering **Tiptoe height** or adjusting **Hip height** slightly.

**Q: Why is the saved VMD larger than the original?**
The default **Full** version writes keys on nearly every frame. Open **Finishing → Keyframes**, choose a preset, click **Reduce**, and save the **Reduced** version for a much smaller, easier-to-edit file (see [Keyframe Reduction](#keyframe-reduction)).

**Q: How do I reset saved settings and recent files?**
Close MoAwase and delete the `%LOCALAPPDATA%\MoAwase` folder.

---

## 11. Known Limitations

- **Floor & prop poses**: Sitting, kneeling, lying down, and hands touching the floor have no dedicated solver—only foot height is preserved (motions on chairs or elevated stages keep their original elevation).
- **Physics differences**: Motion conversion does not simulate physics. Although preview and recorded physics use the same Bullet engine as MMD, they will not match MMD's live physics frame-for-frame.
- **Unretargeted tracks**: Keyframed skirt, hair, and accessory tracks are not retargeted to the target model. Facial morphs are matched by name, and any morphs missing on the target model are left out.
- **Multi-character boundaries**: Multi-character scenes handle only hand contact and clipping avoidance against a partner's body, not body-to-body collisions or stepping on a partner. With extreme height differences (such as nearly 2×), hands may not reach the partner.
- **Chibi proportions**: On short-armed chibi models performing overhead reaches, the arms rest beside the head rather than above it.
- **Standard-bone baking**: Aside from `全ての親`, `センター`, `グルーブ`, and IK targets, bones receive rotation only, so translations applied to the upper body or arms by helper bones cannot transfer.
- **Camera & `.pmm` projects**:
  - Camera matching is solved for a 16:9 frame (9:16 Portrait is for preview only). Camera rigs that lag behind by physics are simulated too, but subtle handheld jitter will not match MMD frame-for-frame.
  - `.pmm` reading and writing supports only the MMD 9 format (`Polygon Movie maker 0002`).
  - Recorded physics VMDs and exported `.pmm` projects have not yet been comprehensively tested inside MMD itself.
- **Precision ceiling**: Automatic retargeting is meant for fast adaptation across most models and dances; its accuracy cannot replace a motion hand-polished frame-by-frame for a single model.
