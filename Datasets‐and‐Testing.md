# 📊 Datasets & Testing Strategy
**Lead:** Neel

To ensure our AI model doesn't fail during actual festivals (like Shravani Mela), we need to test it against ultra-high-density crowd footage.

## 📂 Primary Datasets for Research
If we train custom density models, we will use:
1. **ShanghaiTech Crowd Counting Dataset:** Standard dataset for head counting.
2. **UCF-QNRF Dataset:** Contains ultra-high density images (up to 12,000 people per image). Useful for Garbhagriha simulation.

## 🧪 Testing Phases
* **Phase 1 (Current):** Basic local video testing (`sample_crowd.mp4`) using YOLOv10 to verify ByteTrack and supervision logic.
* **Phase 2:** Testing with YouTube live streams of railway stations or public squares to simulate RTSP camera feeds.
* **Phase 3:** Integration testing – Ensuring the Vite dashboard accurately reflects the AI counts with less than 500ms latency.
* **Phase 4:** Stress testing the system with multiple camera feeds simultaneously.