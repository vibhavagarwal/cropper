# AGENTS.md

Handoff notes for any coding agent or developer. `CLAUDE.md` holds the same working rules and is kept alongside this file; if you change a rule, change both.

## What this is

Cropper is a local desktop tool for a hobbyist photographer. It turns a folder of travel JPEGs into a consistent, gallery-ready set: fixed canvas with a white border, composition-aware crop, and a film or portrait look. Every photo runs through a free local pipeline; only ambiguous ones can be sent to a paid OpenAI vision call, and only when the user asks. Licence: MIT. The GitHub repo is public.

## Tech stack

Python 3.14 (developed on 3.14.7), PySide6 GUI, Pillow, NumPy, SciPy, OpenCV (`opencv-contrib-python` 4.11), `openai`, `keyring`, PyInstaller for the Windows build. Versions are pinned in `requirements.txt` and `requirements-build.txt`.

## Install, run, test, build

PowerShell, from the repo root:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python gui/main.py
```

On macOS or Linux, activate with `source .venv/bin/activate`. The exe build is Windows-only.

```powershell
python -m unittest discover -s tests -v
```

With no display, set `QT_QPA_PLATFORM=offscreen` first.

```powershell
.\build.ps1
```

Output is `dist\Cropper\Cropper.exe`. `.\build.ps1 -Console` builds a variant that shows tracebacks. `dist/` is not in git.

Escalation needs an OpenAI API key, entered in the app (stored with `keyring`) or set as `OPENAI_API_KEY`. Everything else works without one. Settings and the decision log live in `~/.cropper/`, outside the repo.

## Key files

`src/` and `gui/` are flat: modules import each other by bare name.

| Path | Purpose |
|---|---|
| `src/pipeline.py` | Orchestration: `PhotoJob`, process, re-render, escalate, manual crop |
| `src/detection.py`, `src/triage.py`, `src/crop.py` | Faces (YuNet), saliency, symmetry; escalation gate and `THRESHOLDS`; formula crop |
| `src/hp5_emulate.py` | HP5 look, grain, canvas and border layout |
| `src/moodportrait.py`, `src/face_blaze.py` | MoodPortrait look and its BlazeFace face finder |
| `src/providers/` | Provider interface (`base.py`) and OpenAI implementation |
| `src/cost.py`, `src/decision_log.py`, `src/settings.py`, `src/api_key_store.py` | Cost estimate, escalation log, settings, key storage |
| `src/models/`, `src/luts/` | Bundled face models and colour LUT |
| `gui/main.py`, `gui/main_window.py` | Entry point and stylesheet; window wiring |
| `gui/review_gallery.py`, `gui/input_panel.py`, `gui/workers.py` | Gallery cards, run settings, background threads |
| `tests/` | `unittest` suite using synthetic images |
| `tools/` | Standalone analysis and build helpers |
| `docs/pipeline-brief.md` | Pipeline design |
| `docs/filter_hp5_notes.md`, `docs/filter_moodportrait_notes.md` | Filter notes |
| `docs/adr/` | Architecture decisions |
| `.scratch/` | Specs and tickets (the issue tracker) |

## Hard rules and decisions to preserve

Product:

- Never make a paid call automatically. Escalation is an explicit user action after a worst-case cost estimate.
- Never write output automatically. Results stay in memory until Save or Save Selected.
- One bad photo must not stop a batch.
- Manual, ratio-locked crop override stays available on every processed photo.
- Escalation goes through the provider interface; do not call OpenAI from the pipeline directly.
- Input is JPEG only.
- Border and inner-ratio layout math are locked; canvas size is a parameter.
- Triage thresholds are edited in code and tuned on real batches; no settings UI for them.
- The API key goes in `keyring` or the environment, never a plaintext file.
- MoodPortrait: keep the `REMBRANDT_PROFILE` values, the `.cube`, and the switched-off options as they are. Its known visual flaws are kept on purpose. It uses Cropper's own grain.
- MoodPortrait faces come from BlazeFace loaded through OpenCV, not YuNet and not `mediapipe` (see `docs/adr/0001-blazeface-via-opencv-for-moodportrait.md`). YuNet stays for triage and cropping.
- Do not commit personal photos or secrets.

## Working rules

- Do the scoped ticket or bug fix, then stop. Do not roll on into unscoped work.
- Start new feature development in a fresh session. If work surfaces a new feature, write a spec and tickets instead of building it.
- Keep test runs scoped to the current change. Ask before running the full suite or repeated dev loops.
- Ask interview or design questions one at a time.
- Issues and specs are Markdown files: `.scratch/<feature-slug>/spec.md` and `.scratch/<feature-slug>/issues/NN-<slug>.md`, each with a `Status:` line. See `docs/agents/issue-tracker.md`.
- Domain docs layout is `CONTEXT.md` (not created yet) plus `docs/adr/`. See `docs/agents/domain.md`.

## Current status (2026-12-07)

Working: folder load and preview, processing with Stop, review gallery with width-based reflow, triage, formula and manual crop, OpenAI escalation (single and selected) with cost display and history, HP5 B&W, grain and border presets, MoodPortrait, dark theme, Windows exe build.

The test suite was not run during this handoff, so its current pass/fail state is unverified.

Many `Status:` lines in `.scratch/` are stale: tickets marked "ready", "requested" or "spec only, not started" are often already implemented. Check the code and `git log` before starting one.

## Known issues

- A card created by "Load folder" keeps its per-card Escalate button disabled after processing, even if flagged (`gui/review_gallery.py`; `.scratch/gallery-card-bugs/`). The selection checkbox does update.
- The "symmetry score is ambiguous" band (0.55 to 0.80) may flag too many photos (`.scratch/face-detection-tuning/issues/02-symmetry-ambiguous-band-may-be-too-wide.md`).
- MoodPortrait is tuned only on medium-brown skin, and its two-face behaviour has not been reviewed on real two-person photos. `docs/filter_moodportrait_notes.md` still says only the largest face is used; the README says up to two.
- README is partly out of date: it lists an edge-touching saliency trigger that was removed, says the border is fixed at 2% (it is now a preset, default medium), and says there is no packaging although `build.ps1` exists.
- `tools/moodportrait_parity.py` needs test files from the separate FujiVibe project, which is not in this repo.
- No CI, installer or code signing.

## Next steps

Not committed work; confirm with the user first.

1. "Original size" output mode: specified, not built (`.scratch/original-size-output/`, status needs-triage). Confirm its reading of the locked layout rule before starting.
2. Fix the stale Escalate button.
3. Tune triage thresholds on real batches.
4. Refresh the README and stale ticket statuses.
5. Roadmap ideas: more film looks, per-photo look overrides, a second provider, Batch API escalation.
