
# 🏋️ AI-Powered Real-Time Gym Trainer

<p align="center">
  <strong>Real-Time Exercise Tracking | Computer Vision | AI Voice Coaching</strong>
</p>

<p align="center">
  <a href="https://realtime-ai-gym-trainer-amqwkapu7fadmfrctcpg7d.streamlit.app/">
    <strong>🚀 Live Demo – Try the Application</strong>
  </a>
  &nbsp; | &nbsp;
  <a href="https://github.com/Pari219/Realtime-AI-GYM-Trainer">
    GitHub Repository
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-Application-FF4B4B?logo=streamlit" alt="Streamlit">
  <img src="https://img.shields.io/badge/MediaPipe-Pose%20Detection-0097A7" alt="MediaPipe">
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?logo=opencv" alt="OpenCV">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite" alt="SQLite">
</p>

---

## 📌 Project Overview

**AI-Powered Real-Time Gym Trainer** is an interactive fitness application that uses computer vision and artificial intelligence to monitor workout movements, count repetitions, analyse exercise form, and provide real-time voice coaching.

Built using Python, Streamlit, MediaPipe, and OpenCV, the application processes live webcam footage to identify human body landmarks and evaluate exercise movements.

It combines pose estimation, exercise-specific analysis, AI-generated feedback, text-to-speech, and workout history tracking to create a personalized workout assistance experience.

### 🌐 Live Application

**Try it here:**  
https://realtime-ai-gym-trainer-amqwkapu7fadmfrctcpg7d.streamlit.app/

> Allow camera access when prompted to experience real-time exercise tracking.

---

## ✨ Key Features

### 1. Real-Time Human Pose Detection
- Uses MediaPipe Pose Landmarker for detecting human body landmarks.
- Processes live webcam footage using Streamlit WebRTC.
- Displays a real-time skeleton overlay using OpenCV.
- Monitors landmark visibility to improve movement analysis.

### 2. Multi-Exercise Recognition and Tracking

Supports five different exercises:

| Exercise | Parameters Analysed |
|---|---|
| Squats | Knee angle, back angle, squat depth |
| Push-ups | Elbow angle, body alignment, hip position |
| Biceps Curls | Elbow angle, shoulder stability, body swinging |
| Shoulder Press | Elbow angle, arm extension, back arch |
| Lunges | Front knee angle, torso angle, balance |

Each exercise has a dedicated detection module that analyses body landmarks and tracks movement stages.

### 3. Automatic Repetition Counting
- Tracks exercise movement through different stages.
- Uses joint-angle thresholds to identify completed repetitions.
- Updates repetition counts automatically.
- Maintains current-set and total-workout progress.

### 4. Exercise Form Analysis
- Calculates relevant joint angles using body landmarks.
- Identifies exercise-specific form issues.
- Displays feedback indicators during workout sessions.
- Provides visual warnings when the user's pose cannot be detected.

### 5. AI-Powered Personal Coaching
- Integrates the Groq API with a Large Language Model.
- Generates contextual feedback based on workout events and detected form issues.
- Provides motivational messages and corrective exercise cues.
- Uses a coaching pipeline to process workout events.

### 6. Voice-Based Feedback
- Converts AI-generated coaching messages into speech using gTTS.
- Provides audio feedback during workout sessions.
- Supports workout-start, set-completion, workout-completion, and form-correction feedback.

### 7. Workout Planning and Progress Tracking
- Select exercises before starting a session.
- Configure target sets and repetitions.
- Monitor total repetitions and completed sets.
- View exercise-specific metrics in the dashboard.

### 8. User Management and Workout History
- Username-based user sessions.
- Stores user information and workout records using SQLite.
- Maintains exercise name, repetitions, sets, workout duration, and date.
- Displays historical workout summaries.

---

## ⚙️ How the Application Works

The application follows a real-time computer vision and AI coaching workflow.

```text
          USER LOGIN
               |
               v
        WORKOUT PLANNING
     (Exercise, Sets, Reps)
               |
               v
       LIVE WEBCAM STREAM
        (Streamlit WebRTC)
               |
               v
       MEDIA PIPE POSE
          DETECTION
               |
               v
       BODY LANDMARKS
          EXTRACTION
               |
               v
      EXERCISE DETECTION
       AND ANALYSIS
               |
        +------+------+
        |             |
        v             v
   REP COUNTING   FORM ANALYSIS
        |             |
        +------+------+
               |
               v
       WORKOUT METRICS
        AND PROGRESS
               |
               v
        AI COACHING
         (Groq API)
               |
               v
       TEXT-TO-SPEECH
           (gTTS)
               |
               v
       AUDIO FEEDBACK

               |
               v
       SQLITE DATABASE
       WORKOUT HISTORY
```

### Workflow Explanation

1. **User Authentication:** The user enters a username to start a workout session.
2. **Workout Configuration:** The user selects an exercise and defines the target sets and repetitions.
3. **Video Processing:** Streamlit WebRTC captures live webcam frames.
4. **Pose Estimation:** MediaPipe identifies body landmarks from each video frame.
5. **Exercise Analysis:** The corresponding exercise detector calculates joint angles and evaluates movement.
6. **Repetition Counting:** Movement stages are tracked to identify completed repetitions.
7. **Form Evaluation:** Exercise-specific rules identify potential form issues.
8. **AI Coaching:** Workout events and detected issues are passed to the Groq-powered coaching module.
9. **Voice Generation:** gTTS converts the generated feedback into speech.
10. **Data Persistence:** Workout summaries are stored in SQLite for future reference.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend / Application | Streamlit |
| Real-Time Video Streaming | Streamlit WebRTC |
| Computer Vision | OpenCV, NumPy |
| Pose Estimation | MediaPipe Pose Landmarker |
| Exercise Analysis | Python, Geometry-Based Joint Angle Calculations |
| AI Integration | Groq API, Large Language Model |
| Text-to-Speech | Google Text-to-Speech (gTTS) |
| Database | SQLite |
| Data Processing | Pandas |
| Deployment | Streamlit Community Cloud |
| Version Control | Git, GitHub |

---

## 🏗️ Project Architecture

The project follows a modular architecture, separating exercise detection, video processing, AI coaching, database operations, and application configuration.

```text
Realtime-AI-GYM-Trainer/
│
├── .streamlit/
│   └── config.toml
│
├── core/
│   └── base_exercise.py
│
├── detectors/
│   ├── squat.py
│   ├── pushup.py
│   ├── biceps_curl.py
│   ├── shoulder_press.py
│   └── lunges.py
│
├── ml_models/
│   └── pose_landmarker_full.task
│
├── services/
│   ├── auth/
│   │   └── login_wall.py
│   │
│   ├── coaching/
│   │   ├── llm.py
│   │   ├── tts.py
│   │   └── voice_pipeline.py
│   │
│   ├── config/
│   │   └── workout_config.py
│   │
│   ├── persistence/
│   │   └── exercise_repository.py
│   │
│   ├── state/
│   │   └── session_defaults.py
│   │
│   ├── tracking/
│   │   └── metrics.py
│   │
│   ├── ui/
│   │   └── style_loader.py
│   │
│   └── vision/
│       └── exercise_video_processor.py
│
├── static/
│   ├── style.css
│   └── AdobeClean.otf
│
├── main.py
├── requirements.txt
├── packages.txt
└── README.md
```

### Important Modules

| Module | Responsibility |
|---|---|
| `main.py` | Main Streamlit application and workout interface |
| `core/base_exercise.py` | Common exercise detection and angle-calculation functionality |
| `detectors/` | Exercise-specific repetition counting and form analysis |
| `exercise_video_processor.py` | Webcam frame processing, pose detection, and skeleton visualization |
| `services/coaching/llm.py` | Generates AI-powered coaching responses |
| `services/coaching/tts.py` | Converts text feedback into speech |
| `services/coaching/voice_pipeline.py` | Coordinates coaching events and voice feedback |
| `exercise_repository.py` | Handles SQLite database operations |
| `workout_config.py` | Exercise configurations, metrics, and AI coaching instructions |
| `metrics.py` | Synchronizes exercise metrics with the Streamlit application |

---

## 🚀 Installation and Setup

Follow these steps to run the application locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Pari219/Realtime-AI-GYM-Trainer.git
```

```bash
cd Realtime-AI-GYM-Trainer
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
```

```bash
pip install -r requirements.txt
```

### 4. Configure Groq API Key

The application uses the Groq API for AI-generated coaching feedback.

Create a file named `secrets.toml` inside the `.streamlit` folder.

```text
.streamlit/
    └── secrets.toml
```

Add your API key:

```toml
GROQ_API_KEY = "your_groq_api_key"
```

Alternatively, configure the `GROQ_API_KEY` environment variable.

**Important:** Never upload your actual API key or `secrets.toml` file to GitHub.

### 5. Run the Application

```bash
streamlit run main.py
```

The application will open in your browser.

---

## ☁️ Deployment

The application is deployed using **Streamlit Community Cloud**.

### Live Application

🚀 [Click here to access the deployed application](https://realtime-ai-gym-trainer-amqwkapu7fadmfrctcpg7d.streamlit.app/)

### Deployment Configuration

For deploying your own instance:

1. Push the project to a GitHub repository.
2. Open Streamlit Community Cloud.
3. Connect your GitHub repository.
4. Select `main.py` as the application entry point.
5. Add `GROQ_API_KEY` under the application's Secrets settings.
6. Deploy the application.

The project includes `requirements.txt` for Python dependencies and `packages.txt` for required system packages.

---

## 📋 Application Requirements

- A working webcam.
- A modern web browser with camera permissions enabled.
- A stable internet connection for hosted application access and AI voice services.
- A valid Groq API key for AI-powered voice coaching.
- Adequate lighting and camera positioning for reliable pose detection.

---

## ⚠️ Limitations and Considerations

- Pose detection performance can vary depending on lighting, camera angle, and body visibility.
- The application requires camera permission for live workout analysis.
- AI coaching depends on Groq API availability and valid credentials.
- Text-to-speech generation through gTTS requires network connectivity.
- SQLite uses local file storage. On hosted environments with ephemeral storage, workout history may not persist across restarts or redeployments unless persistent storage is configured.
- Exercise metrics are computer-vision estimates and should not be treated as professional medical or fitness assessments.

---

## 🔮 Future Enhancements

- Add more exercises and advanced movement detection.
- Introduce cloud-based database storage.
- Add detailed workout analytics and progress visualizations.
- Improve pose detection under different camera angles and lighting conditions.
- Introduce personalized workout recommendations.
- Add downloadable workout reports.
- Improve automated testing and model calibration.

---

## 👩‍💻 Author

**Karishma Rajput**

B.Tech – Computer Science and Engineering (Data Science)

- **GitHub:** [@Pari219](https://github.com/Pari219)
- **Project Repository:** [Realtime AI Gym Trainer](https://github.com/Pari219/Realtime-AI-GYM-Trainer)
- **Live Demo:** [Try the Application](https://realtime-ai-gym-trainer-amqwkapu7fadmfrctcpg7d.streamlit.app/)

---

<p align="center">
  <strong>Built with Python, Computer Vision, and Artificial Intelligence ❤️</strong>
</p>
