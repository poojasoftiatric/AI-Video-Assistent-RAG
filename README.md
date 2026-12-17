# 🎬 AI Video Assistant (Meeting Intelligence)

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg?logo=python&logoColor=white)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.35%2B-FF4B4B.svg?logo=streamlit&logoColor=white)](https://streamlit.io)
[![LangChain](https://img.shields.io/badge/LangChain-LCEL-green.svg?logo=chainlink&logoColor=white)](https://python.langchain.com)
[![Mistral AI](https://img.shields.io/badge/Mistral_AI-mistral--small-red.svg)](https://mistral.ai)
[![Whisper](https://img.shields.io/badge/OpenAI-Whisper-white.svg?logo=openai&logoColor=black)](https://github.com/openai/whisper)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Store-orange.svg)](https://www.trychroma.com)

**AI Video Assistant** is an end-to-end meeting intelligence pipeline that converts video and audio recordings into actionable insights. Whether you paste a YouTube link or upload a local recording, the tool handles audio extraction, dual-engine speech-to-text transcription (supporting English and Hinglish), map-reduce summarization, structured extraction (action items, decisions, questions), and provides an interactive Retrieval-Augmented Generation (RAG) chatbot to query the meeting transcript.

---

## 🌟 Key Features

- **Multi-Source Audio Ingestion**:
  - Direct audio download from YouTube URLs via `yt-dlp`.
  - Local video/audio file conversion (`.mp4`, `.mkv`, `.m4a`, `.wav`, etc.) to standardized 16kHz mono WAV via `pydub` and `FFmpeg`.
  - Automatic audio chunking (10-minute segments) for stable and memory-efficient processing.
- **Dual-Engine Speech-to-Text**:
  - **Local Whisper (`openai-whisper`)**: Runs offline on your local machine for English audio with configurable model size (`tiny`, `base`, `small`, `medium`, `large`).
  - **Sarvam AI (`saaras:v2.5`)**: Cloud API integration specifically optimized for Hindi and mixed Hinglish audio, with automatic 25-second micro-chunking to stay within synchronous API boundaries.
- **LLM Orchestration with LangChain LCEL & Mistral AI**:
  - **Recursive Character Splitting & Map-Reduce Summarization**: Handles lengthy transcripts without hitting token limits.
  - **Automated Title Generation**: Generates concise, professional titles for your session.
  - **Structured Entity Extraction**:
    - ✅ **Action Items**: Task description, assigned owner, and deadline.
    - 🔑 **Key Decisions**: Crucial choices and agreements finalized during the discussion.
    - ❓ **Open Questions**: Unresolved topics and points requiring follow-up.
- **Retrieval-Augmented Generation (RAG) Chatbot**:
  - Embeds transcripts into a local `ChromaDB` vector store using HuggingFace's `all-MiniLM-L6-v2` embeddings.
  - Allows natural conversation with the meeting transcript using Mistral AI, with strict ground-truth constraints to eliminate hallucinations.
- **Modern Dark UI**:
  - Built with Streamlit featuring real-time pipeline status indicators, responsive cards, and an integrated chat interface.
  - CLI mode available for headless or scripted environments.

---

## 🏗️ Architecture & Pipeline

```mermaid
flowchart TD
    A[Input: YouTube URL or Local Audio/Video] --> B[Audio Processor: yt-dlp & FFmpeg]
    B --> C[Standardized 16kHz WAV & 10-Min Chunks]
    
    C -->|Language: English| D1[OpenAI Whisper - Local STT]
    C -->|Language: Hinglish| D2[Sarvam AI - Hindi/Hinglish STT]
    
    D1 --> E[Full Transcript Assembly]
    D2 --> E
    
    E --> F1[LangChain Map-Reduce Summarizer]
    E --> F2[Structured Extraction: Decisions, Actions, Questions]
    E --> F3[Chroma Vector Store + HuggingFace Embeddings]
    
    F1 --> G1[Meeting Summary & Title]
    F2 --> G2[Action Items & Decisions]
    F3 --> G3[Mistral RAG Chain - Chat Interface]
    
    G1 --> H[Streamlit Web UI / CLI Output]
    G2 --> H
    G3 --> H
```

---

## 📋 Prerequisites

Before running the project, make sure you have:

1. **Python 3.10 to 3.12** installed.
2. **FFmpeg installed and added to your system PATH**:
   - **Windows** (PowerShell):
     ```powershell
     winget install Gyan.FFmpeg
     ```
     *(Restart your terminal after installation to refresh the PATH).*
   - **macOS** (Homebrew):
     ```bash
     brew install ffmpeg
     ```
   - **Linux** (Debian/Ubuntu):
     ```bash
     sudo apt update && sudo apt install -y ffmpeg
     ```
3. **Mistral AI API Key**:
   - Required for LLM summarization, extraction, and RAG chat. Obtain a key at [console.mistral.ai](https://console.mistral.ai).
4. **Sarvam AI API Key** *(Optional)*:
   - Only required if you intend to transcribe Hindi or Hinglish audio. Obtain a key at [sarvam.ai](https://www.sarvam.ai).

---

## 🚀 Quickstart & Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/AI-Video-Assistent.git
cd AI-Video-Assistent
```

### 2. Set Up a Virtual Environment
- **Windows (PowerShell)**:
  ```powershell
  python -m venv venv
  .\venv\Scripts\Activate.ps1
  ```
  *(If script execution is disabled, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` first).*
- **macOS / Linux**:
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  ```

### 3. Install Dependencies
```bash
pip install -r Requirements.txt
```
*(PyTorch and HuggingFace sentence-transformers will be downloaded automatically).*

### 4. Configure Environment Variables
Create a `.env` file in the root of the project:
```ini
# Required: Mistral AI API key
MISTRAL_API_KEY=your_mistral_api_key_here

# Optional: Sarvam AI API key (for Hinglish/Hindi transcription)
SARVAM_API_KEY=your_sarvam_api_key_here

# Optional: Whisper model size: tiny, base, small (default), medium, large
WHISPER_MODEL=small

# Optional: Sarvam model name
SARVAM_STT_MODEL=saaras:v2.5
```

---

## 💻 Usage

### Option 1: Streamlit Web UI (Recommended)
Launch the web interface:
```bash
streamlit run app.py
```
The browser will open automatically at `http://localhost:8501`.
1. Enter a **YouTube URL** or paste the absolute path to a local media file.
2. Select your audio language (**English** or **Hinglish**).
3. Click **⚡ Analyse** to run the pipeline.
4. Review the generated Title, Summary, Action Items, Key Decisions, and Full Transcript.
5. Use the **Chat with your Meeting** panel to ask specific questions about the discussion.

### Option 2: Command Line (CLI)
Run the pipeline interactively from your terminal:
```bash
python main.py
```
Follow the interactive prompts to provide a media source and converse with the transcript.

### Option 3: Pipeline Smoke Test
To test the pipeline on a sample YouTube link:
```bash
python test.py
```

---

## 📁 Repository Structure

```text
AI-Video-Assistent/
├── app.py                     # Streamlit frontend with cyberpunk-dark theme and RAG chat
├── main.py                    # Interactive CLI runner for the end-to-end pipeline
├── test.py                    # Standalone script for testing individual pipeline steps
├── Requirements.txt           # Python package dependencies
├── .gitignore                 # Git ignore rules (.env, venvs, media files, caches)
├── core/                      # Core AI and processing modules
│   ├── transcriber.py         # Whisper (local) and Sarvam AI STT orchestration
│   ├── summarizer.py          # Map-Reduce transcript summarizer & title generator
│   ├── extractor.py           # Action items, key decisions, and questions extraction
│   ├── vector_store.py        # ChromaDB setup and HuggingFace embedding retriever
│   └── rag_engine.py          # LangChain LCEL RAG chain for meeting Q&A
└── utils/                     # Utility helpers
    └── audio_processor.py     # YouTube downloader (yt-dlp), audio converter & chunker
```

---

## 🛠️ Configuration Details

| Variable | Default | Description |
|---|---|---|
| `MISTRAL_API_KEY` | *None* | **Required**. Mistral API key for LLM calls (`mistral-small-latest`). |
| `SARVAM_API_KEY` | *None* | Optional. API key for Sarvam speech-to-text (Hinglish/Hindi). |
| `WHISPER_MODEL` | `small` | Size of the local OpenAI Whisper model (`tiny`, `base`, `small`, `medium`, `large`). |
| `SARVAM_STT_MODEL`| `saaras:v2.5` | Sarvam STT model version identifier. |

---

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome!
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m "Add some AmazingFeature"`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
