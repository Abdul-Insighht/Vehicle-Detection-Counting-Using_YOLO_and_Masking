# Vehicle Detection & Counting Using YOLO and Polygon Masking

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![YOLO](https://img.shields.io/badge/Ultralytics-YOLO%20%2B%20ROI%20Mask-00FFFF)](https://github.com/ultralytics/ultralytics)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


Lane-selective traffic counting system combining **Ultralytics YOLO** object tracking with **binary region-of-interest (ROI) masking** to eliminate off-road false positives and export structured per-class crossing counts.

## Key Features & What Makes It Different
- **ROI Mask Filtering**: Applies a binary road mask before detection to exclude irrelevant background lanes and sky, improving both accuracy and inference focus.
- **Structured Crossing Telemetry**: Logs timestamped track IDs, vehicle classes, and cumulative counts to JSON (sample output records `10` tracked motorcycle crossings).

## System Pipeline
```mermaid
flowchart LR
  A["Traffic Video Frame"] --> B["Binary ROI Masking"]
  B --> C["YOLO Detection & Tracking"]
  C --> D["Lane Crossing Count & JSON Log"]
```

## Project Structure
```
Vehicle-Detection-Counting-Using_YOLO_and_Masking/
├── app.py                   # YOLO + ROI mask vehicle counter
├── deep.py                  # Extended tracker with deque history & JSON export
├── counting_results.json    # Sample logged crossing events & class counts
├── outputs/sample_detection.png
├── project/                 # Constants, sample video, ROI mask & boundary helpers
└── requirements.txt
```

## Tech Stack
Python · Ultralytics YOLO · OpenCV · NumPy

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Vehicle-Detection-Counting-Using_YOLO_and_Masking.git
cd Vehicle-Detection-Counting-Using_YOLO_and_Masking
pip install -r requirements.txt
python app.py
# Or run JSON-logging tracker:
python deep.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
