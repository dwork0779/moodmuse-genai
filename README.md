# 🎭 MoodMuse

### Turn your emotions into stories, words and music.

*An emotion-driven Generative AI application built with Python, Streamlit and Google Gemini.*

## ✨ What is MoodMuse?

MoodMuse is an AI-powered creative application that transforms users' selected emotions into personalized stories, meaningful text messages and song lyrics. Users can choose an emotion, select a content type, enter an optional topic and generate creative content in their preferred language.

The application also provides text-to-speech narration, allowing users to listen to generated stories, messages and song lyrics. A mood-based music player lets users enjoy matching background music or upload their own audio tracks.

MoodMuse combines Generative AI, multilingual content generation and audio narration in an interactive interface.

## 🌟 Features

| Feature | Description |
|---|---|
| 🎭 **6 emotion cards** | Happy, Sad, Angry, Relaxed, Fearful and Mixed |
| 🌈 **Mixed mood** | Generates content for blended and complex emotions |
| 📖 **Story generator** | Creates original stories based on the selected emotion and topic |
| 💌 **Text generator** | Generates personalized messages and meaningful text |
| 🎵 **Music lyrics generator** | Creates song lyrics with titles, verses, choruses and musical descriptions |
| 🌐 **Multilingual support** | Supports languages available through the installed gTTS language library |
| 🔊 **Voice narration** | Converts generated stories, text and song lyrics into spoken audio using gTTS |
| 🎧 **Music player** | Plays mood-based music tracks or user-uploaded MP3/WAV files |
| ⬇️ **Downloads** | Download generated content and audio narration |
| 🔄 **Gemini model fallback** | Attempts alternative Gemini models when the preferred model is unavailable |
| 🎨 **Dynamic theme** | Emotion-based interface colours and visual styling |

## 🧠 How it works

1. **Emotion selection:** The user selects one of six emotions.
2. **Content selection:** The user chooses Story, Text or Music.
3. **Language selection:** The user selects the language for content generation.
4. **Prompt generation:** The application builds a prompt using the selected emotion, content type, topic and other inputs.
5. **AI content generation:** Google Gemini generates the requested content.
6. **Audio generation:** gTTS converts the generated text into spoken narration.
7. **Music playback:** Users can listen to mood-based music or upload their own tracks.
8. **Download:** Generated content and narration can be downloaded.

## 🛠️ Tech Stack

- **Python** – Core programming language
- **Streamlit** – Interactive web application framework
- **Google Gemini API** – AI-powered content generation
- **google-genai** – Gemini API integration
- **gTTS** – Text-to-speech conversion
- **Pillow** – Image processing
- **python-dotenv** – Environment variable management

## 📁 Project Structure

```text
moodmuse-genai/
│
├── moodmuse.py
├── requirements.txt
├── .env
├── .gitignore
├── README.md
│
├── assets/
│   ├── moodmuse_bg.jpeg
│   └── emotions/
│       ├── happy.jpeg
│       ├── sad.jpeg
│       ├── angry.jpeg
│       ├── relaxed.jpeg
│       ├── fearful.jpeg
│       └── mixed.jpeg
│
└── music/
    ├── happy.mp3
    ├── sad.mp3
    ├── angry.mp3
    ├── relaxed.mp3
    ├── fearful.mp3
    └── mixed.mp3
```

*Note: Adjust the project structure above if your actual repository contains different folders or filenames.*

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/dwork0779/moodmuse-genai.git
cd moodmuse-genai
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Gemini API key

Obtain an API key from [Google AI Studio](https://aistudio.google.com/apikey).

Create a `.env` file in the project directory:

```env
GEMINI_API_KEY=your_api_key_here
GEMINI_MODEL=gemini-2.5-flash
```

The preferred Gemini model can be configured using `GEMINI_MODEL`.

### 5. Run the application

```bash
streamlit run moodmuse.py
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:8501
```

## 🎮 How to Use

1. Select an emotion from the available emotion cards.
2. Choose Story, Text or Music.
3. Enter an optional topic.
4. Select your preferred language.
5. Adjust the content length where applicable.
6. Click **Generate with AI**.
7. View your generated content.
8. Generate spoken narration and listen to the audio.
9. Play mood-based music or upload your own audio.
10. Download the generated content or narration.

## ⚙️ Configuration

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Google Gemini API key |
| `GEMINI_MODEL` | No | Preferred Gemini model; defaults to the configured application fallback |

## 📝 Notes

- The application requires an internet connection for Gemini API requests and gTTS narration.
- Available narration languages depend on the installed gTTS library version.
- Text-to-speech produces spoken narration, not sung vocals.
- Generated content may vary between requests.
- Keep your `.env` file private and never upload API keys to GitHub.
- If an API key is accidentally exposed, regenerate it through Google AI Studio.

## 🔮 Future Enhancements

- Additional emotions and language options.
- AI-generated cover images for stories.
- History of previously generated content.
- Custom narration voices and speaking speeds.
- Sharing generated stories as image cards.

---

Made with 💜 using Python, Streamlit and Google Gemini.

**MoodMuse | Generative AI**
