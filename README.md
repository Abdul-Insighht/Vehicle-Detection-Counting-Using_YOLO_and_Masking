# Vehicle Detection & Counting Using YOLO and Polygon Masking

Lane-selective traffic counting system combining **Ultralytics YOLO** detection/tracking with **binary ROI masking (`project/data/mask.png`)** to ignore off-road clutter and log structured per-class counts (`counting_results.json`).

## Key Features & What Makes It Different
- **ROI Mask Filtering (`mask.png`)**: Masks out irrelevant background lanes/sky before running YOLO inference, reducing false positives and focusing compute on target lanes.
- **Structured Telemetry (`counting_results.json`)**: Logs timestamped `track_id`, vehicle `class`, and cumulative `total_count` (`deep.py`, `app.py`). Sample output in `counting_results.json` records `10` tracked motorcycle crossings.

## Project Structure
```
Vehicle-Detection-Counting-Using_YOLO_and_Masking/
├── app.py                   # VehicleCounter with YOLO + mask.png ROI filtering
├── deep.py                  # Extended VehicleCounter with deque tracking & JSON export
├── counting_results.json    # Sample logged crossing events & class counts
├── outputs/sample_detection.png
├── project/
│   ├── constant/            # Paths & configuration constants
│   ├── data/                # Sample video (4.mp4) & ROI mask (mask.png)
│   └── notebook/            # Boundary & counter-line helper scripts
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
