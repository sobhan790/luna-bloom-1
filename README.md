# Luna (Version Bloom 1 — Zero Two Edition)

A Windows desktop AI companion featuring **real-time English & Bengali voice conversation**, **webcam motion & object detection**, **animated visual avatar**, and **human-in-the-loop permission controls** for safe local device automation.

## Key Features

- **Real-Time Voice Conversation (English & Bengali)**
  - Native Windows microphone recording (44.1kHz / 48kHz) automatically resampled to 16kHz for `faster-whisper` (`tiny.en` by default) to prevent silence and sample-rate errors.
  - Neural text-to-speech powered by `edge-tts` and `pygame` playback.
  - Real-time visual VU audio meter and configurable microphone device selector.
  - Designed for warm, natural bilingual dialogue in **English** and **Bengali (বাংলা)** (see `prompts/luna_bloom_1_ai_studio_prompt.json`).

- **Webcam Motion & Object Detection**
  - OpenCV-based background motion monitor with configurable threshold area and cooldown (`vision.py`).
  - On-demand `Look` snapshot capture and multimodal object inspection.

- **Human-in-the-Loop Permission Controls (`gatekeeper.py`)**
  - Every device automation tool call (`open_application`, `open_url`, `take_screenshot`, `get_system_status`, `web_search`, file read/write, and command execution) passes through `ApprovalGatekeeper`.
  - Risk-tiered classification (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`) with explicit approval prompts, audit logging, and hard-blocked destructive command patterns.

- **Animated Desktop GUI (`gui.py`)**
  - Built with `customtkinter` and Pillow, featuring an embedded Zero Two aesthetic avatar (`zero_two_avatar.png`), emotion/gesture tagging, live chat history, and inline authorization cards.

## Project Structure

```text
luna-bloom-1/
├── main.py                              # Application entry point
├── gui.py                               # Desktop GUI, avatar animation & VU meter
├── brain.py                             # Persona prompt, streaming & tool-call router
├── voice.py                             # Faster-Whisper STT + Edge-TTS playback
├── vision.py                            # OpenCV webcam capture & motion monitoring
├── tools.py                             # Local desktop & web automation tools
├── gatekeeper.py                        # Human-in-the-loop risk tiering & audit log
├── config.py                            # Dataclass configuration & local settings
├── requirements.txt                     # Python dependencies
├── install_windows.bat                  # Automated Windows venv & Ollama setup
├── start_luna.bat                       # One-click Windows launcher
├── .env.example                         # Environment variable template (no real keys)
├── .gitignore                           # Excludes secrets, venv, captures & temp audio
├── zero_two_avatar.png                  # Built-in avatar image
├── luna_icon.ico                        # Windows app icon
└── prompts/
    ├── luna_advanced_prompt.md          # System directive & gesture/emotion tags
    └── luna_bloom_1_ai_studio_prompt.json # Bilingual English/Bengali AI Studio config
```

## Getting Started (Windows)

### Prerequisites
- Windows 10 or 11
- **Python 3.10 or 3.11** (with *"Add Python to PATH"* checked during installation)
- Optional: [Ollama](https://ollama.com/download/windows) for offline local LLM reasoning (`ollama pull llama3.2`)

### Quick Setup
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Copy `.env.example` to `.env` and add your preferred LLM provider API key (never commit `.env`):
   ```powershell
   copy .env.example .env
   ```
3. Run the automated installer:
   ```bat
   install_windows.bat
   ```
4. Launch Luna:
   ```bat
   start_luna.bat
   ```

> **Note:** `brain.py` imports `cloud_llm.stream_chat_completion`. Provide your own `cloud_llm.py` adapter implementing `stream_chat_completion(messages)` for your chosen provider (Groq, Gemini, OpenAI, Anthropic, or local Ollama).

## Security & Privacy
- No API keys, credentials, or personal data are committed to this repository.
- Local runtime settings (`luna_settings.json`), `.env`, webcam captures (`captures/`), screenshots (`screenshots/`), and temporary audio recordings (`temp_input.wav`) are excluded via `.gitignore`.
- Destructive shell commands are hard-blocked by `ApprovalGatekeeper` prior to prompting.

## License
Choose and add an open-source license (for example, MIT License) before publishing.
