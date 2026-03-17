# AI Deepfake Video Detection Web App

A full-stack web application that detects whether a video is AI-generated (deepfake) or authentic using deep learning and neural networks.

## Features

### 🎥 Video Analysis
- **Multi-format Support**: MP4, MOV, AVI, MKV video formats
- **Intelligent Frame Sampling**: Processes every 10th frame for efficiency
- **Real-time Progress Tracking**: Live updates during analysis

### 🤖 AI Detection
- **XceptionNet Model**: Pretrained PyTorch model for deepfake detection
- **Face Detection**: Automatic face region extraction and cropping
- **Confidence Scoring**: Probability score for fake vs. authentic content

### 🔍 Explainability
- **Grad-CAM Heatmaps**: Visual explanation of model predictions
- **Suspicious Frame Highlighting**: Top 5 frames with highest deepfake probability
- **Multi-level Analysis**: Frame-level and aggregate statistics

### 📊 Dashboard
- **Global Statistics**: Total videos scanned, detection rates
- **Real-time Updates**: Live dashboard with current statistics
- **Analysis History**: Complete record of all analyzed videos

## Tech Stack

### Frontend
- **React 18**: Modern UI framework
- **Vite**: Lightning-fast build tool
- **Tailwind CSS**: Utility-first styling
- **Dark Theme**: AI-style interface design

### Backend
- **Flask**: Python web framework
- **PyTorch**: Deep learning framework
- **OpenCV**: Video processing and face detection
- **Scikit-image**: Image processing utilities

### AI/ML
- **XceptionNet**: Pretrained model for deepfake detection
- **Grad-CAM**: Visual explanation technique
- **Haar Cascades**: Face detection

## Project Structure

```
deepfake-detector/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Upload.jsx
│   │   │   ├── Result.jsx
│   │   │   └── HeatmapViewer.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Analyze.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── context/
│   │   │   └── AnalysisContext.jsx
│   │   ├── styles/
│   │   │   └── [CSS files]
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── .gitignore
│
├── backend/
│   ├── app.py (Main Flask server)
│   ├── model_loader.py (XceptionNet model management)
│   ├── video_processor.py (Frame extraction & face detection)
│   ├── deepfake_detector.py (Detection pipeline)
│   ├── heatmap_generator.py (Grad-CAM visualization)
│   ├── requirements.txt (Python dependencies)
│   ├── uploads/ (Temporary video storage)
│   ├── temp/ (Processing temp files)
│   ├── .env.example
│   ├── .gitignore
│   └── README.md
│
└── README.md (This file)
```

## Installation

### Prerequisites
- Node.js 16+ (for frontend)
- Python 3.8+ (for backend)
- CUDA 11+ (optional, for GPU acceleration)

### Backend Setup

1. Clone the repository and navigate to backend:
```bash
cd backend
```

2. Create Python virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install Python dependencies:
```bash
pip install -r requirements.txt
```

4. Create environment file:
```bash
cp .env.example .env
```

5. Run Flask backend server:
```bash
python app.py
```

The backend API will be available at `http://localhost:5000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install Node dependencies:
```bash
npm install
```

3. Start development server:
```bash
npm run dev
```

The frontend will be available at `http://localhost:3000`

## API Endpoints

### POST `/api/analyze`
Upload a video for deepfake analysis.

**Request:**
```
Content-Type: multipart/form-data
file: <video file>
```

**Response:**
```json
{
  "video_id": "uuid",
  "status": "Analysis started",
  "message": "Your video is being analyzed..."
}
```

### GET `/api/status/<video_id>`
Get current analysis status.

**Response:**
```json
{
  "status": "Processing|Complete|Error",
  "progress": 0-100,
  "current_step": "Extracting frames...",
  "results": {...}
}
```

### GET `/api/results/<video_id>`
Get complete analysis results once complete.

**Response:**
```json
{
  "fake_probability": 0.74,
  "authenticity_score": 26,
  "status": "Likely AI Generated (Deepfake)",
  "suspicious_frames": ["path/to/frame1.png", ...],
  "heatmaps": ["path/to/heatmap1.png", ...],
  "total_frames_analyzed": 45,
  "high_confidence_fakes": 12
}
```

### GET `/api/statistics`
Get global detection statistics.

**Response:**
```json
{
  "total_videos_scanned": 42,
  "fake_videos_detected": 15,
  "real_videos_detected": 27,
  "detection_rate": 35.7
}
```

### GET `/api/image/<video_id>/<image_type>/<index>`
Retrieve suspicious frame or heatmap image.

**Parameters:**
- `image_type`: "frame" or "heatmap"
- `index`: Image index (0-4 for top 5)

## How It Works

### 1. Video Upload
User uploads a video file through the web interface with drag-and-drop support.

### 2. Frame Extraction
Flask backend extracts frames at regular intervals (every 10th frame) using OpenCV.

### 3. Face Detection
Haar Cascade classifier detects faces in each frame and extracts face regions.

### 4. Deepfake Detection
XceptionNet model analyzes each face region and outputs probability of being AI-generated.

### 5. Results Aggregation
Individual frame predictions are aggregated to compute:
- Overall fake probability
- Authenticity score
- Top 5 suspicious frames

### 6. Explainability Visualization
Grad-CAM generates heatmaps showing which facial regions the model focused on when making predictions.

### 7. Results Display
Frontend displays:
- Authenticity gauge
- Real vs. Fake probability bars
- Suspicious frames gallery
- Grad-CAM heatmap overlays

## Performance Optimization

- **Frame Sampling**: Analyzes every 10th frame instead of all frames
- **Batch Processing**: Processes multiple faces in parallel
- **GPU Support**: Automatically uses CUDA when available
- **Model Caching**: Loads model once in singleton pattern
- **Async Processing**: Background thread handles analysis
- **Temporary File Management**: Cleans up files after analysis

## Model Details

### XceptionNet Architecture
- Pretrained on ImageNet
- Modified for binary classification (Real vs. Fake)
- 299x299 input size
- Highly efficient architecture

### Grad-CAM Visualization
- Generates saliency maps showing model attention
- Uses class gradients to weight activations
- Red areas = high fake probability
- Blue areas = low fake probability

## Configuration

Edit backend `.env` file to configure:
```
FLASK_ENV=development          # Environment mode
FLASK_DEBUG=1                  # Debug mode
API_PORT=5000                  # Server port
UPLOAD_FOLDER=uploads          # Upload directory
TEMP_FOLDER=temp              # Temp files directory
MAX_VIDEO_SIZE=524288000      # Max video size (500MB)
```

## Troubleshooting

### GPU Not Detected
Ensure CUDA toolkit is installed and PyTorch is compiled with CUDA support:
```bash
python -c "import torch; print(torch.cuda.is_available())"
```

### Model Loading Failed
Ensure PyTorch models can be downloaded:
```bash
python -c "from torchvision import models; models.xception(pretrained=True)"
```

### Face Detection Issues
If no faces are detected, try:
1. Checking video quality and lighting
2. Ensuring faces are clearly visible
3. Adjusting `minSize` parameter in face detection

### Memory Issues with Large Videos
- Reduce `FRAME_SAMPLE_INTERVAL` in `video_processor.py`
- Increase RAM available to Python
- Use smaller video files for testing

## Future Enhancements

- [ ] Multiple model support (ResNet, EfficientNet, etc.)
- [ ] Batch video processing
- [ ] Encrypted file uploads
- [ ] Advanced filtering (audio analysis)
- [ ] Mobile app support
- [ ] Cloud deployment
- [ ] Database integration for result persistence
- [ ] Advanced permission system

## License

MIT License - See LICENSE file for details

## References

- Xception Architecture: https://arxiv.org/abs/1610.02357
- Grad-CAM: https://arxiv.org/abs/1610.02055
- Deepfake Detection: https://arxiv.org/abs/2001.00749

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## Support

For questions or issues, please open an issue on the repository or contact the development team.

---

**Built with ❤️ for a safer internet**
