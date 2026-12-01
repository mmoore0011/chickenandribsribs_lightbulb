# Lightbulb Trigger

![Lightbulb Trigger splash](splash.png)

## Description

The simplest complete example of **making an animation and then firing it
with a trigger script** in a GSPro course: a light bulb that turns on when
the golf ball flies through a box.

You can drop the bulb straight into a course, but it's mainly here to be
taken apart. [How It Was Made](#how-it-was-made) goes through every step
and points at the asset in the package where that step was done, so you
can open it and look. The same steps work for anything else you want the
ball to set off.

It uses no custom scripts. The trigger is the `TriggerScript` component
from WanderAI; everything else is an ordinary Unity animation.

```
ball enters the box → TriggerScript sets a bool → Animator changes state → clip turns the light on
```

### What's included

Everything is in `Assets/LightbulbTrigger/`:

| Asset | What it is |
|---|---|
| [`Lightbulb.prefab`](Assets/LightbulbTrigger/Lightbulb.prefab) | The finished bulb and its trigger, wired together |
| [`bulb_off.anim`](Assets/LightbulbTrigger/bulb_off.anim) | Animation clip: the light is off |
| [`bulb_on.anim`](Assets/LightbulbTrigger/bulb_on.anim) | Animation clip: the light comes on |
| [`Lightbulb.controller`](Assets/LightbulbTrigger/Lightbulb.controller) | Animator Controller: decides which clip plays |
| [`bulb_base.asset`](Assets/LightbulbTrigger/bulb_base.asset), [`bulb_glass.asset`](Assets/LightbulbTrigger/bulb_glass.asset) | The meshes (1,464 triangles together) |
| [`bulb_metal.mat`](Assets/LightbulbTrigger/bulb_metal.mat), [`bulb_off.mat`](Assets/LightbulbTrigger/bulb_off.mat), [`bulb_on.mat`](Assets/LightbulbTrigger/bulb_on.mat) | The materials: screw base, unlit glass, glowing glass |

## Installation

**Requirement:** your project needs the `WanderAIv2andTrigger` folder
(`WanderAI.dll` and `GSPTrigger.physicMaterial`). It is **not** included
here.

**Option A — import the `.unitypackage`** (easiest): download the latest
`.unitypackage` from this repo's
[Releases page](https://github.com/mmoore0011/chickenandribsribs_lightbulb/releases/latest),
then in Unity: **Assets → Import Package → Custom Package…** and select
the downloaded file.

**Option B — copy into your project**: copy this repo's
`Assets/LightbulbTrigger` folder into your project's `Assets/`. Copy the
`.meta` files too: they hold the links between the assets.

## Step-by-Step Instructions

### Using the bulb

1. Drag `Assets/LightbulbTrigger/Lightbulb` into your scene. It's 1 m
   tall and stands on its screw base.
2. Select its `Trigger` child and move it to where the ball will pass.
   It starts as a 10 m box around the bulb; resize it with the Box
   Collider's **Size**.
3. Press Play to test it (see [step 9](#9-test-it)), then build the
   course as usual.

### How It Was Made

Select `Lightbulb` in the Hierarchy and open **Window → Animation →
Animation** and **Window → Animation → Animator** to follow along. This
is how the prefab is put together:

```
Lightbulb          Animator
├── Base           the metal screw base, always visible
├── Glass_Off      plain glass, visible while the light is off
├── Lit            inactive to start with: everything that appears when the light is on
│   ├── Glass_On   the same glass with a glowing material
│   └── Light      a Point Light
└── Trigger        Box Collider + Audio Source + TriggerScript
```

#### 1. Build the two looks

> Where: `Lightbulb.prefab` → `Glass_Off` and `Lit`

Make the object look right switched off, then make a second version that
looks right switched on. Put everything that belongs to "on" under one
empty object, here `Lit`, so the animation has just one thing to switch.

`Glass_Off` and `Glass_On` use the same mesh, `bulb_glass.asset`. Only
their materials differ.

#### 2. Make the glass glow

> Where: `bulb_on.mat` and `Lit/Light`

In `bulb_on.mat` (the Standard shader) **Emission** is ticked and given a
warm color. Emission makes the glass *look* bright, but it doesn't light
up anything around it. The Point Light in `Lit/Light` does that. Its
shadows are off to keep it cheap.

#### 3. Start in the "off" state

> Where: `Lightbulb.prefab` → `Lit`

`Lit` is unticked at the top of the Inspector, so the bulb starts dark.

#### 4. Make the "off" clip

> Where: `bulb_off.anim`

With `Lightbulb` selected, choose **Create** in the Animation window, and
Unity adds an Animator and a clip. Use **Add Property** to animate:

| Property | Value |
|---|---|
| `Lit : Game Object.Is Active` | off |
| `Glass_Off : Game Object.Is Active` | on |

Always record the clip from the object that holds the Animator. The clip
finds its targets **by name and path** below that object, so renaming
`Lit` would break it.

#### 5. Make the "on" clip

> Where: `bulb_on.anim`

In the Animation window's clip menu choose **Create New Clip…** and
animate the opposite:

| Property | Value |
|---|---|
| `Lit : Game Object.Is Active` | on |
| `Glass_Off : Game Object.Is Active` | off |
| `Lit/Light : Light.Intensity` | 0 to 1 over half a second |

The last one is the fade-in. Because the clip drives the intensity,
**change the brightness here**, not on the Light. In both clips **Loop
Time** is unticked (select the clip in the Project window to see it).

#### 6. Add the bool

> Where: `Lightbulb.controller` → **Parameters** tab

In the Animator window's Parameters tab, **+ → Bool**, named `lightOn`.
This is the switch the trigger will flip.

#### 7. Connect the two clips

> Where: `Lightbulb.controller` → the graph

- The `Off` state plays `bulb_off.anim`. It's orange because it's the
  default state.
- The `On` state plays `bulb_on.anim`.
- One arrow goes from `Off` to `On`, with the condition `lightOn` =
  `true`. **Has Exit Time** is unticked and **Transition Duration** is 0,
  so it reacts at once.

**There is deliberately no arrow back.** The trigger only holds the bool
on *while the ball is inside the box*. With an arrow back to `Off`, the
light would go out as soon as the ball left. Without one, it stays on.

On the `Lightbulb` object's Animator, **Culling Mode** is **Always
Animate**, so the light still comes on when nobody is looking at it.

#### 8. Add the trigger

> Where: `Lightbulb.prefab` → `Trigger`

`Trigger` is an empty child object on layer 25 (the layer WanderAI's own
trigger prefab uses), with three components:

**Box Collider**: **Is Trigger** is ticked, so the ball passes through it,
and its **Material** is `GSPTrigger`.

**Audio Source**: **Play On Awake** is unticked. It has no sound yet; see
[Troubleshooting](#troubleshooting) to add one.

**TriggerScript**: these fields do the work:

| Field | Value | Why |
|---|---|---|
| **My Object Controller** | `Lightbulb` | The Animator to control |
| **Bool Condition Name** | `lightOn` | The bool from step 6. Must match **exactly**, capitals included |
| **Game Ball Collision** | ticked | React to the golf ball |
| **Disable Collision After Hit** | ticked | Fire once only |

#### 9. Test it

You don't need to build the course to try it. Add a sphere with a
Rigidbody, **name it `Ball0`** (GSPro's name for the ball), place it
above the trigger box, and press Play. As it falls through, the bulb
comes on. Watch the Animator window with `Lightbulb` selected to see
`Off` change to `On`. Delete the sphere before you build.

### Make your own

Keep steps 6 to 8 and swap what the clips animate: move an object, open
a door, start a particle system, enable an Audio Source. The trigger
doesn't care what's in the clip.

## Troubleshooting

- **The `Trigger` object shows a missing script** — the project doesn't
  have WanderAI, or its copy has a different ID. Add the
  `WanderAIv2andTrigger` folder first; if the script is still missing, add
  `TriggerScript` to the object yourself with the values from step 8.
- **Nothing happens when the ball goes through** — check that **Bool
  Condition Name** matches the parameter exactly, **My Object Controller**
  isn't empty, **Is Trigger** is ticked, and the box is really in the
  ball's path.
- **The light flickers on and goes straight out** — there's a transition
  back to `Off`. See step 7.
- **I changed the Light's intensity and nothing happened** — the clip
  overrides it. Change the curve in `bulb_on.anim`.
- **Balls fly through the bulb** — it has no collider. Add one to
  `Lightbulb` if you want it solid.
- **I want several bulbs on one shot** — put each bulb's `Trigger` box in
  the same place. They fire independently. For a whole string of lights,
  use one Point Light and many glowing bulbs: every real-time light costs
  performance.
- **I want a sound** — put an audio clip in the TriggerScript's **My
  Impact Audio** field.

## Feature Requests / Bug Reports

Please open an issue in this repository.
