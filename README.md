English | [简体中文](./README_cn.md)

# MobileNetV1

Supported platforms: **NX-3000-D008-M** and **NX-5000-D016-M**.

MobileNetV1 1.0 (ImageNet-1k 1000 classes, timm weights). Models are compiled with BSTNNX 8.3.1 for both platforms. This repository provides the compiled packages, Python and C++ samples, conversion configs and test reports.

## Overview

- **Task**: Image classification
- **Paper / Reference**: https://arxiv.org/abs/1704.04861
- **Upstream**: [huggingface/pytorch-image-models (timm)](https://github.com/huggingface/pytorch-image-models)
- **Toolchain**: BSTNNX 8.3.1 (`8.3.1-de1720ad`)
- **Board runtime**: libbsnnrt 0.13.0

Training code is not part of this repository.

### Deployment notes

- Input: 224x224 RGB normalized (mean=0.5, std=0.5) quantized to WHD INT8 per `.meta`.
- Output: 1000-class logits; softmax and Top-K run on CPU.
- Calibration: NX-5000-D016-M uses `percentile_0.99999` (`size_limit=200`); NX-3000-D008-M uses `percentile_0.999999` (`size_limit=200`) to avoid power-of-two scale clipping on `blocks.3.5/conv_dw` before ReLU6.

## Supported models

| Model | Task | Input | Parts | NX-3000-D008-M (FPS) | NX-5000-D016-M (FPS) |
|-|-|-|-:|-:|-:|
| `mobilenetv1-cls` | Image classification | 1x3x224x224 | 1 | [220.50](benchmarks/a1000/mobilenetv1-cls-a1000/classify.md) | [357.86](benchmarks/c1200/mobilenetv1-cls-c1200/classify.md) |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds. Single-package rates use the unrounded latency. Split-model sums use the displayed millisecond values. Stability is measured separately. [Method](./evaluator/README.md)

## Accuracy

| Model | Dataset | Metric | FP32 (ONNX Runtime) | NX-3000-D008-M (INT8) | NX-5000-D016-M (INT8) |
|-|-|-|-:|-:|-:|
| `mobilenetv1-cls` | Imagenette2-320 val (3925 images) | Top-1 / Top-5 (%) | 82.37 / 97.25 | 74.29 / 93.15 | 74.42 / 93.25 |

For the evaluation method, see [evaluator/README.md](./evaluator/README.md).

## Model packages

| Platform | Model | Package directories (execution order) | Size | Config | Report |
|-|-|-|-:|-|-|
| NX-3000-D008-M | `mobilenetv1-cls` | `mobilenetv1-cls-a1000` | 5.8 MiB | [1](conversion/configs/a1000/mobilenetv1-cls-a1000/classify.yaml) | [1](benchmarks/a1000/mobilenetv1-cls-a1000/classify.md) |
| NX-5000-D016-M | `mobilenetv1-cls` | `mobilenetv1-cls-c1200` | 5.8 MiB | [1](conversion/configs/c1200/mobilenetv1-cls-c1200/classify.yaml) | [1](benchmarks/c1200/mobilenetv1-cls-c1200/classify.md) |

The model packages are stored in this repository under `model/<chip>/<package>/` and can be used on the board right after cloning. Run `sh tools/verify.sh --chip <chip> <model>` to check every file against the SHA256 in `manifest.yaml`.

## Layout

```text
.
├── README.md / README_cn.md
├── LICENSE                                # MIT
├── manifest.yaml                          # model index and per-file SHA256
├── model/<chip>/<package>/                # compiled model packages
├── conversion/                            # export assets and compile configs
├── benchmarks/<chip>/<package>/<task>.md  # per-package test report
├── runtime/{common,cpp*,python}/          # Python and C++ samples, shared headers
├── evaluator/                             # benchmark and accuracy instructions
├── test_data/                             # sample inputs and reference outputs
└── tools/                                 # zoo.py, verify / run / benchmark scripts, bsnn_bench
```

## Quick start

Requirements on the board: libbsnnrt 0.13.0 with PyBSNN, Python 3 with numpy, opencv-python and PyYAML, and g++ / CMake for the C++ sample.

Check the board installation with `python3 -c "import pybsnn"`. To install PyBSNN, obtain a wheel matching the board image, Python ABI and libbsnnrt from the corresponding SDK release. Copy it to the board. The repository does not include a wheel.

```bash
read -r -p "PyBSNN wheel path: " PYBSNN_WHEEL
sh tools/install_pybsnn.sh "$PYBSNN_WHEEL"
```

Start at the repository root on the board. The C++ demo requires CMake, a C++17 compiler and development files for OpenCV, libbsnnrt and libbsrpc. The build directory uses the chip suffix expected by the launcher. Use `CHIP=a1000` on NX-3000-D008-M or `CHIP=c1200` on NX-5000-D016-M.

```bash
# On the board, from the repository root (use --chip a1000 on NX-3000-D008-M where supported)
CHIP=c1200
python3 tools/zoo.py list
sh tools/verify.sh --chip "$CHIP" mobilenetv1-cls
sh tools/run.sh mobilenetv1-cls --chip "$CHIP"
sh tools/benchmark.sh mobilenetv1-cls --chip "$CHIP"

# Python sample (PyBSNN)
(cd runtime/python && python3 pybsnn_demo.py)

# C++ sample (native build on the board)
cmake -S runtime/cpp -B "runtime/cpp/build-$CHIP" -DCMAKE_BUILD_TYPE=Release
cmake --build "runtime/cpp/build-$CHIP" -j2
(cd runtime/cpp && bash run_demo.sh "$CHIP" mobilenetv1-cls)
```

To compile the models yourself, see [conversion/README.md](./conversion/README.md).

## License

The code and documentation in this repository are licensed under the MIT License, see [LICENSE](./LICENSE).

The models are derived from the third-party projects and datasets below. Use and redistribution of the compiled models must also follow their licenses:

| Component | Source | License |
|-|-|-|
| Model code and weights | [huggingface/pytorch-image-models (timm)](https://github.com/huggingface/pytorch-image-models) | Apache-2.0 |
| Training data | [ImageNet-1k (non-commercial research use)](https://image-net.org/download) | Non-commercial research |
