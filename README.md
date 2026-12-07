
# 🎵 Synesthesia AI — Music Analysis Studio

> Listen deeper. Discover the patterns behind every sound.

Synesthesia AI is a browser-based music analysis dashboard that transforms uploaded audio into interactive visual insights using digital signal processing and the Web Audio API.

It provides real-time waveform visualizations, frequency spectrum analysis, energy monitoring, beat detection, and estimated musical characteristics through an interactive dashboard.

## ✨ Features

### 🎧 Audio Playback
- Upload and play local audio files.
- Play, pause, resume and stop controls.
- Real-time playback progress tracking.
- Audio duration detection.

### 📊 Music Analysis
- **BPM Estimation:** Estimates tempo using audio energy autocorrelation.
- **Musical Key Detection:** Estimates the musical key using chroma-based spectral analysis.
- **Song Structure Estimation:** Divides tracks into estimated sections such as Intro, Verse, Chorus, Bridge and Outro.
- **Energy Analysis:** Tracks changes in audio intensity.

### 🌊 Real-Time Visualizations
- Live audio waveform.
- Frequency spectrum visualization.
- Beat activity indicator.
- Energy flow graph.
- Musical character visualization.

### 🎨 Interactive Dashboard
- Dark, modern music intelligence interface.
- Responsive layout.
- Live playback status.
- Animated audio visualizations.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Dashboard structure |
| CSS3 | Responsive UI and styling |
| JavaScript | Audio processing and interactions |
| Web Audio API | Real-time audio analysis |
| Canvas API | Waveform and spectrum visualizations |
| FFT-based spectral analysis | Frequency analysis |
| Signal Processing | BPM and musical key estimation |

## 🧠 How It Works

1. **Upload Audio:** Select a local audio file.
2. **Decode Signal:** The Web Audio API decodes the audio into digital samples.
3. **Analyze Audio:** JavaScript processes the samples to estimate BPM, musical key and energy distribution.
4. **Visualize:** Canvas renders waveform and frequency information.
5. **Live Monitoring:** During playback, the analyser continuously updates the visualizations.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Synesthesia-AI.git
```

### 2. Navigate to the project

```bash
cd Synesthesia-AI
```

### 3. Run the application

Using Python:

```bash
python -m http.server 8000
```

### 4. Open in your browser

```text
http://localhost:8000
```

Upload an audio file and explore its visual and analytical features.

## 📁 Project Structure

```text
Synesthesia-AI/
│
├── index.html
└── README.md
```

## 🔬 Technical Notes

- BPM and musical key are algorithmic estimates, not guaranteed ground truth.
- Song sections are heuristic estimates based on audio energy.
- Beat detection uses changes in signal energy.
- Live visualizations use actual audio playback data.
- The current AI sound recognition interface is a placeholder. A pretrained YAMNet model has not yet been integrated.

## 🔮 Future Enhancements

- Integrate a pretrained audio classification model such as YAMNet.
- Implement hand gesture-controlled music synthesis using computer vision.
- Generate MIDI sequences from detected musical patterns.
- Add emotion and mood classification using audio ML models.
- Enable real-time instrument and genre recognition.
- Add downloadable analysis reports.

## 👩‍💻 Author

**Poorana Harini R**

B.Tech — Artificial Intelligence and Data Science

---

⭐ If you find this project interesting, consider giving the repository a star!
