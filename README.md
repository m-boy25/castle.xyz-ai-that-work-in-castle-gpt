# castle.xyz-ai-that-work-in-castle-gpt
Curated list of tested, 100% on-device AI models (LLMs, SmolVLM vision, and SD-Turbo WebGPU diffusion) ready to load into the Castle gpt deck.


# Tested On-Device AI Models for Castle

This repository lists **verified, 100% client-side AI models** you can download from Hugging Face and load directly into the **Castle AI Deck** (`⚙️ Settings → + Add Model`).

Everything runs locally on your own phone or PC via **WebAssembly (`wllama` v4)** and **WebGPU/WASM (`onnxruntime-web`)** — **zero cloud servers, zero API keys, and works even in Airplane Mode** once your files are loaded.

---

## 1. Text Chat Models (`.gguf`)
*Upload 1 `.gguf` file (`Modality: Chat model (.gguf)`).*

| Model | Recommended File | Size | Notes |
| :--- | :--- | :--- | :--- |
| **[SmolLM2-135M-Instruct](https://huggingface.co)** | `SmolLM2-135M-Instruct-Q8_0.gguf` | ~145 MB | Fastest ChatML model; very light on mobile RAM. |
| **[SmolLM2-360M-Instruct](https://huggingface.co)** | `SmolLM2-360M-Instruct-Q4_K_M.gguf` | ~220 MB | Best balance of speed and smart replies on CPU. |
| **[Qwen2.5-0.5B-Instruct](https://huggingface.co)** | `qwen2.5-0.5b-instruct-q4_k_m.gguf` | ~398 MB | Strongest tiny model for following instructions and jokes. |
| **[Llama-68M-Chat-v1](https://huggingface.co)** *(GGUF)* | `llama-68m-chat-v1.q8_0.gguf` / `q2_k.gguf` | 36–73 MB | Ultra-fast tiny test model (including K-quant `Q2_K`). |

---

## 2. Vision / Image-to-Text Models (`.gguf` Pair)
*Select **Modality: Image to text (decoder + mmproj)** and attach **both** files together.*

| Model | Files to Attach Together | Total Size | Notes |
| :--- | :--- | :--- | :--- |
| **[SmolVLM-256M-Instruct](https://huggingface.co)** | `SmolVLM-256M-Instruct-Q8_0.gguf` (`175 MB`) + `mmproj-SmolVLM-256M-Instruct-Q8_0.gguf` (`104 MB`) | **279 MB** | Fast, accurate on-device image captioning; works great on phones and laptops. |
| **[SmolVLM-500M-Instruct](https://huggingface.co)** | `SmolVLM-500M-Instruct-Q8_0.gguf` (`437 MB`) + `mmproj-SmolVLM-500M-Instruct-Q8_0.gguf` (`104 MB`) | **541 MB** | Sharper visual detail while staying compact. |

---

## 3. Image Generation Models (`ONNX` Bundle)
*Select **Modality: Generate image** and stage all bundle files together.*

| Model | Files to Stage Together | Total Size | Notes |
| :--- | :--- | :--- | :--- |
| **[SD-Turbo (`schmuell/sd-turbo-ort-web`)](https://huggingface.co)** | `text_encoder.onnx` (`650 MB`), `unet.onnx` (`1.61 GB`), `vae_decoder.onnx`, `vocab.json`, `merges.txt` | **~2.34 GB** | Generates real images locally via WebGPU (`onnxruntime-web`) in 1–4 steps. |

> **Important setup tip for `SD-Turbo`:** Hugging Face names all three `.onnx` files `model.onnx` inside separate folders (`text_encoder/`, `unet/`, `vae_decoder/`). Rename them to **`text_encoder.onnx`**, **`unet.onnx`**, and **`vae_decoder.onnx`** before selecting them in the deck! *(Mobile users can also put all 5 files into a single `.zip` and upload the `.zip` directly.)*

---

## How to Chain Vision + Image Generation (`SmolVLM` → `SD-Turbo`)
1. Load **SmolVLM-256M** (`Image to text`) and **SD-Turbo** (`Generate image`) in `⚙️ Settings → + Add Model`.
2. Tap **`+`** next to the chat box to attach any photo.
3. Type a remix prompt like **`draw a balloon on the cat`** and hit **Send**:
   - **Step 1/2 (`image → text`):** `SmolVLM` analyzes your photo locally.
   - **Step 2/2 (`text → image`):** `SD-Turbo` combines your prompt with `SmolVLM`'s description and renders a brand-new image on WebGPU.
