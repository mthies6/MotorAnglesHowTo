# Motor Angles from Animation (Blender → Unity)

Turn an animation of a robot's 3D model into a list of **motor angles over time** that the physical robot can play back.

You animate a digital twin of the robot in Blender. This Unity project then plays that animation and records the angle of every motor-driven joint at each keyframe. It writes the angles to text files, both at the keyframes and resampled to a smooth 50 samples per second. It was built for *Mr. Bee's Journey*, an installation in the Electronic Atrium.

▶ **[Demo video](https://youtu.be/-_2ZhfuHGZw)**

---

## How it works

```
Blender: model + armature + animation
        │  export as FBX
        ▼
Unity: play the animation
        │  an Animation Event on each keyframe calls LogFrame()
        ▼
Motor.cs: read each joint's rotation on its one moving axis
        │  press Space when the animation finishes
        ▼
Assets/TextFiles/test.txt                 angles at each keyframe
Assets/TextFiles/interpolationTest.txt    angles resampled to 50 per second
```

- **One axis per joint.** Each joint is treated as a single-axis motor. [`Motor.cs`](MotorUnityProject/Assets/Scripts/Motor.cs) works out which local axis (x, y or z) the joint actually rotates around, by checking which axis has moved more than 1° from zero; if several have, z beats y and y beats x. From then on it records only that axis.
- **Angles relative to the rest pose.** Angles are measured in degrees from the joint's rest pose and kept between −180° and 180°. That's why setup step 3 applies all transforms in Blender: it makes the rest pose read as 0° in Unity.
- **Keyframes captured exactly.** Rather than sampling every frame, an Animation Event placed on each keyframe calls [`AnimationValues.LogFrame()`](MotorUnityProject/Assets/Scripts/AnimationValues.cs). The recorded values are therefore the poses you actually keyed.
- **Smooth resampling.** [`Interpolation.cs`](MotorUnityProject/Assets/Scripts/Interpolation.cs) fits a cubic spline through the keyframe angles and samples it at evenly spaced times. The motors then get a smooth, evenly timed signal instead of jumps between keyframes. To change the rate, edit `valuesPerSecond` in `AnimationValues.InterpoFile()`.

## Output format

Both files are written to `MotorUnityProject/Assets/TextFiles/`. Each line has a time in seconds, measured from when Play was pressed, followed by one angle per joint. Joints appear in the order they are listed in the **Objs** array.

`test.txt` has one line per keyframe:
```
<time>: <joint 1 angle>, <joint 2 angle>, ...
```

`interpolationTest.txt` has evenly spaced samples, about 50 per second:
```
<time>, <joint 1 angle>, <joint 2 angle>, ...
```

## Requirements

- [Unity 2022.3](https://unity.com/releases/editor/archive) (the project was made with **2022.3.33f1**)
- [Blender](https://www.blender.org/), to build and animate your model
- Example models to try it with: [`multiJointModel.fbx`](multiJointModel.fbx) and [`complexModel.fbx`](complexModel.fbx), also in `MotorUnityProject/Assets/`

## Setup

### Part 1: Model and animate in Blender

1. **Build the model with an armature.** Suggested approach: separate mesh objects for each rigid part, joined by the armature.
   - In Object Mode, Shift+click all the mesh objects, then the armature *last*. Parent them with **⌘P → Armature Deform → With Automatic Weights**.
2. **Pose the default position.** In Pose Mode, move the armature's bones into the model's rest position.
3. **Apply all transforms.** In Object Mode, press **A** to select all, then **Object → Apply → All Transforms** (shortcut **Ctrl+A**). This makes the current pose the model's default in both Blender and Unity, so the rest pose reads as 0°.
4. **Animate.** Make an animation clip by posing the armature in Pose Mode. Auto-keying in the Timeline is the easiest way. (The NLA editor also works, but needs different export settings.)
5. **Export as FBX** (**File → Export → FBX**). Unity and Blender use different default axes, so these settings matter:

   | Section | Setting |
   |---|---|
   | Include | Limit to **Selected Objects**; object types **Armature** and **Mesh** only |
   | Transform | Apply Scalings: **FBX All** · Forward: **−Y Forward** · check **Apply Unit** only |
   | Geometry | **Apply Modifiers** |
   | Armature | Check **Add Leaf Bones** |
   | Bake Animation | **Checked** |

### Part 2: Set up the model in Unity

6. **Import the FBX** into the project's `Assets` folder. Select it, open the **Rig** tab in the Inspector, and set Animation Type to **Generic** and Avatar Definition to **Create From This Model**. Click **Apply**.
7. **Add the model to the scene.**
   - Add the **AnimationValues** script component. Leave its *Anim Clip* and *Objs* fields empty for now.
   - The model already has an **Animator** component, from the avatar created in step 6. Create an Animator Controller (**Assets → Create → Animator Controller**) and drag it into the Animator's *Controller* slot.
8. **Make an editable copy of the animation clip.** In the Project window, expand the model with the arrow on its right side. Select its animation clip (the triangle icon with trailing lines) and duplicate it outside the model, so you have a copy you can edit; the original is read-only. Drag the copy into the model's **Animation Values → Anim Clip** field.
9. **Hook the clip to the controller.** Double-click your Animator Controller to open the **Animator** window (*not* the Animation window).
   - Right-click → **Create State → Empty**. A new state appears with an arrow from **Entry**.
   - Select the new state, and drag the same clip copy into **Motion** in the Inspector.
10. **Find the moving joints.** Double-click the clip copy to open the **Animation** window in Dopesheet view. Rows with keyframe icons are the bones that rotate. With the model selected in the Hierarchy, double-clicking a row highlights its bone in the Hierarchy.
11. **List the joints to record.** Under **Animation Values → Objs**, click **+** once for each moving bone, then drag each bone's GameObject from the Hierarchy into a slot. The order here is the column order in the output files.

### Part 3: Capture the angles

12. **Add an Animation Event on every keyframe.** In the Animation window's Dopesheet, use the **Add Event** button: the narrow marker icon with a +, below the frame counter. Select each event and set its function to **AnimationValues → Methods → LogFrame()** in the Inspector.
    - If `LogFrame()` doesn't appear, the AnimationValues script isn't attached to the model in the scene Hierarchy.
    - Keyframes can come through messy from Blender, and you can tidy them here. Only do this if you're comfortable with Unity's Animation editor, though; it is very finicky.
13. **Create the output folder** `Assets/TextFiles/` if it doesn't exist yet. Git doesn't keep empty folders, so a fresh clone won't have it.
14. **Press Play.** When the animation has finished, press **Space**. Both output files are written to `Assets/TextFiles/`.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| `DirectoryNotFoundException` when pressing Space | `Assets/TextFiles/` doesn't exist (step 13). |
| `IndexOutOfRangeException` when pressing Space | Fewer than three joints in **Objs**: `SaveToFile()` prints debug info for joints 0–2. Add joints, or remove those three `Debug.Log` lines. |
| A joint's angles are always 0 | That joint never rotated more than 1°, or it isn't listed in **Objs**. |
| Fewer lines than keyframes | A keyframe is missing its `LogFrame()` event (step 12). |
| Model is rotated or lying on its side in Unity | FBX export axes; recheck **−Y Forward** and **Apply Unit** in step 5. |
| Angles aren't 0 in the rest pose | Transforms weren't applied before animating (step 3). |

## Repository layout

| Path | Contents |
|---|---|
| [`MotorUnityProject/Assets/Scripts/`](MotorUnityProject/Assets/Scripts) | The three scripts: `AnimationValues.cs` (capture and file output), `Motor.cs` (per-joint angle logic), `Interpolation.cs` (cubic-spline resampling) |
| `MotorUnityProject/Assets/*.fbx` | Example models |
| `multiJointModel.fbx`, `complexModel.fbx` | Copies of the example models at the top level, for quick download |
