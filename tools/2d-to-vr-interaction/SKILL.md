---
name: 2d-to-vr-interaction
description: "Audit and port a flat (2D / gamepad / mouse) game to comfortable VR interaction. Use when porting or modding a non-VR game to a headset, or when reviewing VR controls, torso-level UI, depth of field, aim/ray smoothing, comfort options and accessibility. Covers grip ergonomics, OpenXR button mapping, 3D interfaces, hands-only rigs, hot start, haptics and the One Euro filter for ray and gun smoothing."
---

# 2D → VR Interaction

A protocol for taking a game designed for a flat screen (gamepad or mouse) and making its
interaction comfortable, precise and accessible in a VR headset. Controls, UI and visual
effects that feel fine on a monitor can be tiring, imprecise or nauseating in VR.

Use this skill to **audit** a project against the protocols below, **plan** the changes in
priority order, and **implement** them — with every behavioural change placed behind a
player-facing toggle.

## How to use this skill

1. **Audit.** Inspect the project and mark each protocol below as **PASS**, **PARTIAL** or
   **FAIL**, citing the relevant file(s) and line(s). Where to look:
   - **Input bindings / action maps** — OpenXR / XR Interaction Toolkit bindings, legacy
     input mappings, grip and trigger usage.
   - **Screen-space HUD and canvases** — `Canvas` set to *Screen Space - Overlay/Camera*,
     head-locked overlays, bottom-of-screen inventory/ammo/health.
   - **Post-processing stack** — depth of field, motion blur, vignette, bloom, camera shake.
   - **Player rig** — camera rig, arm meshes, IK, height/scale handling.
   - **Cutscene / animation flow** — forced camera control, non-skippable intros and pickups.
   - **Ray and aim code** — UI pointers, teleport/grab rays, weapon aim; raw vs. filtered.
   - **Settings menu** — what is adjustable, and whether it is reachable in-headset.
2. **Report.** Produce a table of every protocol with its status and file references.
3. **Plan.** Order the fixes by impact: One Euro filtering, grip/comfort toggles and broken
   2D-effect removal usually come first; cosmetic items last.
4. **Implement.** Make each change behind a toggle (in-game 3D menu preferred; a config file
   or launcher setting is acceptable for a mod). Never make a comfort/accessibility change
   mandatory.

## Protocols

### Grip and squeeze
- Prefer **toggle** or **press-to-release** over continuous hold; holding grip/squeeze
  constantly is fatiguing.
- Offer a **grip mode setting** (hold vs. toggle) for every grab interaction.
- Never require stacked holds across both hands at once (e.g. hold a ledge while squeezing a
  trigger and grip on the other hand).

### Two-handed holds are optional
- If a tool/weapon normally needs both hands, add an **accessibility option to disable the
  two-hand requirement** so it works one-handed.
- The two-handed grip may still give a bonus (steadier aim, less recoil) rather than being
  mandatory. Don't lock out players with limited mobility or a single controller.

### Use all available OpenXR buttons
- Modern controllers (e.g. the **Steam Frame** controller with a D-pad and four extra
  buttons) have ergonomic room to spread actions out.
- Map secondary actions (weapon swap, reload, quick menu, flashlight) to the D-pad and extra
  buttons where present, with sensible fallbacks for controllers that lack them.

### Be careful with looking down
- Don't force the player to tuck their chin to read torso-level UI.
- If something must sit near the torso, **raise it and bring it forward**, just outside the
  lower vertical field of view.
- Prefer a **backpack** (reach over the shoulder), a **wrist menu** (*Half-Life: Alyx* style)
  or a **gesture-activated menu** that appears in front of the player.

### Build a real 3D interface for 2D-heavy games
- Don't paste a flat HUD in front of the face. Build an **interactable 3D menu** in the world
  that the player can point at, touch and grab.
- Place it at a comfortable distance, lay it out horizontally, and smooth its pointer with the
  One Euro filter. A repositionable floating panel beats a head-locked overlay.

### Favour horizontal over vertical
- Horizontal motion (arm swings, sliders, reaching across the body) is more comfortable than
  large up/down motion, which taxes the shoulders and neck.
- Lay out layouts, gestures and menus in a **row, not a column**, and keep frequent actions in
  the comfortable horizontal band in front of the player.

### Depth of field and screen-space effects
- Always let players **reduce or fully disable depth of field** — a baked-in blur fights the
  eye's natural focus in a headset.
- Same for heavy **motion blur**, aggressive **vignettes** and **camera shake**.

### Height and scale
- Let players **adjust their height and character scale** so doorways, tables and props fit
  their body and play space.
- Provide a quick **recalibrate** option (seated, standing, reset height) in the 3D menu.

### Hands only — skip torso and IK
- Ideally show **just the hands** (cut arm meshes at the wrist, let hands float).
- Don't build full-body IK: an imperfect IK body that doesn't match the player's posture
  breaks presence and often looks worse than no body. Hands tracked directly to the
  controllers are more accurate, cheaper and easier to get right.

### Hot start — bypass 2D menus
- Add a **hot start** that skips the 2D main menu, splash and loading flow and drops the
  player straight back **where they left off**.
- Keep a route back to the menu (via the 3D interface) for changing save or settings.

### Post-processing, broken 2D effects and haptics
- **Let post-processing work.** Keep bloom (cheap enough for the pre-2017 games most mods
  target) rather than stripping it; keep it behind a toggle for weaker hardware.
- **Remove broken 2D screen effects** that sit at the wrong depth, stick to one eye or smear:
  on-screen 2D sprites, lens dirt, blood splatter, damage overlays. Where the information
  matters (e.g. taking damage), replace it with a VR-friendly cue such as haptics.
- **Haptics** — add them and make them toggleable. Good for replacing removed screen effects
  and for moments like a **heartbeat** at low health; give separate intensity/on-off settings.
- **Skip animations** — let players skip, or toggle off, non-essential intro/transition/pickup
  animations built for a flat camera.

### Comfort settings players expect
Expose at least these, in-game through the 3D menu where possible (config/launcher acceptable
for a mod):
- **Snap turn and smooth turn** — both, with adjustable angle and speed.
- **Head bob toggle** — off by default or easily disabled.
- **Spatial audio adjustments** — volume and positioning, since flat mixes rarely translate.
- **Skippable cutscenes** — always; forced camera control is uncomfortable in VR.
- **Depth of field and effects** — reduce or remove, as above.

### One Euro filter on rays and guns
One of the most impactful changes. Hands are naturally shaky and a ray/gun amplifies that
jitter over distance. Apply the One Euro filter to:
- **All ray-based interactions** (UI pointers, lasers, teleport and grab rays).
- **Guns and aimed tools** — filter the aim, not the raw hand pose.

It is an adaptive low-pass filter whose cutoff rises with speed: slow movement gets heavy
smoothing (steady, precise aim); fast movement raises the cutoff so smoothing effectively
turns off (no lag on flicks). Stability when you need precision, responsiveness when you need
speed, with no mode switch.

Reference implementation (Unity / C#):

```csharp
public class OneEuroFilter
{
    float minCutoff, beta, dCutoff;
    float xPrev, dxPrev;
    bool initialized;

    public OneEuroFilter(float minCutoff = 1.0f, float beta = 0.0f, float dCutoff = 1.0f)
    {
        this.minCutoff = minCutoff;
        this.beta = beta;
        this.dCutoff = dCutoff;
    }

    static float Alpha(float cutoff, float dt)
    {
        float tau = 1f / (2f * Mathf.PI * cutoff);
        return 1f / (1f + tau / dt);
    }

    public float Filter(float x, float dt)
    {
        if (!initialized)
        {
            initialized = true;
            xPrev = x;
            dxPrev = 0f;
            return x;
        }

        // Estimate and smooth the speed (delta)
        float dx = (x - xPrev) / dt;
        float aD = Alpha(dCutoff, dt);
        float dxHat = Mathf.Lerp(dxPrev, dx, aD);

        // Cutoff rises with speed: slow = smooth, fast = responsive
        float cutoff = minCutoff + beta * Mathf.Abs(dxHat);
        float a = Alpha(cutoff, dt);
        float xHat = Mathf.Lerp(xPrev, x, a);

        xPrev = xHat;
        dxPrev = dxHat;
        return xHat;
    }
}
```

Run one filter per axis for position; for rotation, filter a quaternion or the aim direction
vector. Tune two values:
1. Lower `minCutoff` until slow, deliberate aim stops jittering.
2. Raise `beta` until fast movements no longer feel laggy.

Expose both as settings where possible so players can tune it to their own hands.

## Audit rubric (checklist)

- [ ] Grip/squeeze has a toggle option and isn't required on both hands at once
- [ ] Extra buttons and D-pad (e.g. Steam Frame) used for secondary actions
- [ ] Torso UI raised and forward, or moved to a backpack, wrist or gesture menu
- [ ] Layouts and gestures favour horizontal motion
- [ ] Two-handed holds can be disabled for one-handed play (accessibility)
- [ ] 2D-heavy games get an interactable 3D menu screen
- [ ] Player height and character scale adjustable
- [ ] Hands only: arm meshes cut off, no torso or full-body IK
- [ ] Snap turn and smooth turn both available
- [ ] Head bob toggle
- [ ] Spatial audio adjustments
- [ ] Cutscenes skippable
- [ ] Animations skippable or toggleable
- [ ] Hot start that skips 2D menus and resumes where the player left off
- [ ] Post-processing (bloom etc.) works and is toggleable
- [ ] Broken 2D sprites and screen effects (dirt, blood) removed
- [ ] Haptics available, with a heartbeat toggle
- [ ] Settings adjustable in-game where possible
- [ ] Depth of field can be reduced or disabled
- [ ] One Euro filter on all rays and guns

---

Source: [Interaction Guidance for VR Developers and Modders](https://corrie.dev) — Dr Corrie
Green, CJG Studio.
