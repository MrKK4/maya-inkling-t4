# maya-inkling-t4

Prebuilt [maya-ik2](https://github.com/alesha-pro/maya-inkling-mini) (Project Maya engine for Thinking Machines' Inkling 2 Mini) for **NVIDIA Tesla T4 (sm_75)**, e.g. Kaggle's 2x T4. Built so it doesn't have to be compiled every session.

- Source: `alesha-pro/maya-inkling-mini` at commit `262540e42ddc3523ee8b0e1cb94fa3cd9d879210`
- Built on Kaggle, CUDA 13.0, `-DCMAKE_CUDA_ARCHITECTURES=75`
- Contents: the repo's Python server (`serve/`, `maya.py`), `build/maya-ik2`, and the CUDA runtime libraries it links in `lib/`
- `build-vision/bin/maya-vision`: image encoder (CPU build, llama.cpp 3cf03257 + upstream `tools/vision/inkling2v_patch.py`)

## Use

```bash
wget https://github.com/MrKK4/maya-inkling-t4/releases/download/v0.2.0-sm75/maya-inkling-t4-sm75.tar.gz
tar -xzf maya-inkling-t4-sm75.tar.gz && cd maya-inkling-t4
export LD_LIBRARY_PATH=$PWD/lib:$LD_LIBRARY_PATH
pip install numpy jinja2 regex pyyaml tqdm requests pillow psutil "jsonschema>=4.18,<5" huggingface_hub
# models + config: see https://huggingface.co/alesha-pro/Inkling-2-Mini-GSQ-RCO-Uncensored-GGUF
python serve/server.py --engine maya --config <config.json> --host 127.0.0.1 --port 18000
```

## License

MIT, same as upstream (see LICENSE). All credit to Peasant Smith, the Project Maya contributors and alesha-pro. CUDA runtime libraries are NVIDIA redistributables under the CUDA EULA.

## Measured on Kaggle 2x T4 (v0.2.0)

GSQ-RCO IQ3_S uncensored (`--ablate`), 262K context, FP8 KV, DSpark drafter on GPU 1 (`--gpus 2`, `IK2_DRAFT_GPU=1`, output head converted to Q8_0): 34-36 tok/s client, ~49 tok/s server decode. Images ~7 s (CPU encoder). Ready-made Kaggle notebook: `maya-inkling-2-mini-cloudflared.ipynb`.
