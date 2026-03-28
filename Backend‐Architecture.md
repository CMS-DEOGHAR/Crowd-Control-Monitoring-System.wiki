# ⚙️ Backend APIs & Architecture

The backend acts as the bridge between the heavy AI processing pipeline and the client-facing UI Dashboard. It needs to be extremely fast and capable of handling real-time data streams.

## ⚙️ Tech Stack
* **Framework:** FastAPI (Python) / Node.js
* **Real-time Protocol:** WebSockets (`Socket.io`)
* **Video Streaming:** WebRTC or HTTP Multipart Streaming

## 📡 Core Responsibilities
1. **Receive Data:** Listen to the AI Pipeline for frame-by-frame updates (current IN/OUT count, crowding alerts).
2. **Broadcast Data:** Push these updates instantly to the React frontend without requiring page reloads.
3. **Alert Thresholds:** If `Current Occupancy > Threshold`, trigger a `CRITICAL_ALERT` event.

## 🔌 WebSocket Events Reference
* `stream_frame`: Emits the base64 encoded video frame with bounding boxes.
* `crowd_update`: Emits JSON `{ "in": 150, "out": 45, "current_occupancy": 105 }`.
* `trigger_alert`: Emits warning if the temple hall is overcrowded.