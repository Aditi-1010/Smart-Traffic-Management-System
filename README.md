# 🚦 Smart Traffic Management System

An AI-powered intelligent traffic management system that uses computer vision to monitor vehicle movement, detect traffic violations, and dynamically manage traffic signal timing based on traffic density.

The project aims to make traffic monitoring more efficient by combining deep learning, object detection, vehicle tracking, and an interactive dashboard.

## 📌 Overview

Traditional traffic signal systems often operate using fixed timing intervals, regardless of the actual traffic conditions on the road.

This project addresses that limitation through an AI-based approach that analyzes traffic conditions and adjusts signal timing according to vehicle density.

The system uses computer vision to process traffic video feeds, identify vehicles, monitor traffic flow, and support more efficient traffic signal management.

## ✨ Key Features

- **Vehicle Detection:** Detects vehicles in traffic video feeds using deep learning-based object detection.
- **Vehicle Counting:** Counts detected vehicles to estimate traffic density.
- **Vehicle Tracking:** Tracks vehicle movement across video frames.
- **Traffic Violation Detection:** Identifies supported traffic rule violations through computer vision.
- **Dynamic Traffic Signal Management:** Adjusts green signal duration based on traffic density rather than relying entirely on fixed intervals.
- **Live Dashboard:** Provides a visual interface to monitor traffic conditions and system activity.
- **Video Processing:** Supports traffic video uploads for analysis.

## 🛠️ Tech Stack

| Component | Technologies |
|---|---|
| Programming Language | Python, JavaScript |
| Object Detection | YOLOv8 |
| Deep Learning | PyTorch |
| Object Tracking | DeepSORT |
| Computer Vision | OpenCV |
| Backend | FastAPI |
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Database | MongoDB |
| Data Processing | NumPy, Pandas |

## 🏗️ System Architecture

The system follows a modular architecture consisting of video processing, AI-based detection, backend processing, and frontend visualization.

```mermaid
flowchart TD
    A[Traffic Video Input] --> B[Video Processing - OpenCV]
    B --> C[Vehicle Detection - YOLOv8]
    C --> D[Vehicle Tracking - DeepSORT]
    D --> E[Vehicle Counting and Density Analysis]
    E --> F[Traffic Violation Detection]
    E --> G[Dynamic Signal Timing]
    F --> H[FastAPI Backend]
    G --> H
    H --> I[MongoDB]
    H --> J[React Dashboard]
    I --> J
```

## 📂 Project Structure

```text
Smart-Traffic-Management-System/
│
├── backend/
│   ├── app/
│   ├── requirements.txt
│   └── storage/
│
├── frontend/
│   ├── src/
│   └── package.json
│
├── datasets/
├── deployment/
├── docs/
├── models/
│   └── weights/
│
├── .github/
│   └── workflows/
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have the following installed:

- Python 3.11+
- Node.js and npm
- Git
- MongoDB (if required by your backend configuration)
- VS Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/Aditi-1010/Smart-Traffic-Management-System.git
```

Navigate to the project directory:

```bash
cd Smart-Traffic-Management-System
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables and model weights according to your local setup.

Start the FastAPI server:

```bash
python -m uvicorn app.main:app --reload
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend and backend should now be running locally.

## 💡 Dynamic Traffic Signal Management

One of the primary objectives of this project is to move beyond conventional fixed-time traffic signals.

The system analyzes vehicle density and uses it to determine the green signal duration.

For example:

- Normal traffic density: Standard signal duration.
- High traffic density: Increased green signal duration.
- Lower traffic density: Reduced green signal duration.

This approach aims to improve traffic flow by allocating signal time according to observed traffic conditions.

## 🔮 Future Improvements

- NLP-based traffic incident detection from textual reports.
- Integration of real-time traffic incident reporting.
- Multi-intersection traffic coordination.
- Improved detection accuracy under different lighting and weather conditions.
- GPU acceleration and model optimization.
- Integration with real-world traffic monitoring infrastructure.

## 👩‍💻 Author

**Aditi Panwar**

B.Tech – Computer Science and Engineering (Artificial Intelligence)

GitHub: [Aditi-1010](https://github.com/Aditi-1010)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Note:** This is an academic and development project. Actual detection performance depends on the model, video quality, calibration, and available hardware.
