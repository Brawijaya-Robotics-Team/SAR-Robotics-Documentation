# Vision: victim detection

## Versions

| Version | Model and tools | Output to STM32 | Location |
|---|---|---|---|
| v1 | YOLO, PyTorch | Binary: `0x3C 0x3E`, x, y (4 bytes each, big-endian) | `victim-detection-v1/Final Release Jetson Nano YOLO/detect.py` |
| v2 | SSD-MobileNet, `jetson-inference` | Text frame, see [communication](communication.md) | `victim-detection-v2/MEIRO_CV_ObjectDetection.py` |
| v3, v4 | Same model family, headless and CUDA variants | Text frame (v4) | `local:KRSRI 2026/Software/Vision/victim-detection-v2` |
| 2025 experiments | SSD, model `korban_krsri_v2` | Version 2 sends serial data | `local:KRSRI 2025/Vision MEIRO Final` |
| 2026 test | SSD, model `MEIRO-2026-v1` | Text frame | `local:KRSRI 2026/Software/JETSON/Test JETSON-CV` |

*Korban* means victim in Indonesian.

## Training record of v1

From `victim-detection-v1/Trained_Model/train` **[Verified]** as files: `yolov8n`, 640 px, 100 epochs, batch 16. Last epoch: precision 0.993, recall 0.998, mAP50 0.995, mAP50-95 0.963.

Treat these with care:

- The README says **YOLOv5n** at 320 px, but the training file says **YOLOv8n** at 640 px. It is unknown which model ran on the robot.
- The README uses `regional.onnx`, which is not in the repository.
- Very high scores on the team's own validation images do not show how the model behaves in another arena or light.

## Datasets

Victim datasets are in `local:KRSRI 2026/Software/Vision`. They are not in any repository found. Keep them safe: they are hard to rebuild.

## Compatibility warning

The 2024 firmware expects the **v1 binary** format. v2 and later send **text**. Do not mix them without changing the STM32 side.

## Possible next steps (written by the team)

Distance estimation, victim posture classification (standing, fallen, sitting) and model optimisation. **[Reported]**, `victim-detection-v2/README.md`.
