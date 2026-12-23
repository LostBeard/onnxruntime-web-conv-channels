# onnxruntime-web-conv-channels

`Conv` gives wrong results on WebGPU in `onnxruntime-web` 1.31.1 and earlier, without an error, when

- the number of input channels is a multiple of 3, but not of 4, and more than 3 (6, 9, 15, ... 99), and
- the number of output channels is a multiple of 4, and
- the kernel is larger than 1x1.

The same models are right on `wasm`. Only plain JavaScript and `onnxruntime-web` run on the page.

Live page: https://lostbeard.github.io/onnxruntime-web-conv-channels/ (needs WebGPU)

A real model with this problem is `Xenova/modnet`, background removal in Transformers.js, which has a `Conv` with 99 input channels:
https://lostbeard.github.io/onnxruntime-web-conv-channels/model.html

## Status

ONNX Runtime has fixed this: [#32928](https://github.com/microsoft/onnxruntime/issues/32928) is the report and
[#33432](https://github.com/microsoft/onnxruntime/pull/33432) the fix (2026-10-19), and it is in ONNX Runtime 1.32.0. On 2026-12-23 the latest
`onnxruntime-web` on npm is still 1.31.1, which does not have it.

Transformers.js: [huggingface/transformers.js#2023](https://github.com/huggingface/transformers.js/issues/2023) asks for a version with the fix.

| onnxruntime-web | 6 and 99 input channels | |
|---|---|---|
| 1.24.3 | **wrong** | the oldest version tested |
| 1.30.0 | **wrong** | |
| 1.31.0-dev.20260914-8d85527a0 | **wrong** | used by Transformers.js 4.3.2 |
| 1.31.0-dev.20260918-bc8e7ed75 | **wrong** | |
| 1.31.1 | **wrong** | latest on npm, used by Transformers.js 4.4.0-next.2 |
| 1.32.0-dev.20261030-b5fe413d0 | right | the first version on npm with the fix |
| 1.33.0-dev.20261112-74f861c52 | right | |

## Results

Every device with WebGPU gives the same wrong results, so this does not depend on the GPU. Tested 2026-12-23, all but the first on real devices of
BrowserStack. NVIDIA and AMD were not tested.

"Wrong" lists the numbers of input channels with a wrong result, of 3, 4, 5, 6, 8, 9, 12, 15 and 99. 1.31.0-dev.20260914 gives the same as 1.31.1 on
each of them.

| Device | Browser | GPU | Wrong, 1.31.1 | Wrong, 1.32.0-dev.20261030 |
|---|---|---|---|---|
| PC, Windows 10 | Chrome 159 | Intel Iris Plus 640 | 6, 9, 15, 99 | none |
| Mac, Golden Gate | Chrome 159 | Apple M6 | 6, 9, 15, 99 | none |
| Mac, Golden Gate | Safari 27.0 | Apple | 6, 9, 15, 99 | none |
| Mac, Sonoma | Chrome 159 | Apple M1 | 6, 9, 15, 99 | none |
| Mac, Ventura | Chrome 159 | Intel UHD Graphics 630 | 6, 9, 15, 99 | none |
| iPhone 17 | Safari 26.5 | Apple | 6, 9, 15, 99 | none |
| iPhone 15 | Safari 26.2 | Apple | 6, 9, 15, 99 | none |
| Google Pixel 11 | Chrome 152 | PowerVR C-Series CXTP-48-1536 | 6, 9, 15, 99 | none |
| Google Pixel 10 | Chrome 152 | PowerVR D-Series DXT-48-1536 | 6, 9, 15, 99 | none |
| Google Pixel 9 | Chrome 152 | ARM Mali-G715 | 6, 9, 15, 99 | none |
| Samsung Galaxy Tab S11 | Chrome 152 | ARM Mali-G925-Immortalis MC12 | 6, 9, 15, 99 | none |
| Samsung Galaxy S26 | Chrome 152 | Qualcomm Adreno 840 | 6, 9, 15, 99 | none |
| Samsung Galaxy S26 Ultra | Chrome 152 | Qualcomm Adreno 840 | 6, 9, 15, 99 | none |
| OnePlus 13R | Chrome 152 | Qualcomm Adreno 750 | 6, 9, 15, 99 | none |

No WebGPU, so no result: Samsung Galaxy S24 (Android 14, Xclipse 940) and a Windows 11 virtual machine.

`Xenova/modnet`, average difference of the transparency between `wasm` and `webgpu`:

| Device | Transformers.js 4.3.2 | with 1.32.0-dev.20261030 |
|---|---|---|
| PC, Intel Iris Plus 640, Chrome 159 | 23.70 % | 0.00 % |
| Mac, Apple M6, Chrome 159 | 23.75 % | 0.00 % |
| Google Pixel 9, Chrome 152 | 23.80 % | 0.00 % |
| iPhone 18 Pro, Safari 27.2 | 23.83 % | 0.00 % |

## What it does

`index.html` runs nine models with one 3x3 `Conv`, all weights 1. Input channel 1 is filled with 1, channel 2 with 2, and so on, so each output value has
to be 9 * (1 + 2 + ... + channels). With 6 input channels that is 189, and 1.31.1 gives 108 on WebGPU, which is 9 * (1 + 2 + 3 + 1 + 2 + 3): the shader
reads the channels in groups of three, and for the second group it reads channels 1, 2 and 3 again in place of 4, 5 and 6. It divides the number of the
first channel of a group by 4, but this input is not stored in groups of 4. The first group starts at 0, so 3 input channels are right. The same
calculation gives exactly the wrong values for 9, 15 and 99 input channels.

`model.html` runs `Xenova/modnet` with Transformers.js 4.3.2 on `wasm` and on `webgpu`, and shows both pictures. `?ort=VERSION` replaces the ONNX Runtime
that Transformers.js uses.

## Files

- `index.html`: the `Conv` alone, on three versions of `onnxruntime-web`.
- `model.html`: the same problem in a real model.
- `models/`: the nine models, 0.5 to 14 KB each.
- `make_models.py`: how the models were made.

To run it on your own computer, serve the folder with any web server, for example `python -m http.server`, and open `http://localhost:8000`.

Found 2026-12-23 while testing the background removal demo of
[SpawnDev.SpawnJS.TransformersJS](https://github.com/LostBeard/SpawnDev.SpawnJS.TransformersJS).
