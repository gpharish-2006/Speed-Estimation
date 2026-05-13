# Vehicle Speed Estimation Using YOLOv8 and ByteTrack

This repository contains a Python script that detects vehicles, tracks them across frames, and estimates their real-time speed from video files. It leverages Ultralytics YOLOv8 for object detection and tracking, combined with OpenCV for video processing and visualization.

## Features

* **Vehicle Detection:** Identifies cars, motorcycles, buses, and trucks using a pre-trained YOLOv8 nano model.
* **Object Tracking:** Employs ByteTrack to maintain unique identities for individual vehicles across frames.
* **Speed Calculation:** Computes speed by measuring pixel displacement over time and converting pixels to metres.
* **Visual Alerts:** Highlights speeding vehicles in red and legal vehicles in green based on a configurable limit.
* **Video Export:** Saves the annotated tracking output directly to a local video file.

## How It Works

1. **Object Filtering:** The script filters YOLOv8 detections to target specific COCO classes:
   * Class 2: Car
   * Class 3: Motorcycle
   * Class 5: Bus
   * Class 7: Truck
2. **Centroid Tracking:** Calculates the centre point of each bounding box.
3. **Distance Mapping:** Measures the Euclidean distance between the current and previous frame centroids.
4. **Conversion:** Converts pixel movement to real-world metric speed using a Pixels-Per-Metre (ppm) scaling factor.


# Installation & Running (Using uv)

Ensure you have Python installed along with the required dependencies:

```bash
uv init speed-estimation

cd speed-estimation

uv venv

source .venv/bin/activate       (Linux / Mac)

.venv\Scripts\activate      (Windows)

uv add -r requirements.txt
```

## Setup and Configuration

You can customise the tracking behaviour by modifying these constants inside the script:

* **limit**: The speed threshold (in km/h) above which a vehicle is flagged for speeding. Default is 50.
* **ppm**: Pixels-Per-Metre ratio. Adjust this value based on your camera's perspective, angle, and distance from the road. Default is 0.04.

## Usage

1. Place your target video file in the project directory and name it `video.mp4`.
2. Run the detection script.
3. Press the `q` key while the video window is active to stop execution early.
4. Check your project directory for `output.mp4` to view the saved results.
