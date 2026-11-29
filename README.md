# Sentinal Eye

Sentinal Eye is an edge computer vision prototype for NVIDIA Jetson Orin Nano Super. Two IMX219 cameras feed a Python pipeline that runs InsightFace on the Jetson GPU and matches faces against a local gallery. A browser control panel starts and stops capture, previews both camera feeds, and displays device metrics and per-camera processing rates.

![Sentinal Eye control panel switching between idle and running with simulated telemetry](docs/control-panel.gif)

The demo uses the actual control panel with simulated session state and telemetry. The numbers are sample data.

## How it fits together

| Component | What it does |
| --- | --- |
| [Camera and inference pipeline](live_insightface.py) | Reads both CSI cameras, matches detections against enrolled profiles, and offers optional expression labels through an ONNX model. |
| [Session launcher](run.sh) | Selects camera, model, and output settings for terminal, monitor, or browser preview. |
| [Control panel](sentinal_gui.py) and [web UI](gui/) | Manage session state and enrollment, deliver camera frames, and display recognition and device telemetry. |
| [Jetson service](jetson/sentinal-eye.service) | Runs the HTTPS control panel on the Jetson so it can be used from a browser on the same network. |

## Run on the device

The target setup uses a Jetson Orin Nano Super, JetPack 7.2.1, two IMX219 CSI cameras, and an existing Python environment with the CUDA inference dependencies installed. From the project directory on the configured Jetson:

```sh
./run.sh          # Print detections and per-camera rates in the terminal
./run.sh --web    # Start a browser camera preview
```

See the [device runbook (Hebrew)](COMMANDS.md) for the full command list and control-panel setup.
