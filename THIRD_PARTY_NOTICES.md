# Third-party notices

reolink-tracker builds on the open-source projects below. Thank you to their authors. Each project stays under its own license. This file lists the direct dependencies, the tracking methods and the main bundled components, not every indirect dependency.

## Detection and tracking

| Project | Used for | License | Copyright |
|---|---|---|---|
| [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) | Person detection, and the BoT-SORT and ByteTrack trackers | AGPL-3.0, or a commercial license from Ultralytics | Ultralytics |
| [BoT-SORT](https://github.com/NirAharon/BoT-SORT) | Default tracking method, used through Ultralytics | MIT | (c) 2022 Nir Aharon |
| [ByteTrack](https://github.com/FoundationVision/ByteTrack) | Optional tracking method, used through Ultralytics | MIT | (c) 2021 Yifu Zhang |

## Python packages

These are installed from `requirements.txt` and are not stored in this repository.

| Project | Used for | License | Copyright |
|---|---|---|---|
| [opencv-python](https://github.com/opencv/opencv-python) | Video input, calibration, preview window | MIT | (c) Olli-Pekka Heinisuo |
| [OpenCV](https://github.com/opencv/opencv) | Included in opencv-python | Apache-2.0 | OpenCV contributors |
| [FFmpeg](https://ffmpeg.org) | Included in opencv-python, reads RTSP | LGPL-2.1 | FFmpeg developers |
| [python-osc](https://github.com/attwad/python-osc) | OSC messages | Unlicense | Public domain |
| [PyYAML](https://github.com/yaml/pyyaml) | Settings file | MIT | (c) 2017-2021 Ingy döt Net, (c) 2006-2016 Kirill Simonov |
| [NumPy](https://github.com/numpy/numpy) | Coordinate math | BSD-3-Clause | (c) 2005-2026 NumPy Developers |
| [lap](https://github.com/gatagat/lap) | Matching inside the trackers | BSD-2-Clause | (c) 2012-2025 Tomas Kazmar |
| [PyTorch](https://github.com/pytorch/pytorch) | Runs the model, installed by Ultralytics | BSD-3-Clause | PyTorch contributors |

## macOS app

| Project | Used for | License |
|---|---|---|
| [Tauri](https://github.com/tauri-apps/tauri) | App framework, `@tauri-apps/api` and `@tauri-apps/cli` | Apache-2.0 or MIT |
| [dirs](https://github.com/dirs-dev/dirs-rs), [serde](https://github.com/serde-rs/serde), [serde_json](https://github.com/serde-rs/json), [serde_yaml](https://github.com/dtolnay/serde-yaml), [thiserror](https://github.com/dtolnay/thiserror) | Rust libraries | MIT or Apache-2.0 |
| [cssparser](https://github.com/servo/rust-cssparser), [dtoa-short](https://github.com/upsuper/dtoa-short), [option-ext](https://github.com/soc/option-ext), [selectors](https://github.com/servo/stylo) | Indirect Rust dependencies | MPL-2.0 |
| [Vite](https://github.com/vitejs/vite) | Build tool | MIT |
| [TypeScript](https://github.com/microsoft/TypeScript) | Build tool | Apache-2.0 |
| [uv](https://github.com/astral-sh/uv) | Python setup | MIT or Apache-2.0 |

If a project is missing or credited incorrectly, please open an issue.
