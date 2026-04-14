# 🎥 AI YouTube Video Analyzer(https://kvivekkumar734-ai-youtube-video-analyzer-ui-o8qiuk.streamlit.app/)

An **Agentic AI** powered YouTube video analysis tool built with **Streamlit**, **Agno Framework**, and **OpenAI GPT-4.2**. Just paste a YouTube video link and let the AI Agent autonomously analyze the video — generating timestamps, summaries, and key insights.

---

## 🤖 What is Agentic AI?

Unlike traditional AI that just responds to prompts, this app uses an **AI Agent** that:
- 🧠 **Thinks and plans** on its own
- 🔧 **Uses tools** (YouTube Tools) to fetch real video data
- 📋 **Takes actions** autonomously to deliver structured analysis
- 🔄 **Multi-step reasoning** to produce comprehensive reports


---

## Features

- 📋 Automatic video summary
- ⏱️ Precise timestamp generation
- 🎓 Content type detection (tutorial, review, lecture, etc.)
- 📝 Key learning points extraction
- 🤖 Powered by OpenAI GPT-4o

---

## Tech Stack

- [Streamlit](https://streamlit.io/) — UI
- [Agno](https://github.com/agno-agi/agno) — AI Agent framework
- [OpenAI GPT-5o](https://platform.openai.com/) — Language model
- [YouTube Tools](https://github.com/agno-agi/agno) — Video data extraction

---

# Setup & Installation

# 1. Clone the repository
```bash
git clone https://github.com/kvivekkumar734/AI-Youtube-Video-Analyzer.git
cd AI-Youtube-Video-Analyzer
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up environment variables

Create a `.env` file in the root directory:
```env
OPENAI_API_KEY=your-openai-api-key-here
```

Get your API key from [platform.openai.com](https://platform.openai.com)

### 4. Run the app
```bash
streamlit run ui.py
```

---

## Usage

1. Open the app in your browser at `http://localhost:8501`
2. Paste a YouTube video URL in the input box
3. Click **"Analyze Video"**
4. Wait for the AI to generate the analysis report

---

## Deployment (Streamlit Cloud)

1. Push your code to GitHub
2. Go to [streamlit.io/cloud](https://streamlit.io/cloud) and connect your repo
3. In **Settings → Secrets**, add:
```toml
OPENAI_API_KEY = "your-openai-api-key-here"
```
4. Deploy! 🚀

---

## Project Structure

```
AI-Youtube-Video-Analyzer/
├── main.py          # AI Agent logic
├── ui.py            # Streamlit frontend
├── requirements.txt # Python dependencies
├── .env             # API keys (not pushed to GitHub)
├── .gitignore       # Ignored files
└── README.md        # Project documentation
```

---

# Important Notes

- Never share or commit your `OPENAI_API_KEY`
- Set a **usage limit** on OpenAI to avoid unexpected charges
- The `.env` file is already in `.gitignore` for safety

---

## Author

**Vivek Kumar**z  
GitHub: [@kvivekkumar734](https://github.com/kvivekkumar734)
