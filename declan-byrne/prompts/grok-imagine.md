# Grok Imagine notes

This kit was built with the built-in Grok Imagine image and video tools (no paid API). These notes record what held the face, the locks and the grit.

- The locked identity still is `refs/01-headshot-front.png`, the look-test face (look-test/option-a.jpg (Option A)) that was approved on 23 Dec 2026. It was copied in, not regenerated. Pass it as `reference_image_paths` for every later still and keep the identity sentence in the prompt.
- Portrait views 01–05 came back at 864×1152 (3:4). In-world views 06–09 came back at 1280×720 (16:9). The tool returns a JPEG even when the filename says `.png`, so every still was converted to PNG plus a quality-85 JPG before it entered `refs/`.
- **Pillarboxing.** With only a 3:4 reference image, 16:9 requests can come back as a 3:4 picture with black side bars. What worked was passing an earlier full-bleed 16:9 still of the same character as the first reference (for framing), with the headshot second (for the face), and adding: "Full-bleed widescreen 16:9 photograph that fills the entire frame edge to edge, no black bars, no borders, no pillarbox." State a different camera distance or angle for each view, or the new still copies the framing reference too closely.
- **Grit.** Ask for practical light that belongs to the world, handheld 35mm or phone looks, sensor grain, visible pores and stray hairs, and forbid beauty sheen, airbrush, glossy eyes and sparkly catchlights. "Cinematic" works against the standard.
- **Looking at the camera.** Listening frames can drift to a direct look into the camera. Say "eyes on someone off camera on the left/right, NOT on the camera", and turn the head three-quarter.
- The stopwatch and the gold towel are part of the lock: both stay on him in every still and every shot. Stubble only; if a frame grows a beard, reject it.
- **The tell.** The first 09 takes showed him gripping or holding up the stopwatch. The accepted take (v3) shows his loosely curled right fist held at the stopwatch on his chest, knuckles against it. Say "loosely curled fist", "knuckles touching the stopwatch" and "not holding the stopwatch".
- The nose bridge bump is subtle; keep it in the identity sentence so profiles keep it.
- **Image-to-video.** 1080p, 5 seconds, from a first-frame still, one action and one camera move. Clips came back at 1920×1056 and 24 fps. Each was scaled to 1964×1080 and cropped 22 px at each side to 1920×1080, then conformed to 30 fps constant frame rate (frames repeated, no interpolation). All three proof shots were accepted on the first take.
