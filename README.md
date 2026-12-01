# Solat Medic AR 🩺🕌

An interactive, hand-gesture-controlled educational game that teaches how to perform prayer (*solat*) when sick, based on the Malaysian **KSSM Pendidikan Islam Tingkatan 2 (Form 2 Islamic Education), Unit 3: Solat Ketika Sakit**.

> ## 🌐 Language notice
> **The game itself is written entirely in Malay (Bahasa Melayu).** All questions, answer options, explanations, menus and buttons are in Malay, because it is designed for Malaysian secondary school students. This README is in English to help developers and teachers understand and deploy the project.

---

## About

Players act as a "Solat Doctor" and help six patients, each with a different condition that affects how they can pray. For each patient the player answers scenario-based questions by **dragging an answer card into a drop zone**. Cards can be moved with a hand gesture (webcam), a mouse, or a touchscreen.

The questions are written as real situations, and patient cards carry no hint about the correct method, so students have to think instead of guessing from a label.

## Features

- 🤏 **Hand-gesture control**: pinch to pick up a card, move your hand, release to drop (MediaPipe Hands via webcam).
- 🖱️ **Mouse and touch fallback**: works without a camera.
- 🧑‍⚕️ **6 patient cases** with animated cartoon scenes, 24 scenario-based questions in total.
- 🎬 **Demonstration animation** of the correct posture shown after a patient is completed.
- ❤️ **Lives, timer and scoring** (see below).
- 🏆 **Scoreboard** showing which patient case has the highest score, with a champion screen once all cases are completed.
- 📖 **Ulang Kaji (Review)**: click a patient's name on the scoreboard to see exactly which answers the student chose, which were wrong, the correct answer and an explanation. Both the latest attempt and the best attempt can be viewed.
- 🔊 Optional text-to-speech for reading questions aloud (Malay).
- 🎉 Sound effects, confetti and a friendly mascot to keep younger students engaged.

## Patient cases (topics covered)

| Case | Situation | Skills tested |
|------|-----------|---------------|
| Ahmad | Broken leg, cannot stand | Praying while sitting |
| Farhan | Cannot bend the back, neck still moves | Head gestures for *rukuk* and *sujud* |
| Aminah | After abdominal surgery, cannot sit | Praying while lying on the side |
| Khairul | Paralysed, head cannot move | Lying on the back and eye gestures |
| Pak Hamid | Can stand but cannot bend | Standing and gestures for *rukuk* and *sujud* |
| Liyana | Lying on the back, can move head and hands | Lying on the back with head gestures |

## How to play

1. Open the game and allow camera access (optional).
2. Choose a patient from the menu.
3. Read the patient's condition, then start the activity.
4. Drag the answer you think is correct into the drop zone:
   - **Hand:** pinch thumb and index finger to grab, move, then open your fingers to drop.
   - **Mouse / touch:** drag the card, or simply click / tap it.
5. A wrong answer costs one life (3 lives in total). Answer all questions before the 6-minute timer runs out.
6. Review your answers, check the scoreboard and try to beat your best score.

## Scoring

Each completed run is scored out of 1000:

| Component | Points |
|-----------|--------|
| Correct answers | 500 + 300 × (correct ÷ total) |
| Lives remaining | up to 100 |
| Speed (time remaining out of 6:00) | up to 100 |

Stars: ⭐⭐⭐ for 850+, ⭐⭐ for 550+, otherwise ⭐. Ties on the scoreboard are broken by the faster time.

## Tech stack

- Plain HTML, CSS and JavaScript in a **single file** (`index.html`), with no build step
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [Three.js](https://threejs.org/) for the floating particle background
- [MediaPipe Hands](https://developers.google.com/mediapipe) for hand tracking
- Web Audio API for sound effects, Web Speech API for reading questions aloud
- Hand-drawn animated SVG scenes
- `localStorage` for saving scores and answers in the browser

## Run locally

No installation is needed.

1. Download or clone this repository.
2. Open `index.html` in a modern browser (Chrome or Edge recommended).
3. An internet connection is required, because the libraries and fonts load from CDNs.

> Camera access requires a secure context. It works on `https://` sites and on `localhost`, but may not work when opening the file directly in some browsers. Mouse and touch always work.

## Deploy to Vercel

1. Push `index.html` to a GitHub repository.
2. In [Vercel](https://vercel.com), choose **Add New → Project** and import the repository.
3. Set **Framework Preset** to **Other**, leave the build settings empty and click **Deploy**.

## Good to know

- **Scores are stored per browser and per device** using `localStorage`. They are not shared between students or devices, and clearing browser data removes them.
- **Browser support:** a recent Chrome, Edge or Safari. Hand tracking needs a webcam and works best with good lighting.
- The question content follows the KSSM syllabus as understood by the author. **Teachers should verify the content against the official textbook** before using it in class.

## Contributing

Suggestions and fixes are welcome. To add or edit questions, look for the `GAME_DATA` object in `index.html`. The **first option of each question is the correct answer** (`correct: 0`), and the options are shuffled when displayed.

## License

Add a license of your choice (for example MIT) before sharing publicly. This project is intended for educational use.
