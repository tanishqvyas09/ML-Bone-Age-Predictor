🦴 Bone Age Prediction API (SEResNet50)

This repository provides a Flask-based REST API for predicting bone age from hand X-ray images using a SEResNet50 deep learning model.
The API supports automatic model download from Google Drive, GPU/MPS acceleration, and consistent preprocessing (CLAHE + ImageNet normalization).

Features

Flask-based lightweight REST API
Automatic model download from Google Drive
Device-agnostic (CUDA, Apple MPS, or CPU)
CLAHE preprocessing for contrast enhancement
Trained on SEResNet50 (via TIMM)
JSON-based prediction responses
CORS-enabled for frontend integration

📂 Project Structure
├── app.py                 # Main Flask application
├── seresnet50_final_best.pth  # Model (auto-downloaded if missing)
├── requirements.txt        # Python dependencies
└── README.md               # Documentation

⚙️ Setup Instructions
1️⃣ Clone the Repository
git clone https://github.com/your-username/bone-age-api.git
cd bone-age-api

2️⃣ Create and Activate Virtual Environment
python3 -m venv venv
source venv/bin/activate  # For macOS/Linux
# or
venv\Scripts\activate     # For Windows

3️⃣ Install Dependencies

Create a requirements.txt file (if not already) with:

flask
flask-cors
torch
torchvision
timm
pillow
opencv-python
gdown
requests


Then install:

pip install -r requirements.txt

 Model Download

If the model (seresnet50_final_best.pth) is not present locally,
it will automatically be downloaded from Google Drive using the provided file ID:

GDRIVE_FILE_ID = '1i4JMTJ7Rx6eJ5AH6ZahBxaWYpiDGMWjj'

 Running the Server
Local Run
python app.py


Server starts at:

http://0.0.0.0:5001


You should see logs similar to:

 Starting Bone Age Prediction Server
✓ Model downloaded successfully!
✓ Model loaded successfully!
🦴 Bone Age Prediction Server (SEResNet50)
Server: http://0.0.0.0:5001

 API Endpoints
1️⃣ GET /

Check API info.

curl http://localhost:5001/


Response:

{
  "message": "Bone Age Prediction API",
  "status": "running",
  "model": "SEResNet50",
  "device": "mps",
  "version": "1.0.0"
}

GET /health

Check system and model health.

curl http://localhost:5001/health


Response:

{
  "status": "healthy",
  "device": "mps",
  "model_loaded": true,
  "model_exists": true,
  "model_path": "seresnet50_final_best.pth"
}

GET /test

Quick connectivity test.

curl http://localhost:5001/test


Response:

{
  "message": "Server is running!",
  "model_loaded": true,
  "device": "mps"
}

POST /predict

Predict bone age from an uploaded X-ray image.

Request Example (via cURL):

curl -X POST http://localhost:5001/predict \
  -F "file=@/path/to/xray_image.jpg"


Response:

{
  "success": true,
  "predicted_age_months": 156.78,
  "predicted_age_years": 13.07,
  "device_used": "cuda"
}

Preprocessing Pipeline

Each uploaded image goes through the same preprocessing used during model training:

CLAHE – Contrast Limited Adaptive Histogram Equalization

Resize to 512×512

Convert to Tensor

Normalize (ImageNet mean/std)

🖥️ Supported Devices
Device Type	Description
CUDA	NVIDIA GPU acceleration
MPS	Apple Silicon GPU support
CPU	Fallback when GPU unavailable

Device is automatically detected at runtime.

Environment Variables
Variable	Description	Default
PORT	Port for Flask server	5001

Example:

PORT=8080 python app.py

🧾 Example Output (Terminal Logs)
============================================================
🚀 Starting Bone Age Prediction Server
============================================================
📥 Downloading model from Google Drive...
✓ Model downloaded successfully!
✓ Model loaded successfully!
🦴 Bone Age Prediction Server (SEResNet50)
Server: http://0.0.0.0:5001
============================================================
Endpoints:
  GET  /          - API info
  GET  /health    - Health check
  GET  /test      - Test endpoint
  POST /predict   - Predict bone age
============================================================

🧑‍💻 Author

Tanishq Vyas
AI Developer & Research Enthusiast
