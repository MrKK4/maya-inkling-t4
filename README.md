# maya-inkling-t4

Prebuilt [Project Maya](https://github.com/mw00/project-maya) `maya-ik2` (engine for Thinking Machines' Inkling 2 Mini) for **NVIDIA Tesla T4 (sm_75)**, e.g. Kaggle's 2x T4, so it doesn't have to be compiled every session.

## v0.3.0 (current)

- Source: `mw00/project-maya` at commit `3ab51d48c84df7fd8c9ffbc1416508d8c1f81abd` (Maya 1.1.88), CUDA 13.0, `-DCMAKE_CUDA_ARCHITECTURES=75`
- `build/maya-ik2`, `build-vision/bin/maya-vision` (CPU image encoder: llama.cpp 3cf03257 + `tools/vision/inkling2v_patch.py`), the Python server (`serve/`), and the CUDA runtime libraries in `lib/`
- Measured on Kaggle 2x T4 with [JoaoZaokk Heretic UD-Q4_K_XL](https://huggingface.co/JoaoZaokk/Inkling-2-Mini-Heretic-GGUF) (uncensored), 262K context, FP8 KV, DSpark drafter on GPU 1 (`--gpus 2`, `IK2_DRAFT_GPU=1`, output head converted to Q8_0): 33 tok/s client, 4/4 hidden-test coding tasks, images ~7.5 s, multi-turn tool calls OK.

Older: v0.1.0 / v0.2.0 were built from `alesha-pro/maya-inkling-mini` (Maya 1.1.84; v0.2.0 has a tool-result bug fixed upstream in e2bae9e).

## Use

```bash
wget https://github.com/MrKK4/maya-inkling-t4/releases/download/v0.3.0-sm75/maya-inkling-t4-sm75.tar.gz
tar -xzf maya-inkling-t4-sm75.tar.gz && cd maya-inkling-t4
export LD_LIBRARY_PATH=$PWD/lib:$LD_LIBRARY_PATH
pip install numpy jinja2 regex pyyaml tqdm requests pillow psutil "jsonschema>=4.18,<5" huggingface_hub
python serve/server.py --engine maya --config <config.json> --host 127.0.0.1 --port 18000
```

A ready Kaggle notebook (`maya-inkling-2-mini-cloudflared.ipynb`) downloads this release, the model and the drafter, and opens a Cloudflare tunnel.

## License

MIT, same as upstream (see LICENSE). All credit to Peasant Smith and the Project Maya contributors. CUDA runtime libraries are NVIDIA redistributables under the CUDA EULA.
