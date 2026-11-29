# Motion Atlas: final diagrams

The four final diagrams, how they are drawn and what each claim is checked against. The use case, user stories, live system, reflection and limitations are in the [final README](../README.md).

## Diagrams

| Diagram | Files |
| --- | --- |
| System architecture | [SVG](system-architecture.svg) · [PNG](system-architecture.png) |
| Supervisor user flow | [SVG](supervisor-user-flow.svg) · [PNG](supervisor-user-flow.png) |
| Analysis and save sequence | [SVG](analysis-and-save-sequence.svg) · [PNG](analysis-and-save-sequence.png) |
| Reopen saved analysis | [SVG](reopen-saved-analysis.svg) · [PNG](reopen-saved-analysis.png) |

## Source files

The diagrams are generated from code in [`src/`](src/): [`diagrams.mjs`](src/diagrams.mjs) defines each diagram, [`lib.mjs`](src/lib.mjs) holds the shared drawing helpers, and [`build.mjs`](src/build.mjs) writes the SVG and PNG files into this folder. The Inter and Mulish fonts are in [`src/fonts/`](src/fonts/).

```bash
node 04_final/diagrams/src/build.mjs            # from the repository root; SVG + PNG
node 04_final/diagrams/src/build.mjs --svg-only
```

PNG export renders each SVG in headless Microsoft Edge through `playwright-core`, a dev dependency of `03_app` (install `03_app` dependencies first). Pass `--channel chrome` to use Chrome.

## Visual language

Colors, type (Mulish headings, Inter body) and radii come from the app's current dark theme. Glows are left out so the diagrams stay readable on a slide.

- Solid light arrow: request / data sent. Dashed grey: response. Orange: review path. Dashed amber: failure or fallback; dashed red: error (404).
- Orange left edge on a box: route that needs a logged-in session.
- Orange-tinted box: happens only in the browser (video and pose extraction).
- Purple band (system architecture): the Worker's shared-password gate, which every browser request crosses before reaching the app or the private API.
- Sequence diagrams have a time axis on the far left; time runs downward.
- Times, scores and dates in the mock History rows and results panels are illustrative.

## Checked against the code

| Claim in the diagrams | Source |
| --- | --- |
| One shared password (`APP_PASSWORD` secret) is the only sign-in; the Worker runs first for every request; the session is a random token in a Secure, HttpOnly, SameSite=Lax cookie, hashed in D1 `app_session`, 12 h | `03_app/worker/gate.ts`, `worker/index.ts`, `wrangler.jsonc`, `migrations/0003_create_app_sessions.sql` |
| The app, analysis, History and Analytics need a session; otherwise the login page or 401 “Please log in to use Motion Atlas.” | `worker/index.ts` |
| History owner is the fixed `shared-team`, set by the Worker; the client sends no ID | `worker/history.ts`, `worker/index.ts`, `src/history.ts` |
| The video stays in the browser; MoveNet SinglePose / MultiPose Lightning at 25 fps, 17 COCO keypoints | `src/App.tsx`, `src/pose/movenet.ts`, `src/pose/coco.ts` |
| The Worker forwards keypoints to Render `POST /predict/keypoints` and returns the response unchanged | `worker/index.ts` |
| Wake-up: the app calls `GET /api/health` when a video is picked and ignores the reply; the Worker forwards it to Render `GET /health` with no session check | `src/api.ts`, `src/App.tsx`, `worker/index.ts` |
| The model server downloads its model files from Hugging Face with `snapshot_download` on the first load (Render's `/health` check at start-up), then caches them | `02_model_server/model_loader.py`, `app.py`, `render.yaml` |
| Not drawn: Cloudflare Access | Dashboard setting outside the code; to be removed in the dashboard (see the app README) |
| ONNX autoencoder; 48-frame (1.92 s) windows; returns scores, flags, start/end times and a posture summary | `02_model_server/app.py`, `src/pose/coco.ts` |
| The save is a separate `POST /api/history` (201); a failure shows “not saved” and **Try saving again**, and the results stay | `src/App.tsx`, `src/history.ts`, `worker/history.ts` |
| History: newest 20 listed, 100 kept in the shared History, summary fields only; a record outside it → 404 | `worker/history.ts` |
| Stored fields; no video, keypoints or file names | `migrations/0001_create_analysis_history.sql`, `worker/history.ts` |
| A saved analysis has no skeleton or quality checks; replay needs a local file and isn't uploaded; without one, play buttons are disabled | `src/App.tsx` |
| Multi-person: tracks A, B, C …, scored per track, uncertain identity shown as separate stretches, not saved to History | `src/components/MultiPersonAnalysis.tsx` |
| Score is movement deviation from reference data, not fatigue, workload, injury risk or safety | `MultiPersonAnalysis.tsx`, `App.tsx`, `02_model_server/app.py` |
