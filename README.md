# 🎵 Spotify Clone

A front-end clone of Spotify built with pure **HTML, CSS, and JavaScript** — replicating the look, feel, and core music playback functionality of the real Spotify web app.

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Sections & Content](#sections--content)
- [Getting Started](#getting-started)
- [Screenshots](#screenshots)
- [Contact](#contact)

---

## 📖 About the Project

This is a **Spotify UI Clone** that mirrors the core design and functionality of Spotify's web player. It features a sidebar navigation, music playlist cards, an artist section, Bollywood songs, featured charts, and a fully functional music player popup — all built without any frameworks, using only vanilla web technologies.

---

## ✨ Features

- 🎨 **Spotify-inspired UI** — Dark themed layout closely matching Spotify's design language
- 🎵 **Playable Songs** — Click any song card to open a music player popup with audio playback
- ⏯️ **Music Player Controls** — Play/Pause, Next, Previous, seek slider, and volume control
- 🎤 **Popular Singles Section** — Curated Hip-Hop/Rap tracks with real Spotify album art
- 🎙️ **Artists Section** — Browse popular artists with links to their real Spotify profiles
- 🎬 **Bollywood Section** — Classic and popular Bollywood tracks included
- 📊 **Featured Charts** — Direct links to real Spotify global and regional charts
- 📚 **Sidebar Navigation** — Home, Search, Your Library, Create Playlist, Browse Podcasts
- 🌐 **Responsive Layout** — Sidebar + main content split layout

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Page structure and layout |
| CSS3 | Styling, dark theme, card layouts |
| JavaScript | Music player logic, audio controls, popup |
| Font Awesome 6 | Icons throughout the UI |

---

## 📁 Project Structure

```
Spotify_Clone/
│
├── index.html        # Main HTML file — all sections and music player popup
├── style.css         # All styling including sidebar, cards, and player
├── script.js         # JavaScript for audio playback and player controls
│
├── audio/            # Local audio files for playable tracks
│   ├── Not Like Us.mp3
│   ├── Tailor Swif.mp3
│   ├── Everyday Hustle.mp3
│   ├── FE!N.mp3
│   ├── XO Tour Llif3.mp3
│   ├── Fevicol Se.mp3
│   ├── Munni Badnaam.mp3
│   ├── Chikni Chameli.mp3
│   ├── Senorita.mp3
│   └── Garmi.mp3
│
└── images/
    └── logo-new.png  # Spotify logo used in sidebar
```

---

## 🗂️ Sections & Content

### 🎵 Popular Singles
Local audio playback enabled for these tracks:

| Song | Artist |
|---|---|
| Not Like Us | Kendrick Lamar |
| Tailor Swif | A$AP Rocky |
| Everyday Hustle | Future, Metro Boomin, Rick Ross |
| FE!N | Travis Scott, Playboi Carti |
| XO Tour Llif3 | Lil Uzi Vert |

### 🎤 Artists
Browse and click through to real Spotify artist pages:
Travis Scott, The Weeknd, Eminem, Rihanna, Sexyy Redd

### 🎬 Bollywood
| Song | Artist |
|---|---|
| Fevicol Se | Mamta Sharma & Wajid |
| Munni Badnaam | Mamta Sharma & Aishwarya Nigam |
| Chikni Chameli | Shreya Ghoshal & Ajay-Atul |
| Senorita | Farhan Akhtar, Hrithik Roshan, Abhay Deol |
| Garmi | Badshah & Neha Kakkar |

### 📊 Featured Charts
Live links to real Spotify charts — Global Weekly, USA Weekly, Top 50 Global, Top 50 USA, and Viral Daily.

---

## 🚀 Getting Started

### Prerequisites

No installations or dependencies needed. Just a modern web browser.

### Run Locally

1. **Clone the repository**

   ```bash
   git clone https://github.com/shreyasprakash21-rgb/Spotify_Clone.git
   cd Spotify_Clone
   ```

2. **Open in browser**

   Simply open `index.html` directly in your browser:

   ```bash
   open index.html
   ```

   Or use a local dev server for best audio support:

   ```bash
   npx serve .
   # or
   python -m http.server 8000
   ```

   Then visit `http://localhost:8000`

> **Note:** Audio files must be present in the `/audio` folder for playback to work. Make sure all `.mp3` files are included when cloning or downloading.

---

## 📸 Screenshots

> Add screenshots of your project here after deployment.

| Home Page | Music Player |
|---|---|
| *(screenshot)* | *(screenshot)* |

---

## 📬 Contact

Built by [shreyasprakash21-rgb](https://github.com/shreyasprakash21-rgb)  
For feedback or queries, feel free to open an issue on the [repository](https://github.com/shreyasprakash21-rgb/Spotify_Clone/issues).
