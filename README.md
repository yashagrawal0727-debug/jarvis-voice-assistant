# jarvis-voice-assistant
A simple Python-based voice assistant that listens for the wake word “Jarvis” and performs basic tasks like opening Google, YouTube, WhatsApp, and Facebook using voice commands. Built using SpeechRecognition, pyttsx3, and webbrowser.

# 🗣️ Jarvis – Python Voice Assistant

Jarvis is a simple Python-based voice assistant that listens for the wake word **“Jarvis”** and performs basic tasks such as opening websites through voice commands.  
It uses **SpeechRecognition**, **pyttsx3**, and the **webbrowser** module to interact with the user.

---

## 🚀 Features

- 🔊 **Wake word activation** — say **“Jarvis”** to start
- 🎤 **Listens to your voice commands**
- 🗣️ **Responds with speech** using `pyttsx3`
- 🌐 **Opens websites with voice**
  - “open google”
  - “open youtube”
  - “open whatsapp”
  - “open facebook”
- 🧠 Modular structure (easy to add more commands)

---

## 🛠️ Technologies Used

- **Python 3**
- `speech_recognition` — converts voice to text  
- `pyttsx3` — text-to-speech engine  
- `pyaudio` — microphone support  
- `webbrowser` — opens URLs  

---

## 📥 Installation

1. Clone the repository:

```
git clone https://github.com/your-username/jarvis-voice-assistant.git
```

2. Install required packages:

```
pip install -r requirements.txt
```

3. (Windows users) If PyAudio fails, install it manually:

Download the .whl file from here:  
https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio

Then install:

```
pip install PyAudio-<version>.whl
```

---

## ▶️ How to Run

Simply execute:

```
python jarvis.py
```

Then say **“Jarvis”** → wait for the response → speak your command.

---

## 📂 Project Structure

```
📦 jarvis-voice-assistant
 ┣ 📄 jarvis.py
 ┣ 📄 musiclibrary.py   (if used)
 ┣ 📄 requirements.txt
 ┣ 📄 README.md
 ┗ 📄 .gitignore
```

---

## 🧩 Future Improvements

- Add more voice commands  
- Add a GUI interface  
- Add chatbot responses  
- Integrate with APIs (weather, news, etc.)

---

## 📄 License

This project is licensed under the **MIT License**.  
You are free to use, modify, and distribute it.

---

## ⭐ Show Support

If you like this project, consider giving it a ⭐ on GitHub!

