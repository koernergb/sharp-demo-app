# Build Brief — `Snapshot3D` (SHARP on-device demo app)

**Drop a photo on your Mac, get a walkable 3D scene in about a second. Entirely on-device.**

Goal tags: viral LinkedIn demo (primary) · GitHub stars (secondary)
Effort: **S–M** (1–2 weeks *after* brief 02 lands) · Risk: **Low–Medium** · Status: reach play, do not start before brief 02 clears G2

---

## 1. What this is and isn't

This is a **packaging project**, not a research project. The model is Apple's, the renderer is yours from brief 02, and the entire value-add is that a non-technical person can watch a 30-second video and immediately understand what just happened. That is precisely what LinkedIn rewards and what a repo README does not.

Judge every decision against: *would my mother understand the video?* If a step requires a terminal, it's out of the demo (it can stay in the repo).

**Do not start this before brief 02 is at G2.** Without a working Metal renderer this degenerates into the depth-parallax fallback that already exists in a community fork — which looks fine in a GIF and is not actually 3D. Shipping that would be the bad version of this project.

---

## 2. Product shape

**Core loop:** drag a photo onto the window → progress indicator → orbit/parallax view you can drag with the trackpad → export.

**Screens:** one. Resist adding more.

**Controls:**
- Drop zone / file picker / paste from clipboard / "use webcam" (optional — instant novelty, one photo of yourself becomes a 3D bust)
- Orbit + dolly via trackpad, with sensible metric limits (SHARP is a *nearby-view* model — it's excellent at ~0.5 m of camera movement and degrades past roughly a meter of baseline; clamp the camera so users can't wander into the artifact zone and conclude the model is bad)
- Export: `.ply`, `.splat`, orbit `.mp4`
- "Send to Vision Pro" if you have access to one — visionOS 27 has native Gaussian-splat support in RealityKit, so this is a short hop and a spectacular ending to the video

**Explicitly out of v1:** batch processing, multi-image, editing, scene stitching, 4D/video input, cloud anything, accounts.

---

## 3. Architecture — pick a lane at the start

Two viable paths. Decide in day 1, not day 5.

### Path A — Python core, thin native shell (recommended for v1)
SwiftUI (or even a local web UI) front end talking to an embedded Python process running `ml-sharp` on MPS + your `sharp-metal` renderer.

- **Pros:** you already have every piece working after brief 02; ~3–5 days to a demo-quality build.
- **Cons:** ugly to distribute (bundled Python, ~2.3 GB checkpoint, gatekeeper/notarization pain), slower cold start, not a "real Mac app."
- **Verdict:** correct choice if the goal is the video. Ship this, get the reach, then decide whether Path B is worth it.

### Path B — Native MLX-Swift port
Port the SHARP predictor (DINOv2-L/16-384 ViT encoder preset + decoder + Gaussian composer) to MLX-Swift, render with your Metal rasterizer, ship a signed app.

- **Pros:** a genuinely native app, no Python, fast cold start, and *this* is the version that impresses Apple. It also gives you a second MLX vision-model port with a parity story, which folds into `mlx-vision-bench`.
- **Cons:** 2–4× the work; DINOv2-L encoder port + the composer's attribute-specific activations must hit parity or the geometry will be subtly wrong.
- **Verdict:** the right v2, and worth doing if the v1 video lands well. Treat it as a separate milestone, not a blocker.

A third option — Core ML export of the predictor — is tempting for the "runs in the Neural Engine" headline, but ViT-scale export with custom activations tends to burn a week on conversion bugs. Only pursue if you specifically want the ANE story.

---

## 4. Milestones (Path A)

### M1 — Working end-to-end (days 1–3)
- Wire: image → `sharp predict` (MPS) → `Gaussians3D` → your Metal renderer → interactive viewport.
- Cache the checkpoint on first run (it downloads to `~/.cache/torch/hub/checkpoints/` by default; surface that as a one-time setup step with a progress bar, not a silent 2.3 GB stall).
- **Gate:** photo to interactive view in under 10 s cold, under 3 s warm, on your machine.

### M2 — Make it feel good (days 3–6)
This is where the demo is won or lost.
- **Camera clamping** per §2 — the single highest-leverage quality decision in the app.
- Smooth orbit with inertia; no jank on drag.
- A default gentle auto-orbit that starts the moment the scene loads, so the 3D-ness is legible in the first half-second of a video without anyone touching the trackpad.
- Loading state that shows the actual pipeline stage, not a spinner.
- Handle failure gracefully: no EXIF focal (falls back to a 30mm assumption — say so in a tooltip), tiny images, images that are already screenshots of 3D scenes (fun edge case).
- **Gate:** five people who've never seen it use it without instruction.

### M3 — Export + Vision Pro (days 6–8)
- `.ply` / `.splat` / `.mp4` export.
- visionOS target: load the exported splat into a RealityKit scene. Even a minimal viewer is enough for the video's payoff shot.
- **Gate:** an exported file opens correctly in a third-party viewer *and* on-device.

### M4 — Distribution (days 8–10)
- Notarized `.dmg` or a GitHub release with a clear "this is a demo, here's what it can't do" section.
- Repo includes the app source and a `SETUP.md` honest about the Python dependency.
- **Gate:** someone on a different Mac installs and runs it without messaging you.

---

## 5. The video (plan it before you build)

The video is the deliverable. 30–45 seconds, one continuous screen recording, no cuts if you can manage it.

1. **0–5 s:** a photo — ideally something with obvious personal texture (your desk, a street in Ann Arbor, a friend's portrait). Not a stock image, not a benchmark scene.
2. **5–8 s:** drag in. Progress. Menu bar visible showing airplane mode / wifi off. This is the "no cloud" proof and it costs you nothing.
3. **8–25 s:** slow orbit. Let the parallax do the work. Don't narrate over it.
4. **25–35 s:** the payoff — either the Vision Pro handoff, or a second and third photo processed rapid-fire to show it's not a one-scene trick.
5. **End card:** one line, model credit to Apple, link.

**Caption discipline.** Credit SHARP explicitly and prominently — the model is the star and the community will (correctly) call out anything that reads as claiming otherwise. Your contribution is "made it run and be usable on the hardware you own," and that's a good enough story told plainly. Also state, once, what it can't do (large camera moves, occluded geometry) — the honesty reads as expertise and preempts the top comment.

**LinkedIn vs. X.** LinkedIn: the video, three sentences, no jargon, one link. X: same video, but lead with the technical detail (on-device, MPS + Metal, no CUDA, sub-second inference) and link the repo and brief-02 PR. Different posts, not a cross-post.

---

## 6. Risks

| Risk | Mitigation |
|---|---|
| Demo looks flat / not obviously 3D | Camera clamping + auto-orbit + choose photos with strong depth layering; test 20 photos, ship the app tuned on the failures |
| Perceived as "wrapping Apple's model" | True, and fine — say so. The framing is "Apple's renderer needed CUDA; now the whole pipeline runs on a Mac." That's a real contribution and it's brief 02's, which this showcases |
| Distribution friction kills adoption | Accept it for v1; the video is the goal, installs are a bonus |
| No Vision Pro access | Cut M3's device shot; the Mac orbit alone carries the video |
| Checkpoint size / license | Check the SHARP license terms for redistribution before bundling weights — download on first run instead of shipping them |

---

## 7. Connections

- **Depends on** brief 02 (`sharp-metal`). This app is that PR's demo.
- **Feeds** your splat viewer: SHARP output is a one-photo scene source for SAM2-based semantic editing — the obvious v3 is "drop a photo, then say *remove the chair*."
- **Path B feeds** `mlx-vision-bench` with a DINOv2-based predictor port and its parity numbers.
- Of everything in this portfolio, this is the artifact most likely to be understood by a recruiter, a hiring manager's non-technical colleague, or a founder scrolling on a phone. That's its entire job.
