# Featured Works source UI films

These MP4s are rendered with HyperFrames. Simpul was updated on 2026-11-18 using five screenshots provided by the portfolio owner, in the requested order, with a 15-second duration. Other project films use browser captures of their running GitHub source. `sources.json` records the repository, source revision, capture provenance and runtime limits of every clip.

Install the pinned renderer and reproduce a film:

```sh
npm install --no-save hyperframes@0.8.201
npx hyperframes render . --composition compositions/simpul.html --output ../assets/videos/simpul.mp4 --fps 24 --quality standard --workers 1 --low-memory-mode
```

Repeat for dokumen, bali, sign, autism and kada. Requires Chrome/Chromium and FFmpeg. The native video element in the portfolio loops muted, uses `object-fit: contain` (Simpul fills its frame with `cover`), pauses offscreen, and has a play/pause control and a native fullscreen option. Motion-reduction preferences keep the poster until the user chooses to play.

The sign and audio workspaces are actual FastAPI/HTML/CSS/JS project implementations. Their trained model weights are not included in their repositories; the films do not manufacture model outputs. Audio features come from an explicitly generated calibration signal. Simpul uses owner-supplied screenshots; DokumenTanya uses its repository-provided synthetic PDF. BaliTowerOps has local seed data and no configured LLM. KADA footage shows the actual frontend form-building interface, not analytics results.

Rehat (2026-11-30) is a 16-second film from four owner-supplied screenshots. Patient document previews, clinical summaries, and extracted personal text are permanently covered in the published assets. The film shows administrative checks, not document authenticity verification or a model accuracy benchmark. Render with `--composition compositions/rehat.html --output ../assets/videos/rehat.mp4`.

Rehat preview refreshed with the new upload/processing/result/delete-dialog design on 2026-11-30. The modal background is derived from the sanitized result image so no readable patient information is published.
