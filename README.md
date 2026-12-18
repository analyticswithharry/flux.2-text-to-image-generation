<h1 align="center">FLUX.2 klein 4B: Text-to-Image on a Mac</h1>

<p align="center">
  Generate images locally on Apple Silicon with quantised <b>FLUX.2 klein 4B</b> and
  <a href="https://github.com/leejet/stable-diffusion.cpp">stable-diffusion.cpp</a> (Metal).<br>
  One notebook, no cloud, no API keys.
</p>

<p align="center">
  <img alt="Apple Silicon" src="https://img.shields.io/badge/Apple%20Silicon-Metal-000000?style=flat-square&logo=apple&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white">
  <img alt="Hugging Face" src="https://img.shields.io/badge/Models-Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black">
  <img alt="Offline" src="https://img.shields.io/badge/Runs-Offline-2ea44f?style=flat-square">
</p>

<p align="center"><b>Author:</b> Hemant Thapa, University of East London</p>

---

<h2><img src="https://api.iconify.design/lucide:sparkles.svg?color=%230969da" width="22" height="22" align="absmiddle"> Features</h2>

- Runs fully offline on a Mac (Apple Silicon, Metal backend)
- Low-memory friendly: quantised models, CPU offloading and VAE tiling
- Downloads the latest prebuilt `sd-cli` macOS arm64 binary automatically (optional build-from-source cell included)
- Simple `generate()` helper: prompt, size and seed in, image out
- Outputs saved as PNG with the seed in the filename, so results are reproducible

<h2><img src="https://api.iconify.design/lucide:cpu.svg?color=%230969da" width="22" height="22" align="absmiddle"> Models</h2>

| Part | File | Size |
|------|------|------|
| Diffusion model | `flux-2-klein-4b-Q4_K_M.gguf` | ~2.60 GB |
| Text encoder | `Qwen3-4B-Q3_K_M.gguf` | ~2.08 GB |
| VAE | `split_files/vae/flux2-vae.safetensors` | ~0.34 GB |

Download them into a folder named `FLUX.2-klein-4B-GGUF` (for example from Hugging Face). The notebook searches the working directory and its parents for that folder.

<h2><img src="https://api.iconify.design/lucide:clipboard-check.svg?color=%230969da" width="22" height="22" align="absmiddle"> Requirements</h2>

- Mac with Apple Silicon (M1 or later)
- macOS with Python 3.9+
- Jupyter (`pip install notebook`, or use VS Code / JupyterLab)
- *Optional, only for building from source:* `git` and `cmake`
  ```bash
  xcode-select --install
  brew install cmake
  ```

<h2><img src="https://api.iconify.design/lucide:folder-tree.svg?color=%230969da" width="22" height="22" align="absmiddle"> Project structure</h2>

```
Flux/
├── FLUX.2-klein-4B-GGUF/
│   ├── flux-2-klein-4b-Q4_K_M.gguf
│   ├── Qwen3-4B-Q3_K_M.gguf
│   └── split_files/vae/flux2-vae.safetensors
├── flux_outputs/            # generated images (created automatically)
├── <your-notebook>.ipynb
└── README.md
```

The `sd-cli` binary is stored in `~/sd-cli-bin/` (or `~/stable-diffusion.cpp/build/bin/` if you build from source).

<h2><img src="https://api.iconify.design/lucide:rocket.svg?color=%230969da" width="22" height="22" align="absmiddle"> Getting started</h2>

1. **Clone this repo**
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```
2. **Download the three model files** and place them as shown above.
3. **Open the notebook** and run the cells from top to bottom:
   1. Imports
   2. Settings (locates models, validates files)
   3. Model file check
   4. Download (or build) `sd-cli`
   5. Define `generate()`
   6. Generate images

<h2><img src="https://api.iconify.design/lucide:terminal.svg?color=%230969da" width="22" height="22" align="absmiddle"> Usage</h2>

```python
generate("a cozy wooden cabin in a snowy forest at dusk, warm light in the windows, cinematic",
         width=768, height=768, seed=42)
```

| Argument | Default | Description |
|----------|---------|-------------|
| `prompt` | required | Text description of the image |
| `width`, `height` | `512` | Output size in pixels |
| `seed` | random | Set for reproducible results |

Images are saved to `flux_outputs/flux_<timestamp>_<seed>.png` and displayed inline.

**Generation settings used**

- `--steps 4` and `--cfg-scale 1.0` (klein is a distilled, few-step model)
- `--diffusion-fa` (flash attention) and `--vae-tiling` to reduce memory
- `--offload-to-cpu` when `OFFLOAD_TO_CPU = True`
- `-t 4` CPU threads

<h2><img src="https://api.iconify.design/lucide:timer.svg?color=%230969da" width="22" height="22" align="absmiddle"> Example timings</h2>

Measured on a MacBook with Apple Silicon:

| Resolution | Time |
|-----------|------|
| 512×512 | ~37 s |
| 768×768 | ~66–92 s |
| 1024×768 | ~119 s |

Timings vary with prompt length, available memory and background apps.

<h2><img src="https://api.iconify.design/lucide:image.svg?color=%230969da" width="22" height="22" align="absmiddle"> Example prompts</h2>

- **Studio shot:** `a cat holding a sign that says Harry, studio photo, soft light`
- **Landscape:** `a cozy wooden cabin in a snowy forest at dusk, warm light in the windows, cinematic`
- **Sci-fi:** `two astronauts playing basketball on the surface of Mars, cinematic, photorealistic`
- **Fine art:** `an elegant woman in the style of a Renaissance oil painting, Tudor dress, English countryside`

<h2><img src="https://api.iconify.design/lucide:wrench.svg?color=%230969da" width="22" height="22" align="absmiddle"> Troubleshooting</h2>

| Problem | Fix |
|---------|-----|
| Out of memory / crash | Use `width=512, height=512`, keep `OFFLOAD_TO_CPU = True`, close other apps |
| `git` or `cmake` not found | `xcode-select --install` and `brew install cmake` |
| Model file not found | Check the folder is named `FLUX.2-klein-4B-GGUF`; list files with `find ~/Desktop/FLUX.2-klein-4B-GGUF -type f -not -path "*/.cache/*"` |
| Binary flags changed (the project updates often) | Run `~/sd-cli-bin/sd-cli --help` and adjust the command in `generate()` |
| macOS blocks the binary | Right-click it in Finder, choose Open, or run `xattr -d com.apple.quarantine ~/sd-cli-bin/sd-cli` |

<h2><img src="https://api.iconify.design/lucide:heart-handshake.svg?color=%230969da" width="22" height="22" align="absmiddle"> Acknowledgements</h2>

- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) by leejet
- [FLUX.2 klein](https://huggingface.co/black-forest-labs) by Black Forest Labs
- [Qwen3](https://huggingface.co/Qwen) text encoder by the Alibaba Qwen team

<h2><img src="https://api.iconify.design/lucide:scale.svg?color=%230969da" width="22" height="22" align="absmiddle"> License</h2>

Notebook code: add your preferred license (e.g. MIT). Model weights are subject to their own licenses, so check the original model pages before any commercial use.
