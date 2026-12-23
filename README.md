# AI Vision Lab

A browser-based computer vision playground for exploring real-time perception, gesture recognition, and future system integration.

AI Vision Lab 是一個電腦視覺實驗專案，從即時手部追蹤出發，探索 AI 模型、前端視覺化與設備整合的應用。

## Live Demo

**[Launch AI Vision Lab](https://jordan-dev-0050.github.io/ai-vision-lab/)** — Try real-time hand tracking directly in your browser. Click 開啟鏡頭 (Start camera) and grant camera permission. No installation or API key is required.

## Current demo — Real-time hand tracking

- Webcam-based detection of up to two hands.
- 21 hand landmarks per detected hand, visualized on a mirrored camera feed.
- Rule-based finger counting and basic gesture classification (open palm, fist, V sign, pinch, pointing).
- Live inference FPS and landmark counts.
- Start/stop camera controls with permission and error handling.
- Client-side inference; this application does not upload or record camera frames.

## Quick start

No package installation or API key is required. A modern browser, webcam and internet connection are needed to load the model from the CDN.

```bash
git clone https://github.com/jordan-dev-0050/ai-vision-lab.git
cd ai-vision-lab
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in Chrome or Edge, select **開啟鏡頭**, and grant camera permission. Hold your hand in view and try different gestures. Select **停止** to release the camera.

Webcam access requires a secure context (HTTPS or localhost).

## Architecture

```mermaid
flowchart LR
    A[Webcam / getUserMedia] --> B[MediaPipe Hands]
    B --> C[21 landmarks per hand]
    C --> D[Canvas overlay]
    C --> E[Rule-based gesture classification]
    E --> F[Live results and metrics]
```

| Component | Technology |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript |
| Camera | Web MediaDevices API |
| Computer vision | MediaPipe Hands 0.4.1675469240 |
| Visualization | HTML Canvas |
| Gesture logic | Landmark geometry and angle/distance heuristics |

## Roadmap

- [x] Real-time hand landmark tracking
- [x] Basic gesture recognition and metrics
- [ ] Pose estimation and exercise repetition counting
- [ ] General object detection
- [ ] Industrial visual inspection prototype
- [ ] Optional REST API integration for external systems

Roadmap items are planned experiments, not implemented features.

## Limitations

- Gesture classification uses simple geometry heuristics, not a separately trained gesture model.
- Lighting, occlusion, camera positioning and device performance can affect results.
- The model is downloaded from a third-party CDN, so an internet connection is required on initial load.
- This is a proof of concept, not a validated production inspection or safety-control system.

## Development notes

The initial prototype was built with AI-assisted development using ChatGPT and integrates a pretrained MediaPipe model. The aim is to practice requirements definition, technology selection, implementation, validation, and system integration — not to claim original model training.

## References

- [MediaPipe Hands](https://chuoling.github.io/mediapipe/solutions/hands.html)
- [MediaDevices.getUserMedia()](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
