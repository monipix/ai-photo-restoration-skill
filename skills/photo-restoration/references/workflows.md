# Monipix Photo Restoration — Specialized Workflows

## 1. Heirloom Scratch Repair & Period Colorization

1. Call `upload_old_photo` with the scanned image.
2. Pick `restoration_level`:
   - `gentle`: light dust and minor yellowing while keeping original film grain.
   - `balanced`: everyday scratches, fading, and facial clarity recovery.
   - `deep`: torn corners, heavy fold creases, stains, and severe blur.
3. Set `colorize: true` and provide `era_hint` (e.g., `"1950s outdoor family portrait"`) for historically realistic skin and clothing tones.

## 2. Print-Ready 2x & 4x Restoration

1. Use `upscale_factor: "2x"` for crisp 2K archiving or `"4x"` for large 4K framing prints.
2. Note `seedream-5-5` caps at `2x` (2K); use `nano-banana-2-1`, `nano-banana-pro`, or `gpt-image-2` for `4x` (4K) output.
3. Pass `source_image_url` to `get_photo_restoration_status` to inspect identity fidelity in the Before/After comparison slider.
