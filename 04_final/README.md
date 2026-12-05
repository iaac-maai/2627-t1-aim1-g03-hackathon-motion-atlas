# Hackathon — Motion Atlas
## Movement Deviation Review for Construction Work

The final hand-in for Motion Atlas: the use case, the live system, the diagrams, our reflection and the limitations. Diagram notes (visual language, source files and checks against the code) are in [`diagrams/README.md`](diagrams/README.md). Verification evidence is in [`PROOFS.md`](PROOFS.md), and the final presentation is [`GRP3_Hackaton_Motion_Atlas.pptx`](GRP3_Hackaton_Motion_Atlas.pptx).

## Use case
Motion Atlas helps a site supervisor review video windows where movement differs from the model’s reference. A flag is a prompt for human review, not a fatigue, injury-risk, or safety assessment.

## User stories
- **Site supervisor (shown in the supervisor user flow):** As a site supervisor, I want to review the video windows where a worker’s movement differs from the model’s reference, so I can decide what to look at more closely.
- **Construction worker being recorded (not yet supported in the app):** As a construction worker whose video is analyzed, I want to understand what is processed, what is stored, and who can view my results, so I can discuss flagged moments with my supervisor.

  The diagrams already answer the first two parts:
  - **Browser → Worker:** the video stays in the browser. The browser sends only the extracted keypoint JSON (per frame: x, y and confidence for 17 points), along with the session cookie from the team-password login.
  - **Worker → Render:** the Worker checks the session and the payload size, then forwards the same keypoint JSON to `POST /predict/keypoints`. It sends no cookie, user ID or account details. Render returns the window scores, flags and times.
  - **Worker → D1 (History):** a separate save stores summaries and window scores, not video, keypoints or file names. Render is not involved.

  History is shared: everyone who logs in with the team password can see, open and delete every saved record. The owner field holds the fixed value `shared-team`, not anyone's identity and not the worker in the video, and records hold no worker name or ID. The app has no consent step and no worker account or view, so sharing results with the worker happens outside the app.

## Live system
- App: https://motion-atlas.motion-atlas-team3.workers.dev/
- Model server: https://construction-safety-model-api.onrender.com
- Model artifacts: https://huggingface.co/iaac-maai/2627-t1-aim1-g03-motion-atlas-movement-autoencoder

## How a visitor gets in
The app's only sign-in is **one shared team password**, checked by the Worker (`03_app/worker/gate.ts`). The Worker runs before every request, so a visitor without a session gets a small login page and none of the app. A correct password sets a 12-hour session cookie (`Secure`, `HttpOnly`, `SameSite=Lax`). After that, the app, analysis, History and Analytics work; without the cookie, private API routes answer 401 "Please log in to use Motion Atlas." There are no individual accounts, no sign-up and no email codes. Details: [app README, Login](../03_app/README.md#login-one-shared-team-password).

**Cloudflare Access, if still enabled.** Until 27 November 2026 the live hostname was also behind a Cloudflare Access application (a `302` to an email one-time-code login on `*.cloudflareaccess.com`, checked with `curl -i`). Access is set in the Cloudflare dashboard, not in this repository, so the code can't remove it. While it stays on, visitors pass its email code first and then the team password. The dashboard steps to remove it are in the [app README](../03_app/README.md#cloudflare-access-dashboard-only).

## Shared team password (brief section 7.2)
The brief requires that "the shared password from Wednesday stays required for everyone." Motion Atlas now meets this directly. The password is the Worker secret `APP_PASSWORD` (set with `wrangler secret put`, never in Git), checked on the server, and required for the page and every private API route. The password and test details are given in the course hand-in, never in the repository.

## Model start-up and wake-up
- **Model download.** Render runs `02_model_server` with `HF_KEYPOINT_REPO` / `HF_IMU_REPO` set in its dashboard (`render.yaml` declares them with `sync: false`, so the values aren't in Git). The first time a model is loaded, `model_loader.py` calls `huggingface_hub.snapshot_download` to fetch `model.onnx`, `scaler.npz` and `config.json` from that repo, then caches them for the life of the process. Render's start-up health check (`healthCheckPath: /health`) is normally that first load. The live repo ID is not verifiable from the repository; the published model is linked above.
- **Wake-up call.** Render's free plan sleeps when idle. When the user picks a video, the app sends `GET /api/health` (`03_app/src/api.ts`, `wakeModelServer`) and ignores the reply. The Worker forwards it to Render `GET /health` without a session check, and `/health` loads both models. Pose extraction runs in the browser meanwhile, so the server is often awake by the time the keypoints are sent. `/api/health` is the one API route that works without the team password.

## Final diagrams
Each diagram has an editable SVG and a PNG.

- System architecture: [SVG](diagrams/system-architecture.svg) · [PNG](diagrams/system-architecture.png)
- Supervisor user flow: [SVG](diagrams/supervisor-user-flow.svg) · [PNG](diagrams/supervisor-user-flow.png)
- Analysis and save sequence: [SVG](diagrams/analysis-and-save-sequence.svg) · [PNG](diagrams/analysis-and-save-sequence.png)
- Reopen saved analysis: [SVG](diagrams/reopen-saved-analysis.svg) · [PNG](diagrams/reopen-saved-analysis.png)

## Reflection
- **What is clear:** We now understand the full path from video to review: pose keypoints are extracted in the browser, the model scores short windows, and the supervisor reviews the flagged moments. A flag means movement differs from the model’s reference; it does not tell us why.

- **What is still unclear:** We have not yet shown how well the model generalizes to different workers, camera angles, and real site conditions. We also need stronger evidence for multi-person identity tracking, where people can be missed or confused.

- **What we would do next:** We would test the system on a larger, more varied set of site videos with labelled people and review moments. We would compare pose extraction methods on the same clips, measure how often the model’s flags match human review, and improve tracking before relying on per-person results.

## Limitations
- The model flags movement that differs from its reference; it does not identify the cause or diagnose fatigue, injury risk, or safety.
- Multi-person tracking may miss people or confuse identities; check the tracks before interpreting them.
- History stores summaries and window scores for single-person analyses, not video or keypoints. Multi-person results are not saved to History.
