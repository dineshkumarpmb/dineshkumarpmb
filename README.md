## Dinesh Kumar

**Python · PyTorch · FastAPI · React** — I build multimodal ML systems and the services around them.

Currently focused on temporal deepfake localization: not *whether* a video was manipulated, but
*which seconds* were.

---

### 🎬 Audio-Visual Temporal Forgery Detection & Localization

> **In active development — Phase 0 of 16.** No trained model yet; every results table in the
> repo is an empty template until a number has actually been measured.

Modern deepfakes don't replace a whole video — they alter two seconds of lip motion and splice in
matching synthetic speech. A binary "fake" verdict dilutes that 10:1 into the noise floor and tells
a moderator nothing actionable. This project outputs **time intervals**.

**Engineering decisions worth reading:**

- **Two-stage design driven by a measured constraint.** Profiling showed 5.94 GB of system RAM — not
  the 4 GB of VRAM — was the binding limit; decoding video inside the training loop exhausts it.
  So feature extraction runs once offline and is cached, leaving Stage B training at ~10–45 min
  per run. That's what makes a full ablation matrix runnable at all.
- **Alignment as an array index, not an interpolation.** `hop_length=640` at 16 kHz is exactly
  40 ms — exactly one frame at 25 fps — so audio and video features line up by construction.
- **Frozen visual backbone → cross-modal attention → Transformer → classification + localization heads.**
- **Dataset:** LAV-DF, 136,304 videos with per-video ground-truth manipulation intervals.

**Stack:** Python · PyTorch · FastAPI · React + Vite · pytest · pydantic-validated configs · pre-commit/ruff

→ **[Read the repository](https://github.com/dineshkumarpmb/Audio-Visual-Temporal-Forgery-Detection---Localization)**

---

### Tools I've used in real code

| | |
|---|---|
| **Languages** | Python, JavaScript, SQL |
| **ML** | PyTorch, NumPy, computer vision, audio feature extraction |
| **Backend** | FastAPI, REST API design |
| **Frontend** | React, Vite |
| **Engineering** | Git, pytest, ruff, pre-commit, Makefile-driven reproducible setup |

*Currently learning: Docker, PostgreSQL, model deployment.*

---

### Contact

Open to Python / ML engineering roles.

📧 your.email@example.com · 💼 [LinkedIn](https://linkedin.com/in/YOUR-HANDLE)
