<img width="1600" height="400" alt="github" src="https://github.com/user-attachments/assets/df30e221-ff14-4851-9d9a-32480452526a" />

# Hi, I'm Francisco Salgado (FranGuh)

**Full-Stack Developer · Local AI Engineer**
Morelos, México · Open to remote Full-Stack and AI Engineer roles, or relocation · Spanish (native) / English (advanced)

I build web apps (React, Node.js, PostgreSQL, AWS) and desktop apps (Tauri, Rust) that run AI models on the user's own hardware: no cloud, no subscription, private by default. I ship most of this work as open source under **[Plynte Labs](https://github.com/plynte-labs)**, with streamers as the main audience.

---

### Highlights

- **Python → Rust rewrite (LiveAudio):** moved the whole pipeline (audio capture, voice activity detection, speech recognition, WebSocket broadcast, process supervision) from Python to native Rust. Idle memory went from **~959 MB to ~65 MB** and cold start from **~2.8 s to ~17 ms**. [See benchmarks →](https://github.com/plynte-labs/LiveAudio#results-native-rust-ort-vs-legacy-python)
- **Local speech recognition on any GPU:** NVIDIA Parakeet and Whisper running on ONNX Runtime with DirectML (NVIDIA, AMD and Intel GPUs) or CPU, streamed as live subtitles into OBS.
- **Production full-stack work (RaukeIT, 2025):** image-sharing platform and product catalog with Stripe payments, JWT auth, AWS S3 uploads, PostgreSQL and MongoDB.

---

### Featured projects

<p align="center">
  <a href="https://github.com/plynte-labs/LiveAudio"><img src="assets/liveaudio.png" alt="LiveAudio: live local subtitles for streamers" width="49%"></a>
  <a href="https://github.com/plynte-labs/OpenCohost"><img src="assets/opencohost.png" alt="OpenCohost: local AI co-host for streamers" width="49%"></a>
  <a href="https://github.com/plynte-labs/brick-draw"><img src="assets/brick-draw.png" alt="Brick.draw: lightweight drawing app" width="49%"></a>
  <a href="https://plynte.com"><img src="assets/plynte-labs.png" alt="Plynte Labs: open-source local-first AI tools" width="49%"></a>
</p>

| Project | Stack | What it does |
| --- | --- | --- |
| **[LiveAudio](https://github.com/plynte-labs/LiveAudio)** | `Rust` `Tauri 2` `ONNX Runtime` `Parakeet` `Whisper` `WebSocket` | Real-time local subtitles for streamers. 100% native Rust, no Python needed, OBS overlay, Windows/Linux. |
| **[OpenCohost](https://github.com/plynte-labs/OpenCohost)** | `Python` `Ollama` `Tauri 2` `React` | Local AI co-host for streamers (Kira): listens to you, reads your live chat, answers out loud and remembers conversations. Viewer chat stays on your machine by default. Desktop app: [OpenCohost_UI](https://github.com/FranGuh/OpenCohost_UI). |
| **[Brick.draw](https://github.com/plynte-labs/brick-draw)** | `Tauri 2` `Rust` `React` `TypeScript` | Lightweight drawing app built to use as little RAM as possible, with optional AI image generation through a local server. |
| **[EngramView](https://github.com/FranGuh/EngramView)** | `Tauri` `React` `TypeScript` | Read-only desktop viewer for local Engram memory stores. |
| **Floppy** *(private)* | `Python` `CUDA` `DBSCAN` `SQLite` | GPU computer-vision pipeline for unsupervised face clustering at scale, with explicit VRAM management. |

---

### Tech I've shipped with

```
Web        : React, TypeScript, Next.js, Svelte, Tailwind
Backend    : Node.js, Express, Python, PostgreSQL, MongoDB, SQLite, Stripe, JWT
Desktop    : Tauri 2, Rust (Tokio, CPAL, ONNX Runtime, DirectML)
Local AI   : NVIDIA Parakeet, Whisper, Silero VAD, Ollama, Qwen-VL, Qwen Image 2.1, PiperTTS, convaiinnovations/laya, CUDA
Infra      : AWS (EC2, S3), Cloudflare, Vercel, Linux, Git
```

---

### 📬 Contact

- 🌐 [plynte.com](https://plynte.com) · [franguh.plynte.com](https://franguh.plynte.com)
- 💼 gitrafuh@gmail.com
- 💖 [Sponsor my open-source work](https://github.com/sponsors/FranGuh)
