# 🗣️Offline-Voice-Assistant-using-Vosk
This project is an offline voice assistant built using the Vosk speech recognition toolkit.
It allows users to interact with their system using voice commands without internet dependency.
The assistant can recognize speech, process commands, and respond intelligently — making it useful for automation, accessibility, and hands-free interactions.

---

# 🚀 Features
- Offline Speech Recognition (works without internet)
- Fast & Lightweight (low resource usage compared to cloud APIs)
- System Commands Execution (open apps, search files, etc.)
- Voice Responses for an interactive experience
- Multilingual Support (depends on Vosk models)

--- 

# 🛠️ Tech Stack
- Python 🐍
- Vosk API for offline speech recognition
- PyAudio / SoundDevice for capturing microphone input
- Text-to-Speech (TTS) libraries for responses

---

# 📦 Installation
- Clone the repository
- git clone https://github.com/RohiniManjunath07/Offline-Voice-Assistant.git
- cd Offline-Voice-Assistant

---

# Install dependencies
- pip install vosk sounddevice pyttsx3
- Download Vosk model
- Visit: Vosk Models
- Choose a language model (e.g., vosk-model-small-en-us-0.15)
- Extract it into the project folder

--

# Run the assistant
- python voice_assistant.py

---

# 🎮 Usage
- Start the program
- Speak into your microphone 🎤
- The assistant will recognize your command and respond accordingly
- Example commands:
- "Who are you?"
- "What time is it?"
- "Tell me a joke"
