# MobileNetV1 · `mobilenetv1-cls-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `mobilenetv1-cls`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **4.535 ms** (rounds: 4.534, 4.535, 4.536 ms, 50 inferences per round) |
| Equivalent rate | **220.50 FPS** |
| Probe latency | 4.564 ms |
| NPU memory | 15.6 MiB (weights 5.7 MiB, internal 9.7 MiB, I/O 0.1 MiB) |
| Stability | 1093 inferences in 5.00 s, 0 failures |
| Model UID | `0x94d097c8` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `input` | 1x3x224x224 | INT8 | DEFAULT | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/a1000/mobilenetv1-cls-a1000/`, compiled from [`conversion/configs/a1000/mobilenetv1-cls-a1000/classify.yaml`](../../../conversion/configs/a1000/mobilenetv1-cls-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `mobilenetv1-cls.ModelGraph.bin` | 480 | `d73a609479474ec52befe3e9d37520d0b3245d426d5cb89ac56cf0279f4878c7` |
| `mobilenetv1-cls.ModelGraph.bin.txt` | 8,279 | `e0785bb93257d735c51ddca933f5c990188c5c200daaf45ddcecace0066b97c4` |
| `mobilenetv1-cls.meta` | 1,568 | `847f1e6154177d10abfa8160616d881b035560b8018d23256aaa1fd976e08cf3` |
| `mobilenetv1-cls.sdag.bin` | 30,208 | `4d4b7b5b13ace17835017b58770e898a7b1f570ffe6f97046ed32ab2382325b8` |
| `weights.bin` | 5,995,520 | `9904a59e91e6f0536dc3e4181527bb05ff4d8d3f7b09b433cab53c689e65eeb6` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 mobilenetv1-cls
sh tools/benchmark.sh mobilenetv1-cls --chip a1000
```
