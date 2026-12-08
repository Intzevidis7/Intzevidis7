# Hi, I'm Digi 👋

🎓 **Digital Systems University Student**  
💻 **Full-Stack & Backend Developer**  
🤖 **AI & Software Engineering Enthusiast**

I build real-world software projects focused on **AI, media processing, backend development, full-stack web applications, and Linux/Windows tooling**.

My projects range from production web applications to local AI-powered video, audio, and streaming safety tools.

---

## 🚀 Featured Projects

### 🛡️ Streamer Censoring Multitool (SCM)

**Local Windows & OBS pre-moderation suite for live streamers**

Streamer Censoring Multitool (SCM) is an experimental Windows desktop safety utility that evolved from **Bad Word Beep** into a multi-module streaming guard. It combines local Greek and English speech recognition, desktop/music audio monitoring, webcam vision detection, and a v1.1 **Screen / Game Guard** with OBS WebSocket automation to help protect live streams from accidental profanity, weapons, drugs/substances, and explicit exposure.

Built for local-first processing: speech, audio, webcam, and desktop screen frames are processed locally on the user's PC without requiring a cloud transcription account or intentionally uploading user media.

**Features:**
- Local Greek (`el`), English (`en`), and mixed (`both`) Vosk speech recognition with editable UTF-8 word lists (`bad_words_el.txt`, `bad_words_en.txt`, `bad_words_greeklish.txt`)
- Configurable safety delay, beep volume, optional muting of unanalyzed audio, and optional AI audio keyword detection (`keyword_v4`)
- **Screen / Game Guard (v1.1):** captures desktop monitor frames (`mss`) and detects guns/weapons, drugs/substances, and NSFW exposure (`NudeNet`) with persistence timers (`Alert after (s)`)
- **Webcam Vision Guard:** monitors OBS camera sources or local webcams for restricted items/smoke and exposure
- OBS WebSocket v5 integration (`obsws-python`) to auto-create/toggle `Blur` filters on target sources (such as `Webcam` and `Display Capture`) and mute audio sources
- Live safety score telemetry, 60-second profanity rate tracking, and local CSV session logs
- Packaged Windows installer (`SCM-Setup.exe`) and standalone build (`SCM.exe` + `SCM-Models.exe`)

**Technologies & concepts:**
- Python
- Tkinter desktop GUI
- Vosk & XLS-R speech/audio processing
- Ultralytics YOLOE & NudeNet
- OpenCV & `mss` screen capture
- SoundDevice & WASAPI loopback
- OBS Studio & OBS WebSocket (`obsws-python`)
- VB-CABLE audio routing
- PyInstaller & Inno Setup
- Windows application packaging & GitHub Releases

> This project is experimental and is not a guaranteed content-safety or ban-prevention filter. It can miss detections, trigger false beeps or blurs, or react late. Always test with a local OBS recording before streaming.

🌐 [SCM Website](https://scm.tsilisf1coffeeshop.org/)  
🔗 [View project](https://github.com/Intzevidis7/BadWordBEEP)

---

### 🎬 ClipForge

**AI-powered video clipping and captioning tool**

ClipForge is a local AI video-processing application designed to help automatically analyze video content, identify useful moments, generate captions, and produce clips.

The project has separate implementations for Windows and Linux.

**Technologies & concepts:**
- Python
- FFmpeg
- Whisper / speech-to-text
- Ollama / local LLMs
- AI-assisted video analysis
- Automatic caption generation
- Scene detection
- Video processing
- CLI tooling
- Caching and resumable processing
- Linux & Windows integration

**Repositories:**
- [ClipForge Windows](https://github.com/Intzevidis7/ClipForge-Windows)
- [ClipForge Linux](https://github.com/Intzevidis7/ClipForge-Linux)

---

### 🏎️ TsilisF1CoffeeShop

**Full-Stack Formula 1 Prediction Platform**

A production web application that I designed, developed, deployed, and maintain.

The platform allows users to make Formula 1 predictions and compete through leaderboards and user statistics.

**Features:**
- User registration and authentication
- Formula 1 race predictions
- Qualifying and race prediction systems
- Leaderboards
- User profiles and statistics
- Administrative dashboard
- Race result management
- Database-driven backend
- Production deployment

**Technologies:**
- PHP
- MySQL
- JavaScript
- HTML
- CSS
- Cloudflare
- cPanel

🌐 [Live Website](https://tsilisf1coffeeshop.org/)  
🔗 [Project repository](https://github.com/Intzevidis7/tsilisf1coffeeshop)

> The production source code is private. The repository is used as a public portfolio showcase.

---

### 📝 Greek-English AutoSubs

**Automated Greek ↔ English subtitle generation**

A Python-based media-processing project focused on automatically generating subtitles for Greek and English audio/video content.

**Focus:**
- Python
- Speech-to-text
- Subtitle generation
- Audio/video processing
- Greek and English language processing
- Media automation

🔗 [View project](https://github.com/Intzevidis7/greek-english-autosubs)

---

## 🛠️ Technologies

### Programming languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

### AI and machine learning

- AI API integration
- Local LLMs
- Ollama
- Speech recognition
- Vosk & Whisper
- Computer vision (Ultralytics YOLOE, NudeNet)
- AI-powered automation
- Natural-language processing
- Automated content analysis

### Backend and web

- PHP & MySQL
- REST APIs
- Authentication systems
- Database design
- CRUD applications
- MVC-style application architecture
- JavaScript
- HTML/CSS

### Media and systems

- FFmpeg & OpenCV
- Screen capture (`mss`)
- Audio & video processing
- Subtitle generation
- OBS Studio & OBS WebSocket
- VB-CABLE audio routing
- Windows desktop applications
- Linux & Windows
- Shell scripting

### Tools and infrastructure

- Git & GitHub
- PyInstaller & Inno Setup
- Docker
- Cloudflare
- cPanel
- AWS
- Microsoft Azure

---

## 🎓 Education

**University of Thessaly**  
Digital Systems

Currently focused on software development, computing systems, AI, and modern digital technologies.

---

## 💡 What I Like Building

I'm particularly interested in projects that combine software engineering with practical applications of AI.

Areas I'm interested in include:

- 🤖 Artificial Intelligence & Computer Vision
- 💻 Backend Engineering
- 🌐 Full-Stack Development
- 🎬 AI and Media Processing
- 🎙️ Speech and Audio Processing
- ☁️ Cloud Computing
- 🐧 Linux and Systems
- ⚙️ Software Automation
- 🔌 APIs and Integrations

---

## 📈 Currently Learning

- ☁️ AWS
- ☁️ Microsoft Azure
- 🐳 Docker
- 🤖 AI/LLM application development
- ⚙️ Backend and cloud architecture

---

## 📂 GitHub

You can find my projects and experiments here:

**GitHub:** [@Intzevidis7](https://github.com/Intzevidis7)

I'm continuously working on new projects and improving existing ones.

---

## 📫 Contact

Feel free to explore my repositories and projects.

I'm interested in opportunities related to:

**Software Development · Backend Engineering · AI · Full-Stack Development · Cloud Technologies**
