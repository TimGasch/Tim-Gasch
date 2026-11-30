# Hi, I'm Tim 👋

Solo developer from Germany, 16 year old student, working at the intersection of **machine learning, local-first AI and self-hosting**. I like understanding how things work under the hood, and making them faster, smaller and more private.

## 🚧 Currently building

### A tiny GUI grounding model for AI harnesses
Many LLMs can plan a task but struggle to click the right spot, especially smaller open-weight models (e.g. below 20B parameters). I'm building a dedicated grounding model that takes over this job inside AI harnesses.

- **Purpose**: give LLMs that are weak at clicking a reliable way to locate UI elements
- **Scope**: designed for both **browser** and **general desktop** use
- **Size**: **under 30M parameters**
- **Goal**: small enough to run locally on almost any device

### My own home server and voice assistant satellite
Lately I've been putting a lot of work into running my own server and connecting it to real hardware at home.

- **Voice assistant satellite**: brings my voice assistant beyond the PC
- **Fast despite a heavy pipeline**: the satellite delivers a response within **2-3 seconds**, running the full **STT → LLM → realistic TTS** chain
- **Local cat detection**: it can tell whether my cat is waiting at the front door, using **audio and video** from the door station (VTO) and **video** from the cameras on my NVR
- **Fully local**: everything, from the voice pipeline to the cat detection, runs on my own hardware with no cloud involved 🐈

## 🔬 What I've been digging into lately

### Machine learning & LLMs
- **Local LLM inference**: running and optimizing models with `llama.cpp` (Vulkan on AMD GPUs), comparing inference engines and their real-world trade-offs
- **Quantization**: evaluating how low-bit quantization affects quality, speed and memory across model families
- **Inference speed-ups**: speculative decoding, speculative prefill, persistent prefix KV-caching, streaming prefill
- **Fine-tuning** LLMs locally on my own hardware
- **Small, specialized models** for GUI grounding and agentic tool calling, and what it takes to train them efficiently without cloud compute

### Evaluation & benchmarking
- Created a **GUI grounding benchmark** covering everyday **Windows** tasks and **browser/website** use
- Built a custom **tool-calling benchmark framework** with five difficulty tiers, scaled by the number of tool calls, to compare small local models (e.g. Gemma and Qwen variants) on realistic agentic tasks

### Agents & tooling
- Tool calling, MCP, and plugin/sandbox architectures for LLM agents
- **Computer use**: GUI grounding for browser and desktop agents
- Automation systems that let models act on a desktop safely

### Self-hosting & smart home
- Building out my **own server** as the base for local AI services
- Integrating door stations, NVR cameras and local AI models

### Security
- Ongoing self-study in **cybersecurity** and privacy-preserving system design

## 🧾 Also
I take on client work building desktop automation tools for small businesses.

## 🔭 Currently interested in
- Making local models meaningfully faster without losing output quality
- Helping small local models operate real user interfaces reliably
- Privacy-friendly AI that works without the cloud
- Open, reproducible evaluation of small models

---

*Languages: German, Polish & English · Open to interesting projects and collaboration*
