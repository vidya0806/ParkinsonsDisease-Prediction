# Parkinson's Disease Early Detection System

A web application that screens for early signs of Parkinson's Disease (PD) by analyzing handwriting and drawing samples with a fine-tuned VGG16 deep learning model.

> **Disclaimer:** This tool is for screening and research purposes only. It is not a medical device and does not provide a diagnosis. Always consult a qualified healthcare professional.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Risk Levels](#risk-levels)
- [Privacy](#privacy)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [License](#license)

---

## Overview

Parkinson's Disease affects more than 10 million people worldwide. Changes in handwriting, such as smaller letters (micrographia), shaky lines, and uneven spirals, can appear before other motor symptoms become obvious.

This project lets a user:

1. Enter basic patient information.
2. Upload 5 handwriting/drawing samples.
3. Get a risk score, per-image analysis, and age-aware recommendations.
4. Export the results as a PDF report.

---

## Features

**Frontend**
- Landing page with educational content and statistics
- Multi-step assessment flow (patient info, image upload, results)
- Age-aware warnings and contextual messages
- Drag-and-drop upload with 5 task-specific boxes
- Client-side validation (JPG/PNG only, max 5 MB each, exactly 5 images)
- Image compression before upload
- Animated loading screen with progress stages
- Circular risk indicator with color-coded levels
- Per-image scores and notes
- Detailed metric breakdown with charts
- PDF report download, email-to-doctor form, and local save
- Responsive layout (phone, tablet, desktop) with accessibility in mind (WCAG 2.1 AA target)

**Backend**
- Flask REST API
- Image preprocessing (RGB, 100x100, normalized)
- Per-image prediction using a fine-tuned VGG16 model
- Age-based and history-based score adjustment
- Confidence score and personalized recommendations
- Health check endpoint

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, TypeScript, Vite |
| UI | shadcn/ui, Tailwind CSS |
| Forms | React Hook Form |
| Animation | Framer Motion |
| Charts | Recharts |
| Reports | jsPDF |
| Backend | Python, Flask, Flask-CORS |
| ML | TensorFlow / Keras (VGG16, fine-tuned) |
| Image handling | Pillow, NumPy |

---

## How It Works

### Assessment tasks

The user uploads exactly 5 photos, taken on plain white paper with a black pen in good lighting:

1. Spiral drawn clockwise
2. Spiral drawn counterclockwise
3. The sentence "The quick brown fox jumps"
4. Connecting dots in sequence
5. Signature

### Backend pipeline

1. Receive 5 images and patient metadata.
2. Convert each image to RGB, resize to 100x100, scale pixel values to 0-1.
3. Run each image through the VGG16 model.
4. Average the PD probabilities across the 5 images.
5. Apply adjustments:
   - Age under 40: score reduced and flagged as preliminary
   - Age 40-60: standard score with an early-onset note
   - Age over 60: standard score
   - Existing tremors or motor difficulty: score reduced slightly
6. Convert to a 0-100 risk percentage and assign a risk level.
7. Return per-image scores, summary metrics, recommendations, and a confidence value.

### About the detailed metrics

Tremor, micrographia, spiral consistency, line waviness, and speed variation are **estimates derived from the model's per-image outputs**. They are not direct physical measurements of the handwriting. Treat them as indicative only.

---

## Project Structure

```
.
├── frontend/
│   ├── src/
│   │   ├── components/      # UI components
│   │   ├── pages/           # Landing, Assessment, Results, Privacy
│   │   ├── lib/             # Validation, compression, PDF export
│   │   └── main.tsx
│   ├── package.json
│   └── tailwind.config.ts
│
├── backend/
│   ├── app.py               # Flask API
│   ├── requirements.txt
│   └── vgg16_parkinson_finetuned.keras   # trained model (add manually)
│
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js 18 or newer
- Python 3.9 or newer
- The trained model file `vgg16_parkinson_finetuned.keras`

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Set up the backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Place the model file in the `backend/` folder:

```
backend/vgg16_parkinson_finetuned.keras
```

Start the server:

```bash
python app.py
```

The API runs at `http://localhost:5000`.

Example `requirements.txt`:

```
flask
flask-cors
tensorflow
numpy
pillow
```

### 3. Set up the frontend

```bash
cd frontend
npm install
npm run dev
```

The app runs at `http://localhost:5173` (default Vite port).

Create a `.env` file in `frontend/` if the API is not on the default address:

```
VITE_API_URL=http://localhost:5000
```

---

## API Reference

### `POST /api/predict`

Content type: `multipart/form-data`

| Field | Type | Description |
|-------|------|-------------|
| `images` | File x 5 | Exactly 5 images (JPG/PNG) |
| `age` | number | 18-100 |
| `gender` | string | Male, Female, Other, Prefer not to say |
| `handedness` | string | Right-handed, Left-handed, Ambidextrous |
| `medicalHistory` | boolean | Existing tremors or motor difficulties |
| `familyHistory` | boolean | Family history of PD |

**Example response**

```json
{
  "success": true,
  "overallRisk": 42.5,
  "riskLevel": "moderate",
  "confidence": 78.3,
  "individualScores": [
    {
      "imageId": 1,
      "taskType": "Clockwise Spiral",
      "score": 45.1,
      "notes": "Clockwise Spiral: Minor irregularities observed"
    }
  ],
  "detailedMetrics": {
    "tremorScore": 40.2,
    "micrographiaScore": 35.0,
    "spiralConsistency": 5.4,
    "lineWaviness": 38.7,
    "speedVariation": 6.1
  },
  "ageAdjusted": true,
  "ageContext": "Early-onset range - consider additional screening if elevated",
  "recommendations": [
    "Schedule appointment with neurologist within 3-6 months"
  ],
  "timestamp": "2024-01-01T12:00:00"
}
```

Returns `400` if the number of images is not exactly 5, and `500` on processing errors.

### `GET /api/health`

Returns the server and model status.

```json
{ "status": "healthy", "model": "loaded", "version": "1.0.0" }
```

---

## Risk Levels

| Score | Level | Suggested action |
|-------|-------|------------------|
| 0-30% | Low | Continue monitoring, repeat annually |
| 31-60% | Moderate | See a neurologist within 3-6 months |
| 61-85% | Elevated | Consult a healthcare provider |
| 86-100% | High | Seek medical evaluation soon |

---

## Privacy

- Uploaded images are processed to produce a result and are not intended to be stored on the server.
- "Save Results" keeps data only in the user's own browser (local storage).
- If you deploy this project, you are responsible for meeting the legal and regulatory requirements that apply to health data in your region (for example HIPAA or GDPR). This repository does not claim compliance with any standard.

---

## Limitations

- This is a screening aid, not a diagnostic tool.
- Accuracy depends on the training data and on photo quality (lighting, paper, pen, camera angle).
- Handwriting changes can have many causes besides Parkinson's Disease, including essential tremor, injury, fatigue, and age-related changes.
- Results are less reliable for people under 40.
- The model has not been clinically validated.

---

## Roadmap

- Clinical validation with a larger, more diverse dataset
- Real handwriting feature extraction (tremor frequency, stroke width, pen pressure) to replace estimated metrics
- Multi-language support
- Docker setup for one-command deployment
- Automated tests for the API and UI

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## License

Add your chosen license here (for example MIT) and include a `LICENSE` file in the repository.

---

&copy; 2024 Parkinson's Early Detection System. All rights reserved.
