# Asana Lens - AI-Based Yoga Pose Detection and Classification System
Project ID **CSEAIML2026-P38**

Detects 33 body landmarks with MediaPipe, classifies the yoga pose with a trained scikit-learn model, computes joint
angles, and returns a 0-100 alignment score with corrective feedback for webcam, photo and video input.

> **Read this first - what is and is not verified**
> This repository was built in a sandbox with **no internet access**. The ML pipeline, posture engine, security
> helpers and service layer were executed and tested (45 tests pass). The **FastAPI routes, database layer, React
> frontend, WebSocket and MediaPipe landmarker were written but never run** because their dependencies/model file could
> not be installed. Expect some first-run fixes. See [`documentation/DEVELOPMENT_LOG.md`](documentation/DEVELOPMENT_LOG.md).

## Objectives
Real-time, photo and video pose detection; interpretable posture scoring from measured joint angles; per-user history and
analytics; extensible pose registry; honest reporting of model quality.

## Features
| Feature | Status |
|---|---|
| Pose classifier (RF / SVM / MLP compared, best saved) | Trained and evaluated |
| Joint angles, 12-pose reference rules, 0-100 scoring, feedback | Implemented and tested |
| Image/video pipeline (OpenCV decode, frame sampling, aggregation) | Tested with stubbed landmarker |
| MediaPipe landmark extraction | Written, **not run** |
| Auth (scrypt + JWT), history, dashboard, admin, contact APIs | Written, **not run** |
| Live webcam via WebSocket | Written, **not run** |
| React pages: Home, Login, Register, Dashboard, Live, Upload, Library, Analytics, History, About, Contact | Written, syntax-checked, **not built** |
| Docker / Render / Vercel config | Written, **not deployed** |

## Architecture
```
Browser (React) --getUserMedia--> JPEG frames --WebSocket--> FastAPI
                                                    |
        MediaPipe Pose Landmarker -> landmarks (33)
             |-> normalise (hip-centre, torso-scale) -> 81 features -> classifier -> pose + confidence
             |-> aspect-correct geometry -> joint angles -> rule scoring -> score + feedback
SQLite/MySQL <- users, yoga_poses, practice_sessions, posture_feedback, contact_messages
```
```
backend/app/{main,config}.py  ai/ database/ models/ schemas/ routes/ services/ core/    backend/tests/
frontend/src/{components,pages,layouts,services,hooks,context,utils,assets}
dataset/  trained_models/  training/  scripts/  documentation/  render.yaml  .env.example
```
Webcam capture happens in the **browser**; the server never touches camera hardware. Hosted webcam use requires HTTPS.

## Tech stack
React 18 + Vite + Tailwind 3 + React Router + Axios + Chart.js; FastAPI + SQLAlchemy 2 + Pydantic 2 + PyJWT;
OpenCV, MediaPipe, scikit-learn, NumPy, Pandas; SQLite (dev) / MySQL (prod via PyMySQL).
(TensorFlow/PyTorch was not used: the scikit-learn MLP met the need; the optional network was not implemented.)

## Dataset
Yoga-82 skeleton landmarks supplied with the project; **source and licence not verified**; **no Tadasana class**.
Details: [`dataset/README.md`](dataset/README.md).

## AI/ML workflow
Load `.npy` landmarks (corrupt files skipped and counted) -> map to 11 poses + `other` -> hip-centre / torso-scale
(same transform as the dataset) -> mirror augmentation (train only) -> 81 features -> train RF, SVM, MLP -> select on
validation macro-F1 -> report test once -> save `trained_models/pose_classifier.joblib`.

## Model evaluation (real results, test split)
| Model | Test accuracy | Test macro-F1 |
|---|---|---|
| Random Forest | 94.3% | 90.6% |
| SVM (RBF) | 93.3% | 90.2% |
| **MLP (selected)** | **95.2%** | **91.4%** |

Caveats (important): `other` is 65% of samples; per-pose test sets are tiny (7-29); splits are not group-aware (no
subject IDs); never evaluated on real images. Full report: [`documentation/MODEL_EVALUATION.md`](documentation/MODEL_EVALUATION.md).

## Posture scoring
Score per joint = 100 inside the reference range, falling linearly to 0 at `tol` degrees outside it. Overall = weighted
mean. Asymmetric poses are scored with either side leading. Ranges live in `backend/app/ai/pose_registry.py` and were
calibrated on the train split (rule check on test split in the evaluation report; weakest: Utkatasana, Bhujangasana).
**Scores are visual alignment estimates, not a medical assessment or a guarantee of safety.**

## Installation
```bash
# Backend (Python 3.11+)
python -m venv .venv && source .venv/bin/activate
pip install -r backend/requirements.txt
python scripts/download_pose_model.py            # MediaPipe model (internet needed) -> trained_models/pose_landmarker.task
cp .env.example .env                              # then edit SECRET_KEY etc.
# Frontend (Node 18+)
cd frontend && cp .env.example .env && npm install
```
**Model + dataset:** the trained model is included (`trained_models/pose_classifier.joblib`). To retrain, extract the dataset
(see `dataset/README.md`) and run `python training/train_model.py`.

## Run
```bash
cd backend && uvicorn app.main:app --reload --port 8000     # API docs: http://localhost:8000/docs
cd frontend && npm run dev                                   # http://localhost:5173
```
Database: SQLite file is created automatically on first start and the 12 poses are seeded. For MySQL set
`DATABASE_URL=mysql+pymysql://user:pass@host:3306/yoga` (tables auto-created; use Alembic for migrations in a real deployment).
Make an admin by registering with an email listed in `ADMIN_EMAILS`.

## Environment variables
`APP_ENV`, `SECRET_KEY` (required in production), `ACCESS_TOKEN_EXPIRE_MINUTES`, `DATABASE_URL`, `CORS_ORIGINS`,
`ADMIN_EMAILS`, `CLASSIFIER_PATH`, `POSE_LANDMARKER_PATH`, `MAX_IMAGE_MB`, `MAX_VIDEO_MB`, `MAX_VIDEO_FRAMES`; frontend `VITE_API_URL`.

## API (all under `/api`; JWT bearer unless noted)
| Method | Path | Notes |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | public; returns token + user |
| GET | `/auth/me` | |
| GET | `/detection/poses` | public pose library incl. reference rules |
| POST | `/detection/image` | multipart `file`, optional `target_pose`; jpg/png/webp/bmp <= 8 MB |
| POST | `/detection/video` | multipart; mp4/mov/avi/webm/mkv <= 60 MB; <= 60 sampled frames |
| WS | `/detection/live?token=JWT` | client sends `{type:"frame",image:<base64 jpeg>,target_pose,seq}` |
| POST | `/analysis/posture` | score supplied landmarks against a pose |
| GET | `/analysis/history` | |
| GET | `/dashboard/stats`, `/dashboard/progress?days=30` | |
| GET/POST | `/history` | |
| DELETE | `/history/{id}` | own sessions only |
| GET | `/admin/overview`; PUT `/admin/poses/{id}` | admin only |
| POST | `/contact`; GET `/health` | public |

## Security and privacy
scrypt password hashing; JWT; ownership checks on history; upload type/extension/size limits; temp-file cleanup;
CORS allow-list; security headers; frames processed in memory and **never stored** (only scores/feedback you choose to
save). Not implemented: login rate limiting, email verification, password reset, token revocation.

## Testing
```bash
cd backend && python -m unittest discover -s tests -t . -v   # runs without FastAPI: 45 pass; API module skipped
cd backend && pytest -v                                      # after installing requirements: also runs API tests
cd frontend && npm test                                      # vitest (not yet run)
```

## Deployment
- **Backend (Render):** `render.yaml` Docker blueprint; build context is the repo root. Set `CORS_ORIGINS` to the Vercel URL,
  `DATABASE_URL` to MySQL, `ADMIN_EMAILS`. Health check: `/health`. Free tiers may be too slow/small for MediaPipe; the
  model file `pose_classifier.joblib` (~0.6 MB) is committed and copied into the image; the MediaPipe `.task` is downloaded at build time.
  Render disks are ephemeral: do not rely on SQLite there.
- **Frontend (Vercel):** root directory `frontend`, build `npm run build`, output `dist`, env `VITE_API_URL=https://<render-url>`.
  Webcam requires HTTPS (Vercel provides it); the WebSocket uses `wss://` automatically.

## Screenshots
Not available: the frontend could not be built or run in the build environment.

## Future enhancements
Tadasana data; end-to-end evaluation on real images; group-aware splits with source IDs; Alembic migrations; rate limiting;
temporal smoothing/hold-time tracking; optional PyTorch sequence model; more poses via the registry.
