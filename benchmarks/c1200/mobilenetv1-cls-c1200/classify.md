# MobileNetV1 · `mobilenetv1-cls-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `mobilenetv1-cls`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **2.794 ms** (rounds: 2.794, 2.795, 2.791 ms, 50 inferences per round) |
| Equivalent rate | **357.86 FPS** |
| Probe latency | 2.942 ms |
| NPU memory | 15.6 MiB (weights 5.7 MiB, internal 9.7 MiB, I/O 0.1 MiB) |
| Stability | 1778 inferences in 5.00 s, 0 failures |
| Model UID | `0xf96d5d54` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `input` | 1x3x224x224 | INT8 | DEFAULT | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/c1200/mobilenetv1-cls-c1200/`, compiled from [`conversion/configs/c1200/mobilenetv1-cls-c1200/classify.yaml`](../../../conversion/configs/c1200/mobilenetv1-cls-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `mobilenetv1-cls.ModelGraph.bin` | 480 | `d73a609479474ec52befe3e9d37520d0b3245d426d5cb89ac56cf0279f4878c7` |
| `mobilenetv1-cls.ModelGraph.bin.txt` | 8,279 | `e0785bb93257d735c51ddca933f5c990188c5c200daaf45ddcecace0066b97c4` |
| `mobilenetv1-cls.meta` | 1,565 | `7a38ad1358ccf717ec42651f18adcc4c575a024c995a62f75e7b3eedd738af95` |
| `mobilenetv1-cls.sdag.bin` | 30,208 | `ee5aa2cd7c82fbde6c8a610d9d7c0161ed2f977485047dc4f11f10f85a629cd6` |
| `weights.bin` | 6,000,896 | `f1919ae20ac733e9221930280c073818026f28f58bfa2b94d79c06b2cae4f040` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 mobilenetv1-cls
sh tools/benchmark.sh mobilenetv1-cls --chip c1200
```
