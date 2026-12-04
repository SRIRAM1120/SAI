# MedVision AI

MedVision AI is an academic medical-image analysis application. Its skin-analysis endpoint only runs when a compatible trained model and matching artifacts are available. No trained skin dataset/model is included, so the endpoint returns “model unavailable” until one is trained and installed; it does not fabricate predictions.

## Requirements
- Windows 10/11
- Node.js 20+ and npm
- Python 3.12+

## Setup

```powershell
cd "C:\Users\srira\OneDrive\Desktop\CSA47 CAP\medvision-ai\backend"
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

In a second terminal:

```powershell
cd "C:\Users\srira\OneDrive\Desktop\CSA47 CAP\medvision-ai\frontend"
npm install
npm run dev
```

Open `http://localhost:5173`.

The backend creates missing tables and applies the supported SQLite column migrations when it starts. To point the frontend at another backend URL, copy `frontend\.env.example` to `frontend\.env.local`, set `VITE_API_URL`, then restart Vite.

The built-in Flask server is for local development only. For deployments, use a production WSGI server and set a stable `SECRET_KEY`, restricted `CORS_ORIGINS`, and persistent `RATELIMIT_STORAGE_URI` (for example, Redis) for multi-worker rate limiting.

## Demo account
- Patients register from the sign-in screen. New accounts remain pending until an administrator reviews and approves them from **Users**; sign-in and image analysis are unavailable until approval.

## Secure administrator setup

The public demo administrator password has been removed. Create the first administrator interactively:

```powershell
cd "C:\Users\srira\OneDrive\Desktop\CSA47 CAP\medvision-ai\backend"
.\.venv\Scripts\Activate.ps1
$env:SECRET_KEY = "replace-with-a-long-random-secret"
flask --app app create-admin
```

Enter an administrator email, name, and password of at least 12 characters. Do not use the known demo password or commit credentials.

## Password reset email

Configure SMTP before starting the backend so password reset links can be delivered. The link expires after 15 minutes and can only be used once.

```powershell
$env:SMTP_HOST = "smtp.example.com"
$env:SMTP_PORT = "587"
$env:SMTP_USER = "your-smtp-user"
$env:SMTP_PASSWORD = "your-smtp-password"
$env:MAIL_FROM = "MedVision AI <no-reply@example.com>"
$env:FRONTEND_URL = "http://localhost:5173"
```

The forgot-password screen gives the same response whether or not an account exists. If SMTP is unavailable, the backend logs the delivery error and does not leave an active reset token behind.

For Gmail, enable 2-Step Verification and create an App Password in your Google Account security settings. Use the resulting 16-character App Password as `SMTP_PASSWORD`; do not use your regular Google password. Keep SMTP credentials and `SECRET_KEY` out of source control. Configure the same stable `SECRET_KEY` across backend restarts so existing sessions remain valid.

## Train the skin model

Collect properly labeled, consented images with a license suitable for your use. Keep patient identities out of file names and metadata. Split images by patient (not randomly by individual image) to reduce leakage between training, validation and test sets. The project includes no dataset or model weights.

Install the model/training dependencies:

```powershell
cd "C:\Users\srira\OneDrive\Desktop\CSA47 CAP\medvision-ai\backend"
pip install -r ai\requirements-training.txt
```

Place images in this folder structure. Use only categories for which your data has labels, but include at least two supported skin classes and the `unsupported_image` rejection class in every split:

```text
dataset\skin\
  train\
    acne\
    eczema\
    unsupported_image\
  validation\
    acne\
    eczema\
    unsupported_image\
  test\
    acne\
    eczema\
    unsupported_image\
```

Available folder-name mappings are in `backend/ai/train_skin_model.py`: `acne`, `fungal_infection`, `eczema`, `psoriasis`, `rosacea`, `impetigo`, `scabies`, `vitiligo`, `warts`, `normal_other`, and `unsupported_image`. The class list written to `class_labels.json` contains only classes actually found in the training split. The rejection class should contain diverse non-skin and otherwise unsupported images; the model cannot reliably reject out-of-distribution images if it was not trained and evaluated for that purpose.

Train EfficientNetB0 using ImageNet transfer learning, augmentation, validation-based early stopping, a held-out test evaluation, and a validation-derived uncertainty threshold:

```powershell
python ai\train_skin_model.py --dataset ..\dataset\skin
```

The script writes `skin_disease_model.keras`, `class_labels.json`, and `skin_model_metadata.json` under `backend\ai\trained_models`. Restart Flask after training. Set `SKIN_MODEL_PATH`, `SKIN_CLASS_LABELS_PATH`, and `SKIN_MODEL_METADATA_PATH` environment variables to use alternate locations. The frontend’s **AI Model Management** screen reports whether a compatible skin model is loaded.

## Skin analysis API
- `POST /api/skin/analyze` — authenticated multipart `image` upload; returns top supported classes, scores, uncertainty/rejection state, and actual Grad-CAM assets. Returns HTTP 503 when model artifacts are unavailable.
- `GET /api/skin/history` — authenticated, user-scoped analysis history.
- `GET /api/skin/report/<id>` — authenticated PDF report.
- `GET /api/skin/model-info` — authenticated model status, labels and validation-derived threshold.

The `unsupported_image` output can only be used as a rejection class when included in labeled training data. Low top-class confidence yields “Unable to determine — professional evaluation recommended.” Basic image checks do not prove that an uploaded photograph depicts skin.

No trained model or dataset is bundled, so skin matching remains unavailable until a compatible model is trained and installed. User uploads are stored as analysis records for the user and administrator; they are not automatically added to model-training data. Only add consented, correctly labeled images to the training dataset and retrain/evaluate the model before expecting them to affect future matches. Unsupported images are rejected with an invalid-image message instead of being saved as a scan result.

## Safety and limitations

All model outputs are educational/research results, not diagnoses or treatment recommendations. The validation threshold is a model-specific uncertainty heuristic, not evidence of clinical performance. Do not use the project for patient care or claim clinical accuracy without appropriate dataset governance, external validation and regulatory review.

The existing general medical image routes remain separate and may run in demonstration mode. The skin-photo category no longer returns demonstration predictions.

## Health assistant

The authenticated **Health Assistant** uses the curated disease FAQ to share educational information about related conditions, general precautions, possible clinical assessments, warning signs, and source links. It matches keywords; it is not a generative medical AI, does not diagnose, and cannot determine the cause of symptoms. The disease entries are not clinician-reviewed. Seek personalized guidance from a qualified healthcare professional, and contact local emergency services for urgent symptoms. Chat history is private to the signed-in user and can be deleted from the assistant screen.

## Database migration and verification

Back up `backend\medvision.db` before upgrading an existing installation. On startup, the app creates missing tables and applies the supported SQLite column additions; existing image, prediction, explanation and report tables are retained. The migration runs when `python app.py` starts. The SQLAlchemy schema change is not a substitute for a production migration tool when moving to another database.

Run focused backend tests and frontend checks from their respective folders:

```powershell
# backend
.\.venv\Scripts\python.exe -m unittest discover -s tests -v

# frontend
npm run lint
npm run build
```

For manual access-control checks, create an administrator with the CLI command above, register a patient, approve the patient from **Users**, and verify the patient cannot open `/admin/*`. Block the patient and verify both an existing session and a new sign-in are rejected; unblock and verify sign-in works. Refresh protected routes and confirm the role-appropriate dashboard loads. Password-reset email delivery requires valid SMTP credentials; the backend tests mock delivery and do not verify a real provider.
