# 🧠 AI & Computer Vision Pipeline
**Lead:** Amit Chanchal

This module is the core brain of the Deoghar CMS. It handles real-time video processing, object detection, and tracking.

## ⚙️ Tech Stack
* **Detection Model:** YOLOv10 (Nano version for high FPS on CPU/Edge devices)
* **Tracking Algorithm:** ByteTrack (Handles occlusion in crowded temple gates)
* **Geometry & Counting:** `supervision` library (LineZone for virtual tripwires)
* **Density Estimation:** FIDT / CSRNet (Planned for Garbhagriha ultra-dense crowds)

## 🔄 The Pipeline Flow
1. **Frame Extraction:** Fetch frames via OpenCV from local `.mp4` or RTSP stream.
2. **Inference:** YOLOv10 detects 'person' class (COCO ID: 0).
3. **Tracking:** ByteTrack assigns a unique ID to each detected person.
4. **Logic Trigger:** If a bounding box center crosses the `LineZone`, the IN/OUT counter increments.
5. **Data Export:** The final count and bounding box coordinates are formatted into JSON to be sent to the Backend via WebSockets.

## 📝 Current Status
* [x] Local video testing completed successfully (~18 FPS on CPU).
* [ ] RTSP integration (Pending).
* [ ] GPU optimization (Pending).