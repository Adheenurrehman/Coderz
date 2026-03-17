# Quick Start Guide

## 🚀 Getting Started with AI Deepfake Detection

### Prerequisites
- **Node.js** 16+ (for frontend)
- **Python** 3.8+ (for backend)
- **Git** for version control
- Recommended: CUDA 11+ (for GPU acceleration)

---

## 📋 Step-by-Step Setup

### 1️⃣ Backend Setup (Python/Flask)

Navigate to the backend directory:
```bash
cd backend
```

Create and activate a Python virtual environment:
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:
```bash
pip install -r requirements.txt
```

Note: First-time PyTorch installation will download model weights (~500MB).

Start the Flask backend server:
```bash
python app.py
```

✅ Backend running at `http://localhost:5000`

### 2️⃣ Frontend Setup (React/Vite)

In a new terminal, navigate to frontend:
```bash
cd frontend
```

Install Node dependencies:
```bash
npm install
```

Start development server:
```bash
npm run dev
```

✅ Frontend running at `http://localhost:3000`

### 3️⃣ Access the Application

Open your browser and go to:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000

---

## 📁 Project Structure

```
deepfake-detector/
├── backend/                 # Flask API Server
│   ├── app.py              # Main Flask application
│   ├── model_loader.py     # XceptionNet model loading
│   ├── video_processor.py  # Video/frame processing
│   ├── deepfake_detector.py # Detection pipeline
│   ├── heatmap_generator.py # Grad-CAM visualizations
│   ├── requirements.txt     # Python dependencies
│   └── README.md            # Backend documentation
│
├── frontend/               # React Application
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── styles/         # CSS styles
│   │   ├── context/        # React context
│   │   ├── App.jsx         # Main app component
│   │   └── main.jsx        # Entry point
│   ├── package.json        # Node dependencies
│   ├── vite.config.js      # Vite configuration
│   └── index.html          # HTML template
│
└── README.md              # Project documentation
```

---

## 🎯 Key Features

### 1. Video Upload
- Drag-and-drop interface
- Support for MP4, MOV, AVI, MKV
- Max 500MB file size
- Real-time progress tracking

### 2. AI Analysis
- XceptionNet deep learning model
- Automatic face detection
- Frame-level deepfake detection
- Confidence scoring

### 3. Explainability
- Grad-CAM heatmap visualization
- Shows which facial regions triggered detection
- Top 5 suspicious frames identified
- Visual explanation of model decisions

### 4. Results Dashboard
- Authenticity score gauge
- Real vs. Fake probability bars
- Suspicious frames gallery
- Heatmap visualizations
- Global statistics tracking

---

## 🔧 Configuration

### Backend (.env)
```
FLASK_ENV=development
FLASK_DEBUG=1
API_PORT=5000
UPLOAD_FOLDER=uploads
TEMP_FOLDER=temp
MAX_VIDEO_SIZE=524288000
```

### Frontend (vite.config.js)
- Dev server port: 3000
- API proxy to localhost:5000

---

## 📊 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/analyze` | Upload and analyze video |
| GET | `/api/status/<id>` | Check analysis progress |
| GET | `/api/results/<id>` | Get analysis results |
| GET | `/api/statistics` | Global statistics |
| GET | `/api/image/<id>/<type>/<idx>` | Retrieve images |

---

## 🖥️ Usage Workflow

1. **Open Application**: Navigate to http://localhost:3000
2. **Upload Video**: Drag-drop or click to select video file
3. **Wait for Analysis**: Progress shown during processing (~1min per video)
4. **View Results**: See authenticity score and suspicious frames
5. **Examine Heatmaps**: Review Grad-CAM visualizations
6. **Check Stats**: View global detection statistics on Dashboard

---

## ⚙️ Advanced Configuration

### GPU Acceleration
```bash
# Check GPU availability
python -c "import torch; print(torch.cuda.is_available())"

# Use specific GPU
export CUDA_VISIBLE_DEVICES=0
```

### Performance Tuning
Edit `video_processor.py`:
```python
FRAME_SAMPLE_INTERVAL = 10  # Adjust frame sampling
```

### Production Deployment
```bash
# Install gunicorn
pip install gunicorn

# Run with gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

---

## 🐛 Troubleshooting

### Port Already In Use
```bash
# Find process on port
lsof -i :5000  # macOS/Linux
netstat -ano | findstr :5000  # Windows
```

### PyTorch Model Download Fails
```bash
python -c "from torchvision import models; models.xception(pretrained=True)"
```

### Out of Memory
- Use smaller videos for testing
- Reduce `FRAME_SAMPLE_INTERVAL`
- Close other applications

### Face Detection Issues
- Ensure clear facial visibility
- Check video resolution
- Increase minimum face size in detection

---

## 📚 Documentation

- **Main README**: Full feature documentation
- **Backend README**: API and deployment details
- **Frontend**: React component documentation in source

---

## 🎓 How It Works

```
Video Upload
    ↓
Frame Extraction (every 10th frame)
    ↓
Face Detection (Haar Cascade)
    ↓
Deepfake Detection (XceptionNet)
    ↓
Prediction Aggregation
    ↓
Grad-CAM Heatmap Generation
    ↓
Results Display & Storage
```

---

## 🚀 Next Steps

1. Try uploading sample videos
2. Explore different video formats
3. Review heatmap explanations
4. Check statistics dashboard
5. Review backend/frontend documentation

---

## 💡 Tips & Best Practices

- **Video Quality**: Higher resolution videos give better results
- **Lighting**: Well-lit videos with clear faces work best
- **Duration**: 1-3 minute videos are optimal
- **Multiple Faces**: Model handles multiple faces per frame
- **Batch Processing**: Can analyze many videos in succession

---

## 📞 Support

For issues or questions:
1. Check the troubleshooting section
2. Review backend/frontend README files
3. Check Flask/React console logs
4. Verify all dependencies installed

---

## 📝 Notes

- First run will take longer (model downloading and compilation)
- Temporary files auto-clean after analysis
- Results are cached for each video ID
- Supports concurrent video analysis
- Dark theme optimized for eye comfort

**Happy Deepfake Detecting! 🔍**
