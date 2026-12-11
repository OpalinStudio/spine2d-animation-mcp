---
name: spine2d-animation
description: Directs high-craft Spine 4.3 skeletal rigging and 2D game animation using the spine2d-mcp server. Enforces art readiness checks, animation-ready IK/physics/mesh rigs, multi-pass pose-to-pose animation, independent high-res visual QA review by a fresh subagent, and runtime verification. Use automatically whenever creating, rigging, animating, fixing, polishing, reviewing, or exporting any Spine 2D / skeletal character, creature, prop, or slot symbol animation (idle, walk, run, win, attack, jump, loop) or whenever calling spine2d MCP tools.
---

# Spine 2D High-Craft Animation Playbook (`spine2d-mcp`)

A valid Spine JSON is **not** a good animation. This skill turns `spine2d-mcp` into a disciplined senior-animator workflow that produces weighty, readable, game-ready Spine 4.3 animations — never stiff, linear, or half-frozen "AI animations".

## Non-Negotiable Rules

1. **Verify visually with the official runtime + QA subagent.** Never judge an animation from JSON numbers or from a GIF you cannot watch. Once the animation is assembled, render a large key-pose `sheet` (`columns=2, width=512`) and an extreme-pose `debug=True` PNG (`width=768`), and run the independent QA subagent before delivering. Do **not** rely on `render_preview` (it ignores IK, physics, clipping, and constraints).
2. **Never rig broken art (new art only).** When rigging new or unverified parts, run `check_art` before and after rigging (`clean_art` for `hard_edges`/`fragments`). Skip `check_art` when adding animations to an already-verified rig.
3. **Never deliver linear or timid motion.** Every moving bone segment needs intentional easing (`curve`) unless true constant velocity is required (planted foot stance, wheel, conveyor). Move the **whole body** (pelvis/torso weight shift, counter-rotation, head lag, arms, loose parts) — avoid `timid_motion` where only one limb twitches on a frozen mannequin.
4. **Respect Spine's coordinate system & joints.** Y-up, bone-local transforms, counter-clockwise degrees. Bone timeline values are **offsets from setup pose**; scale is a **multiplier** (`1.0` = setup). Bone scale axes follow the **bone's orientation** (on a bone pointing up at `rotation: 90`, `scaleX` is vertical). Keep `translate` keys on `root`/`hips`/`pelvis` and IK targets — use `rotate` on articulated child bones (`head`, `neck`, `torso`, limbs) so parts never detach.
5. **Measure what stills hide.** Always run `analyze_animation` before QA; use `runtime_sample` when checking walk/run `foot_slide`, IK reach, or track-layer transitions.
6. **Report honestly.** Always report measured metrics (`analyze_animation`, `runtime_validate`) and the QA subagent verdict; state what was **not** tested (in-engine feel, full-speed playback).

---

## Reference Map (Progressive Disclosure)

Load only the reference file relevant to the current phase:

- **Timing, weight classes, curves, squash/stretch, physics tuning** → [references/acting-and-timing.md](references/acting-and-timing.md)
- **Fixing stiff/robotic defects & every `analyze_animation` warning** → [references/anti-patterns.md](references/anti-patterns.md)
- **Art slicing, AI part generation prompts, PSD & rig architecture** → [references/art-and-rig-prep.md](references/art-and-rig-prep.md)
- **Concrete key-by-key recipes (idle, walk/run, attack, jump, IK/FK handoff, sliders, slot symbols)** → [references/recipes.md](references/recipes.md)
- **Professional Spine 4.3 benchmarks & Esoteric Software study library (20 official rigs + on-demand fetcher)** → [references/pro-benchmarks.md](references/pro-benchmarks.md) & [`scripts/fetch_pro_example.py`](scripts/fetch_pro_example.py)

Also query `spine_reference(...)` on the server whenever you need exact 4.3 format details (`"timelines"`, `"curves"`, `"constraints"`, `"attachments"`, `"presets"`, `"4.3"`).

---

## Phase 0 — Brief & Art Direction (Before Touching Keys)

Before creating keys, lock down five decisions (ask the user only if genuinely ambiguous and material; otherwise infer sensibly and state your choices):

| Parameter | Why it changes every key |
|---|---|
| **Weight & archetype** | Light/cartoon vs medium/hero vs heavy/boss vs snappy UI/slot symbol → sets timing, anticipation length, squash amount, physics damping. |
| **Loop vs one-shot vs track layer** | Loops require identical start/end pose & slope; one-shots return to a shared ready pose for transitions; track layers (e.g. `blink`, `hit`, `wave`) key **only** acting bones. |
| **Game background color** | Required for `runtime_render(..., background="#rrggbb")` — additive glows vanish on transparent backgrounds and silhouettes read differently on dark vs light backdrops. |
| **Transition mix duration** | Typical game `defaultMix` (`0.1`–`0.25 s`) for testing `A -> B` overlays. |
| **Facing & constraints** | Confirm character facing (`+x` vs `-x`, which flips IK `bend_positive` and walk `facing`), existing IK targets, and physics bones. |

---

## Phase 1 — Inspect Rig (and Art Only if New)

1. **Art audit (only for new or unverified art):**
   - `check_art(images=<dir>)` → `clean_art` for `hard_edges`/`fragments`; for other warnings see [references/art-and-rig-prep.md](references/art-and-rig-prep.md).
   - Once rigged, run `check_art(skeleton=skeleton)` to catch `joint_gap`.
2. **Skeleton audit:**
   - `inspect_skeleton(skeleton, section="summary")` to map bones, hierarchy, slots/draw order, constraints, skins, events, and existing animations.
   - If the rig is new or unfamiliar, render `runtime_render(skeleton, output=..., format="png", width=768, debug=True, background=<bg>)` to verify joint pivots and hierarchy.
3. **Upgrade the rig before animating (if allowed and needed):**
   - **2-bone limbs with IK** (`add_ik_constraint(..., create_target=True)`): pass `orient_to_child=True` if the last limb bone has length 0. Verify `bend_positive` matches knee/elbow bend direction (`bend_positive=False` for forward knees when facing `+x`).
   - **Physics on loose parts** (`add_physics_constraint` on hair, ears, cape, tail, coat, belly) — see [references/acting-and-timing.md](references/acting-and-timing.md).
   - **Weighted meshes** (`add_mesh_attachment(..., mode="grid", weight_bones=[...])`) where limbs, tails, or cloth must bend smoothly.
   - **4.3 Sliders** (`add_slider`) for reusable facial expressions / pose blends.

---

## Phase 2 — Fast, High-Craft Animation Workflow

Work in three lean passes (no redundant intermediate renders):

### Pass 1: Key Poses, Curves & Arcs
- Identify 3–6 **storytelling poses** (e.g. Ready → Anticipation → Extreme/Contact → Follow-through/Overshoot → Ready) and key them **directly with intentional easing** via `set_keyframes` — or seed a locomotion/symbol base with `generate_animation` and refine it. Keep keys minimal (no baked per-frame key soup).
- Easing choices (see [references/acting-and-timing.md](references/acting-and-timing.md)):
  - **Into impact / strike / fall:** `easeIn` / `easeInCubic` / `easeInQuad`
  - **Out of impact / takeoff / snap:** `easeOut` / `easeOutCubic` / `easeOutQuint`
  - **Cycles, breathing, settles:** `easeInOutSine` / `easeInOut` / `smooth`
  - **Pops, UI, snappy recoil:** `easeOutBack`
  - **Constant-speed ground contact (planted IK foot):** `linear`
- **Build real arcs:** Rotations arc naturally; for translations (`hips`, IK feet, floating props), split `translatex` and `translatey` with different curves (`translatex` linear + `translatey` `easeOut` then `easeIn` = parabola).
- **Volume-preserving squash & stretch** on impacts/peaks: keep `scaleX * scaleY ≈ 1.0` (e.g. `1.18` and `0.85`).

### Pass 2: Overlap, Secondary Motion & Polish
1. **Overlapping action:** Cascade delays down spine/limb chains with `offset_keys` (`wrap=True` for loops, `wrap=False` for one-shots, `stagger=0.035`–`0.04`).
2. **Anti-twinning:** Offset one side of paired limbs by `0.03`–`0.08 s` and scale amplitude slightly (`scale_keys(..., factor=0.85)`).
3. **Readability & alive holds:** Amplify the main acting chain if timid (`scale_keys(..., factor=1.25)`), and keep 2–5% drift/breathing during holds.
4. **Details when needed:** `set_draw_order_keys`, `add_event_keys` (footfalls/impacts/VFX), slot swaps hidden in fast frames, and track `1+` layers (`blink`, `hit_flash`).

### Pass 3: QA Gate (Analyze → Visual QA Subagent → Fix)

Run this verification loop once Pass 2 is complete:

1. **Quantitative check:**
   `analyze_animation(skeleton, animation=<anim>, ground_bones=[<foot IK targets if walk/run>])`
   - Fix every `error` and `warning` (`loop_pop`, `loop_gap`, `linear_motion`, `dead_keys`, `pop`, `foot_slide`), and obvious `info` issues (`twinning`, `no_overlap`, `timid_motion`). See [references/anti-patterns.md](references/anti-patterns.md) if needed.
2. **Independent Visual QA Subagent (mandatory before delivery):**
   - Render two large, readable QA images (never rely only on tiny 6-column sheets):
     - Key-pose sheet: `runtime_render(..., format="sheet", times=[<4-6 key pose times>], columns=2, width=512, background=<game_bg>, warmup=<1 if loop+physics else 0>)`
     - Extreme-pose rig overlay: `runtime_render(..., format="png", time=<most extreme pose time>, width=768, debug=True, background=<game_bg>, warmup=<1 if loop+physics else 0>)`
   - Spawn a **fresh, independent QA subagent** running on **Gemini 4 Neon (`thought_level: "high"`)**:
     - If you are already on Antigravity `gemini-4-neon` (High): call your native read-only subagent (`invoke_subagent`, `TypeName="research"`, `Model="inherit"`, `Role="Spine Visual QA"`).
     - If you are on another provider/model (e.g. Claude, Codex, or another Gemini model): use `delegate_task` targeting `providerInstanceId: "antigravity"`, `model: "gemini-4-neon"`, `options: {"thought_level": "high"}`.
   - Give the QA subagent **only** the image file paths and animation name, with this exact mandate:
     > Inspect the rendered images pixel-by-pixel with fresh eyes. Explicitly check and report on each junction: head↔neck, torso↔hips, hips↔legs, shoulders↔arms, limbs/props attachment, draw order, clipping, and deformed silhouettes. Reply `PASS` only if zero obvious visual defects exist; otherwise reply `FAIL` with a bullet list of each defect (body part, pose/time, and exact visual issue).
   - If the QA subagent returns `FAIL`: fix every reported issue directly in the animation/rig, re-render the two QA images, and run **one** fresh re-check (cap at 2 QA rounds total to keep iteration fast; if anything remains, report it clearly to the user).
3. **Optional deep checks (only when relevant):**
   - **Complex arcs:** `runtime_render(..., format="onion", track_bones=[...])` for walk/run/jump/weapon swings.
   - **IK reach / transitions / Track 1+ layers:** `runtime_sample` or `runtime_render(..., overlays=[...])` only when debugging stretched IK, `A -> B` transitions, or Track 1+ overlays.

---

## Phase 3 — Delivery & Export Checklist

Before handing back to the user, verify and produce the requested deliverables:

- [ ] `runtime_validate(skeleton, atlas=...)` passes cleanly with zero missing regions or runtime errors.
- [ ] Independent Visual QA subagent (Gemini 4 Neon High) inspected the 512px key-pose sheet + 768px `debug=True` frame and returned `PASS` (or remaining issues explicitly reported).
- [ ] All animations tested on the game's actual background color (mandatory if any slot uses `additive` blend).
- [ ] If replacing an existing game animation: duration and event names/timings preserved unless explicitly changed.
- [ ] Deliverables generated as requested:
  - **Review on desktop/phone:** `export_web_preview(skeleton, output=..., background=<bg>, single_file=True, verify=True)`
  - **Showcase media:** `runtime_render` (`gif` / `webp` / `webm` / `mp4` / `mov`) or `editor_render` (when Spine 4.3 editor is installed and reference export quality is requested)
  - **Editable Spine project:** `spine_import_data(skeleton, project=..., replace=True)`
  - **Production game bundle:** `export_game_pack(project, output_dir, format="binary", premultiplied_alpha=True, validate=True)`
- [ ] Final summary includes:
  1. Animations created/updated (durations, loop status, ground speed if walk/run, events fired),
  2. Measured metrics (`analyze_animation` summary, `amplitude`, `runtime_validate`),
  3. What was visually checked (sheet, onion, transitions),
  4. What was **not** checked (in-engine feel, full-speed playback, other screen sizes) and what — if anything — is faster to fine-tune by hand in the Spine 4.3 editor (weight painting, custom mesh outlines).
