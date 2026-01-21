# 🌐 Speech-to-Speech Translator

A Jupyter Notebook application that translates spoken language in real-time using speech recognition, text translation, and text-to-speech synthesis.

## 🎯 Features

- **Voice Input**: Record speech directly in the notebook using your microphone
- **5 Languages Supported**: English, Spanish, French, German, Hindi
- **Real-time Translation**: Instant translation using Google Translate API
- **Audio Output**: Hear the translated text spoken in the target language
- **Interactive UI**: User-friendly interface with dropdown menus and buttons

## 📋 Requirements

### System Requirements
- Python 3.8 or higher
- Working microphone
- Active internet connection
- Jupyter Notebook or JupyterLab

### Platform-Specific Requirements

#### Windows
```bash
# PyAudio requires Microsoft Visual C++ Build Tools
# Download from: https://visualstudio.microsoft.com/visual-cpp-build-tools/
pip install pipwin
pipwin install pyaudio
```

#### macOS
```bash
# Install PortAudio first
brew install portaudio
pip install pyaudio
```

#### Linux (Ubuntu/Debian)
```bash
# Install system dependencies
sudo apt-get update
sudo apt-get install -y python3-pyaudio portaudio19-dev
```

## 🚀 Installation

### Step 1: Clone or Download the Project
```bash
# Create project directory
mkdir speech_translator
cd speech_translator
```

### Step 2: Create Virtual Environment (Recommended)
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook
```bash
jupyter notebook speech_to_speech_translator.ipynb
```

## 📖 Usage Guide

### Quick Start
1. Open the notebook in Jupyter
2. Run all cells from top to bottom (Cell → Run All)
3. Scroll to **Task 9** to find the interactive UI
4. Select your input language (the language you will speak)
5. Select your output language (the language for translation)
6. Click **"🎤 Record Speech"**
7. Speak clearly into your microphone
8. Wait for the translation and audio playback

### Supported Languages

| Language | Code | Input | Output |
|----------|------|-------|--------|
| English  | en   | ✅    | ✅     |
| Spanish  | es   | ✅    | ✅     |
| French   | fr   | ✅    | ✅     |
| German   | de   | ✅    | ✅     |
| Hindi    | hi   | ✅    | ✅     |

### Test Cases

Try these example translations:
- **English → Spanish**: "Hello, how are you?" → "Hola, ¿cómo estás?"
- **English → French**: "Good morning" → "Bonjour"
- **Spanish → English**: "Gracias" → "Thank you"
- **German → French**: "Guten Tag" → "Bonne journée"

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    User Interface (ipywidgets)              │
│  ┌─────────────┐  ┌─────────────┐  ┌───────────────────┐   │
│  │ Input Lang  │  │ Output Lang │  │   Record Button   │   │
│  │  Dropdown   │  │  Dropdown   │  │                   │   │
│  └─────────────┘  └─────────────┘  └───────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              Speech Recognition (SpeechRecognition)         │
│  • Captures audio from microphone                           │
│  • Converts speech to text using Google Speech API          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              Translation (googletrans)                      │
│  • Translates text from source to target language           │
│  • Uses Google Translate API                                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              Text-to-Speech (gTTS)                          │
│  • Converts translated text to audio                        │
│  • Plays audio in notebook                                  │
└─────────────────────────────────────────────────────────────┘
```

## 📁 Project Structure

```
speech_translator/
├── speech_to_speech_translator.ipynb   # Main notebook application
├── requirements.txt                     # Python dependencies
├── README.md                           # This file
└── output_*.mp3                        # Generated audio files (temporary)
```

## 🔧 Troubleshooting

### Microphone Not Detected
```python
# Run this in a notebook cell to check microphones:
import speech_recognition as sr
print(sr.Microphone.list_microphone_names())
```

**Solutions:**
- Ensure microphone is connected and enabled
- Grant microphone permissions to your browser
- Check system sound settings
- Try a different microphone

### "Could not understand audio"
- Speak more clearly and loudly
- Reduce background noise
- Move closer to the microphone
- Check if the correct input language is selected

### Translation Errors
- Check internet connection
- The googletrans library may need updating:
  ```bash
  pip install --upgrade googletrans==4.0.0-rc1
  ```

### PyAudio Installation Issues
- **Windows**: Use `pipwin install pyaudio`
- **macOS**: Install PortAudio first: `brew install portaudio`
- **Linux**: Install system packages: `sudo apt-get install python3-pyaudio`

### Widget Display Issues
```bash
# Enable widgets in Jupyter
jupyter nbextension enable --py widgetsnbextension
```

## ⚠️ Limitations

1. **Internet Required**: All APIs need active internet connection
2. **API Rate Limits**: Google services may limit requests
3. **Language Support**: Currently limited to 5 languages
4. **Audio Quality**: Recognition accuracy depends on microphone quality
5. **No Offline Mode**: Cannot work without internet

## 🚀 Potential Improvements

- [ ] Add more languages (Chinese, Japanese, Arabic, etc.)
- [ ] Implement offline speech recognition (Vosk, Whisper)
- [ ] Add audio file upload support
- [ ] Save translation history
- [ ] Multiple TTS voice options
- [ ] Continuous listening mode
- [ ] Mobile-friendly interface

## 📚 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| SpeechRecognition | 3.10.4 | Voice capture and recognition |
| googletrans | 4.0.0-rc1 | Text translation |
| gTTS | 2.5.1 | Text-to-speech synthesis |
| PyAudio | 0.2.14 | Audio input/output |
| pydub | 0.25.1 | Audio processing |
| ipywidgets | 8.1.2 | Interactive UI widgets |
| IPython | 8.0+ | Notebook display utilities |

## 📄 License

MIT License - Feel free to use and modify!

## 🙏 Acknowledgments

- Google Speech Recognition API
- Google Translate API
- Google Text-to-Speech (gTTS)
- Jupyter Project
