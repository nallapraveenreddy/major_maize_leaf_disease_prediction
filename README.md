# Maize Leaf Disease Prediction

A Flask web application that classifies maize leaf diseases from uploaded leaf images using a TensorFlow/Keras Convolutional Neural Network (CNN), validates soil Nitrogen (N), Phosphorus (P), and Potassium (K) levels, and generates a downloadable PDF diagnostic report.

---

## Features

- **Leaf Disease Classification**: Classifies an uploaded maize leaf image into one of four classes:
  - `Northern_Leaf_Blight`
  - `Common_Rust`
  - `Gray_Leaf_Spot`
  - `Healthy`
- **Soil NPK Validation**: Checks user-entered Nitrogen, Phosphorus, and Potassium values against target ranges:
  - **Nitrogen (N)**: `120` – `220`
  - **Phosphorus (P)**: `60` – `90`
  - **Potassium (K)**: `40` – `180`
- **Web Interface & Preview**: Displays the predicted class, NPK validation status, and uploaded leaf image preview, along with a built-in Help modal (`templates/index.html`).
- **PDF Report Download**: Generates a PDF report (`/download_pdf`) containing the prediction, NPK validation summary, and uploaded leaf image using `reportlab`.

---

## Tech Stack

- **Backend**: Flask `3.0.0`, Gunicorn
- **Deep Learning**: TensorFlow CPU `2.18.0` (Keras 3), NumPy (`>=1.26.4,<2.0.0`)
- **Image & PDF Processing**: Pillow `10.0.0`, ReportLab
- **Python**: `3.10.13` (configured in `.python-version`, `runtime.txt`, and `Dockerfile`; compatible with Python `3.10`–`3.12`)

---

## Model & Dataset Overview

### Model (`models/leaf_disease_model.h5`)
- Saved with **Keras 3.8.0** (`Sequential` CNN, `224x224x3` RGB input normalized to `[0, 1]`):
  - `Conv2D(32, 3x3, relu)` → `MaxPooling2D(2x2)`
  - `Conv2D(64, 3x3, relu)` → `MaxPooling2D(2x2)`
  - `Conv2D(128, 3x3, relu)` → `MaxPooling2D(2x2)`
  - `Flatten` → `Dense(128, relu)` → `Dropout(0.5)` → `Dense(4, softmax)`

### Dataset (`dataset/`)
- **Images (`dataset/images/`)** — 1,384 images across 4 folders:
  - `Blight`: 420 images
  - `Common_Rust`: 450 images
  - `Gray_Leaf_Spot`: 304 images
  - `Healthy`: 210 images
- **IoT Sensor Data (`dataset/iot/Sensor_values.csv`)**:
  - 198 sample records with columns: `Nitrogen (N)`, `Phosphorus (P)`, `Potassium (K)`, `Temperature`, `Humidity`, `Soil_Moisture`, `Rainfall`, `Disease_Class`.

---

## Project Structure

```text
Maize_Leaf_disease_prediction/
├── app.py                   # Flask app, model loading, routes (/, /predict, /download_pdf)
├── Dockerfile               # Container config for Render / Hugging Face Spaces
├── requirements.txt         # Python dependencies
├── runtime.txt              # Python runtime pin (python-3.10.13)
├── .python-version          # Python version pin (3.10.13)
├── models/
│   └── leaf_disease_model.h5
├── dataset/
│   ├── images/              # Class-organized leaf image dataset
│   └── iot/
│       └── Sensor_values.csv
├── static/
│   ├── style.css
│   ├── images/
│   │   └── college_logo.jpg
│   └── uploads/             # Uploaded leaf images used for inference & preview
├── templates/
│   └── index.html           # Web UI template
└── temp/                    # Sample leaf images
```

---

## Initial Setup & How to Run Locally

### Prerequisites
- **Python 3.10 – 3.12** installed and available on `PATH` (TensorFlow `2.18.0` does not support Python 3.13+).
- `pip` and `venv` (included with standard Python installations).

### 1. Open the Project Directory
```powershell
cd D:\Praveen\Projects\Maize_Leaf_disease_prediction
```

### 2. Create and Activate a Virtual Environment (First-Time Setup)
**Windows (PowerShell):**
```powershell
python -m venv myenv
.\myenv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv myenv
source myenv/bin/activate
```

### 3. Install Dependencies (First-Time Setup)
```powershell
pip install -r requirements.txt
```

### 4. Run the Application
With `myenv` activated:
```powershell
python app.py
```

Or run directly without activating:
```powershell
.\myenv\Scripts\python.exe app.py
```

Once started, open your browser and go to:
```text
http://127.0.0.1:5000
```

### Environment Variables (Optional)
- `PORT`: Port to bind the Flask server on when running `python app.py` (default: `5000`).
- `FLASK_DEBUG`: Set to `true` to enable Flask debug mode locally (default: `false`).

Example in PowerShell:
```powershell
$env:FLASK_DEBUG="true"
$env:PORT="5000"
python app.py
```

---

## Running with Docker / Deployment

The included `Dockerfile` uses `python:3.10-slim` and runs Gunicorn bound to `${PORT:-7860}` (supporting both **Render**, which injects `PORT`, and **Hugging Face Spaces**, which uses `7860` by default):

```powershell
docker build -t maize-leaf-app .
docker run -p 7860:7860 maize-leaf-app
```

Then open `http://127.0.0.1:7860`.

---

## Routes Summary

| Route | Method | Description |
| --- | --- | --- |
| `/` | `GET` | Renders the upload & NPK input form (`templates/index.html`) |
| `/predict` | `POST` | Validates NPK values, runs CNN prediction on uploaded image, stores result in session |
| `/download_pdf` | `GET` | Generates and downloads `result_report.pdf` with prediction, NPK status, and leaf image |

---

## Credits

- **Developed By**:
  - V. Revanth (`21EG107B36`)
  - N. Praveen Reddy (`21EG107B49`)
  - P. Mohan Prasad (`21EG107B50`)
- **Project Guide**: Mr. N. Raghu — Assistant Professor
