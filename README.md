# StreamVerse
### ML-Based Network Condition Classification & Adaptive Video Streaming Optimization

StreamVerse is a machine-learning-based adaptive video streaming prototype that monitors network conditions, predicts network quality, and automatically selects an appropriate video quality.
## Dashboard Preview

![StreamVerse Dashboard](docs/screenshots/streamverse-dashboard.png)

## Features

- Real-time network monitoring using Linux Ping.
- Latency, jitter and packet-loss measurement.
- Network classification using Random Forest.
- Automatic selection of High, Medium and Low video quality.
- Flask backend and interactive web dashboard.
- CPU and RAM monitoring.
- Network simulation using Linux Traffic Control (tc netem).

## Technology Stack

| Component | Technology |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn, Random Forest |
| Backend | Flask |
| Data Processing | Pandas, NumPy |
| System Monitoring | Psutil |
| Network Monitoring | Linux Ping |
| Network Simulation | tc netem |
| Frontend | HTML, CSS, JavaScript |
| Model Storage | Joblib |

## How It Works

1. Collect network measurements using Linux tools.
2. Extract latency, jitter and packet-loss features.
3. Pass measurements to the trained Random Forest model.
4. Predict the network condition.
5. Map the prediction to a video quality.
6. Serve the selected video through Flask.
7. Display network and system metrics on the dashboard.

## Network Classification

| Predicted Condition | Video Quality |
|---|---|
| Excellent / Good | High |
| Moderate | Medium |
| Poor / Very Poor | Low |

## Model Input Features

- Measured packet loss percentage
- Minimum latency
- Average latency
- Maximum latency
- Measured jitter

## Project Structure

```text
ML_Network_Streaming_Project/
├── data/
├── models/
├── results/
├── scripts/
├── videos/
│   └── qualities/
│       ├── high.mp4
│       ├── medium.mp4
│       └── low.mp4
├── webapp/
│   ├── app.py
│   └── templates/
│       └── index.html
├── requirements.txt
├── test_quality_mapping.py
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/khushimangal2/ML_Network_Streaming_Project.git
cd ML_Network_Streaming_Project
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python webapp/app.py
```

### 5. Open the dashboard

Visit http://127.0.0.1:5000 in your browser.

## API Endpoints

| Endpoint | Description |
|---|---|
| `/` | StreamVerse dashboard |
| `/predict` | Network metrics and ML prediction |
| `/system_metrics` | CPU and RAM monitoring |
| `/video/high.mp4` | High-quality video |
| `/video/medium.mp4` | Medium-quality video |
| `/video/low.mp4` | Low-quality video |

## Testing

Run the quality-mapping tests:

```bash
python test_quality_mapping.py
```

Expected mappings:

- Good → High
- Moderate → Medium
- Poor → Low

Network conditions can also be simulated using Linux Traffic Control (`tc netem`).

## Limitations

- This is a software-based adaptive streaming prototype.
- Video selection uses three pre-prepared MP4 files.
- It is not a complete HLS/DASH implementation.
- Model performance on a small prepared dataset may not represent all real-world network conditions.

## Future Scope

- HLS/DASH-based adaptive streaming.
- Larger real-world network datasets.
- Bandwidth and throughput-based prediction.
- Improved Quality of Experience (QoE) measurement.
- Scalable cloud deployment.

## Author

Developed as an academic project exploring machine learning, Linux network monitoring and adaptive video streaming.

GitHub: https://github.com/khushimangal2
