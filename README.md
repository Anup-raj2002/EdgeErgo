# EdgeErgo

Local Ergonomic Posture Assessment Using OpenVINO-Based Human Pose Estimation

EdgeErgo is a webcam-based ergonomic posture assessment application that analyzes human posture using computer vision, human pose estimation, and RULA-inspired scoring.

The application uses OpenVINO to perform human pose estimation, extracts posture-related features from detected keypoints, and evaluates ergonomic risk. It provides visual assessment feedback and records session information in CSV files.

System Architecture

The following diagram illustrates the EdgeErgo processing pipeline, from webcam input to ergonomic risk assessment.


![EdgeErgo System Workflow](./EdgeEgro.png)

 Key Features

- Human Pose Estimation:** Uses OpenVINO and the `human-pose-estimation-0001` model to detect human body keypoints.
- Webcam-Based Assessment:** Captures live video frames using OpenCV.
- Person Tracking and Locking:** Maintains a consistent person target during assessment.
- Baseline Calibration:** Establishes an upright posture reference before assessment.
- Posture Feature Extraction:** Derives posture-related measurements from detected keypoints.
- RULA-Inspired Scoring:** Evaluates posture using a RULA-inspired assessment approach.
- Risk Classification:** Categorizes ergonomic risk into Low, Medium, and High levels.
- Assessment Visualization:** Displays posture and assessment information through an OpenCV interface.
- Session Logging:** Stores assessment information in CSV files.
- Model Training Workflows:** Includes separate workflows for risk classification and MultiPosture-based modeling.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Pose Estimation | OpenVINO |
| Numerical Processing | NumPy |
| Data Processing | Pandas |
| Machine Learning | Scikit-learn |
| Model Serialization | Joblib |
| Pose Estimation Model | human-pose-estimation-0001 |

Repository Structure

```text
Edgeegro/
│
├── models/
│   └── human-pose-estimation-0001/
│       ├── FP16/
│       │   ├── human-pose-estimation-0001.bin
│       │   └── human-pose-estimation-0001.xml
│       │
│       └── FP16-INT8/
│           ├── human-pose-estimation-0001.bin
│           └── human-pose-estimation-0001.xml
│
├── config.py
├── data.csv
├── download_fp16.py
├── download_model.py
├── edgeegro.py
├── edgeegroasses.py
├── edgeergo_session_log.csv
├── edgeergo_train.csv
├── inference.py
├── main.py
├── multiposture_model.joblib
├── rula_engine.py
├── train_multiposture.py
├── train_risk_model.py
├── ui.py
├── utils.py
├── EdgeEgro.png
└── README.md
```

 Application Workflow

The primary application follows these stages:

1. Webcam Input:** Captures live video from the connected webcam.
2. Frame Processing:** Uses OpenCV to capture and process video frames.
3. Pose Estimation:** Performs human pose estimation using OpenVINO.
4. Keypoint Extraction:** Extracts body keypoints from the model output.
5. Person Tracking and Locking:** Maintains the selected person for consistent assessment.
6. Baseline Calibration:** Establishes an upright posture reference.
7. Posture Feature Extraction:** Calculates posture-related features from detected keypoints.
8. RULA-Inspired Scoring:** Evaluates posture using the extracted features.
9. Risk Classification:** Assigns an ergonomic risk category.
10. Assessment Output:** Displays the assessment and records session information.

Installation and Setup

1. Clone the Repository

```bash
git clone https://github.com/Anup-raj2002/Edgeegro.git
cd Edgeegro
```

2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

Windows:

```bash
venv\Scripts\activate
```

Linux:

```bash
source venv/bin/activate
```

 3. Install Dependencies

```bash
python -m pip install openvino opencv-python numpy pandas scikit-learn joblib
```

OpenVINO Model Setup

EdgeErgo uses the OpenVINO `human-pose-estimation-0001` model for human pose estimation.

The repository contains model directories for two precision configurations:

- FP16
- FP16-INT8

The model files are stored under:

```text
models/human-pose-estimation-0001/
```

The repository also includes scripts for obtaining the model files:

```bash
python download_model.py
```

```bash
python download_fp16.py
```

Ensure that the required OpenVINO XML and BIN files are available in the expected model directory before running the application.

 Running the Application

The primary application can be launched using:

```bash
python main.py
```

The application uses the default webcam for posture assessment.

To select the GPU device, if supported by your system and OpenVINO installation:

```bash
python main.py GPU
```

The default configuration uses the FP16 pose estimation model and CPU inference.

Application Controls

| Key | Function |
|---|---|
| `C` | Calibrate the upright posture baseline |
| `SPACE` | Start a posture assessment |
| `Q` | Quit the application |

The primary assessment workflow includes a calibration period followed by a 10-second recording session. During the session, 10 frames are sampled for analysis.

Model Training

EdgeErgo includes two separate model training workflows.

1. Risk Classification Model

The risk classification training workflow is implemented in `train_risk_model.py`.

Run:

```bash
python train_risk_model.py
```

The script trains the risk classification model and generates:

```text
risk_model.joblib
```

The RULA assessment pipeline can load this model when the generated file is available.

 2. MultiPosture Model

The MultiPosture training workflow is implemented in `train_multiposture.py`.

It uses `data.csv` as its dataset.

Run:

```bash
python train_multiposture.py data.csv
```

The workflow generates:

```text
multiposture_model.joblib
```

The MultiPosture model and the risk classification model are separate model artifacts used by different workflows.

Data and Model Files

| File | Description |
|---|---|
| `data.csv` | Dataset used in the MultiPosture training workflow |
| `edgeergo_train.csv` | Labeled training data |
| `edgeergo_session_log.csv` | Session assessment log |
| `multiposture_model.joblib` | Trained MultiPosture model |
| `risk_model.joblib` | Risk classification model generated by the training workflow |
| `human-pose-estimation-0001.xml` | OpenVINO model architecture |
| `human-pose-estimation-0001.bin` | OpenVINO model weights |

Dataset Reference

The MultiPosture dataset used in the training workflow is available on Zenodo:

[MultiPosture Dataset](https://zenodo.org/records/14230872)

Notes

- `main.py` is the primary application entry point.
- `edgeegro.py` and `edgeegroasses.py` contain additional application and assessment-data collection workflows.
- The application uses webcam input for posture assessment.
- OpenVINO performs human pose estimation.
- The default pose estimation configuration uses FP16 with CPU inference.
- The risk classification and MultiPosture models are separate artifacts.
- Assessment information is recorded in CSV files.
