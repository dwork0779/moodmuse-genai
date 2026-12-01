# 🎭 MoodMuse

### Turn your emotions into stories, words and music.

*A mood-driven Generative AI app built with Streamlit and Google Gemini.*

## ✨ What is MoodMuse?

MoodMuse is a creative web app that listens to how you feel and writes for you. Pick a mood, choose what you want to create, and the AI generates an original **story**, a heartfelt **message**, or **song lyrics** in your own language. You can then listen to it as spoken narration or pair it with music that matches the mood.

The whole page changes colour to follow your emotion, so the app feels as if it is feeling along with you.

## 🌟 Features

| Feature | Description |
|---|---|
| 🎭 **6 emotion cards** | Happy, Sad, Angry, Relaxed, Fearful and Mixed. Each has its own image, accent colour and writing tone |
| 🌈 **Mixed mood** | For bittersweet, layered feelings that blend together |
| 📖 **Story generator** | Original stories with a beginning, middle and end (100 to 500 words) |
| 💌 **Text generator** | Short, meaningful messages (30 to 200 words) |
| 🎵 **Song lyrics** | Title, verses, chorus, musical style, instruments and tempo |
| 🌐 **4 languages** | English, हिन्दी (Hindi), ಕನ್ನಡ (Kannada) and తెలుగు (Telugu) |
| 🔊 **Voice narration** | Text-to-speech in the selected language using gTTS, with MP3 download |
| 🎧 **Music player** | A default track per emotion, or upload your own MP3/WAV |
| ⬇️ **Downloads** | Save the generated content as a `.txt` file |
| 🔁 **Smart model fallback** | If one Gemini model is busy or unavailable, the app tries the next one automatically |
| 🎨 **Dynamic theme** | A dark, polished interface whose accent colour follows your mood |

---

## 🧠 How it works

```
Pick a mood  ➜  Choose Story / Text / Music  ➜  Select language  ➜  Generate
                                                                      │
        ┌─────────────────────────────────────────────────────────────┘
        ▼
  Prompt built from emotion + topic + length + language
        ▼
  Gemini generates the content (with retry and model fallback)
        ▼
  Read it  •  Listen to narration  •  Play mood music  •  Download
```

1. **Emotion selection**: your chosen mood sets the writing style, the page accent and the default music.
2. **Prompt building**: the app combines emotion, content type, topic, length and language into one clear instruction for the AI.
3. **Resilient generation**: it tries your configured model first, then known fallbacks, then any other text model the API offers. Temporary server errors are retried automatically.
4. **Media**: narration is generated with gTTS in the matching language, and music comes from the `music/` folder or your upload.

---

## 🛠️ Tech stack

- **Python** as the core language
- **Streamlit** for the web interface
- **Google Gemini** (`google-genai`) for content generation
- **gTTS** for multilingual text-to-speech
- **Pillow** for image handling and cropping
- **python-dotenv** for loading the API key securely

---

## 📁 Project structure

```
moodmuse/
├── app.py                  # Main Streamlit application
├── requirements.txt        # Python dependencies
├── .env                    # Your API key (not uploaded to GitHub)
├── .gitignore
├── README.md
├── assets/
│   ├── moodmuse_bg.jpeg    # Hero banner background
│   └── emotions/
│       ├── happy.jpeg
│       ├── sad.jpeg
│       ├── angry.jpeg
│       ├── relaxed.jpeg
│       ├── fearful.jpeg
│       └── mixed.jpeg
└── music/
    ├── happy.mp3
    ├── sad.mp3
    ├── angry.mp3
    ├── relaxed.mp3
    ├── fearful.mp3
    └── mixed.mp3
```

> Missing images fall back to an emoji tile, and missing music files simply prompt you to upload your own track. The app runs either way.

---

## 🚀 Getting started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/moodmuse.git
cd moodmuse
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add your Gemini API key

Get a free key from [Google AI Studio](https://aistudio.google.com/apikey), then create a file named `.env` in the project folder:

```env
GEMINI_API_KEY=your_api_key_here
GEMINI_MODEL=gemini-2.5-flash
```

`GEMINI_MODEL` is optional. If you leave it out, `gemini-2.5-flash` is used.

### 5. Run the app

```bash
streamlit run app.py
```

Open the link shown in the terminal, usually `http://localhost:8501`.

---

## 🎮 How to use

1. Click an **emotion card** that matches your mood.
2. Choose **Story**, **Text** or **Music**.
3. Optionally type a **topic**, such as friendship, exams or nature.
4. Select your **language**.
5. Adjust the **length** with the slider (for stories and text).
6. Click **✨ Generate with AI**.
7. Read your result, click **🔊 Generate narration** to hear it, or download it.

---

## ⚙️ Configuration

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | ✅ Yes | Your Google Gemini API key |
| `GEMINI_MODEL` | ❌ No | Preferred model. Defaults to `gemini-2.5-flash` |

---

## 📝 Notes

- Word counts are approximate, especially in Hindi, Kannada and Telugu.
- Narration quality depends on gTTS, which needs an internet connection.
- Never commit your `.env` file. If a key is ever exposed, regenerate it in Google AI Studio.
- The AI generates fresh content every time, so results differ on each click.

---

## 🔮 Future ideas

- More languages and emotions
- AI-generated cover art for each story
- Saving a history of generated content
- Choice of narration voices and speed
- Sharing stories as image cards

---

Made with 💜 using Python, Streamlit and Gemini

**MoodMuse | Generative AI**
