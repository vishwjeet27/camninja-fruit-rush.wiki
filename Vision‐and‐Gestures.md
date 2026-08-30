# Computer Vision and Gesture Kinematics
## 1. MediaPipe Tasks API in Video Mode
Unlike single-frame detectors, CamNinja utilizes `RunningMode.VIDEO` with monotonic integer timestamps. This activates internal temporal tracking:
* Inference Latency: Dropped from ~40ms to **under 9ms** on standard consumer CPUs.
* Detection Confidence Threshold: Set to `0.40` to maintain tracking through high-speed motion blur.
## 2. Ergonomic Active Play Zone (FOV Margin Scaling)
To prevent physical fatigue and avoid hands exiting the camera frame when slashing corner targets:
* The active camera area is bounded by a 16% horizontal and vertical margin (`TRACKER_MARGIN_X = 0.16`, `TRACKER_MARGIN_Y = 0.16`).
* Coordinates inside the central 68% of the camera field are normalized to 100% of the game display canvas:
$$X_{\text{game}} = \text{clamp}\left(\frac{X_{\text{norm}} - \text{margin}}{1.0 - 2\cdot\text{margin}}, 0.0, 1.0\right) \times W_{\text{canvas}}$$
## 3. One-Euro Adaptive Filter
Dynamically switches smoothing strength based on velocity:
* **Hover / Stationary ($v < 40\text{ px/s}$):** $\alpha \approx 0.40$ eliminates subtle hand tremors for smooth UI interactions.
* **Fast Slash ($v \ge 240\text{ px/s}$):** $\alpha \approx 0.90$ eliminates lag, ensuring real-time response.
