# Oyla — Critical Thinking

Lessons 1–8 with videos in English, Russian and Kazakh.

**Play it online:** https://250116002-debug.github.io/oyla-critical-thinking/

## Oyla Think! — classroom games

`index.html` is a Kahoot-style game app for Module 1, Lessons 1–8, in English, Russian and Kazakh. For each lesson there are:

- 🎬 **Lesson videos** — two short animated videos, in the language you choose
- 💡 **Key ideas** — big cards to present in class
- 📖 **Story time** — a story with questions, including a harder challenge question
- 🧩 **Practice case** — real-life cases
- ⚡ **Quiz challenge** — 20 seconds per question, points and streaks
- ⏱️ **Speed round** — 60 seconds, every question of the lesson
- ✍️ **Your task** — a writing task with a sample answer

All lesson content is in `lessons.json`. Videos are in `videos/` (`name.mp4` = English, `name_ru.mp4` = Russian, `name_kk.mp4` = Kazakh). Scores are kept in the browser (localStorage).

### Run it

The page loads `lessons.json` with `fetch`, so it needs to be served over HTTP, not opened as a file:

```
python3 -m http.server
```

Then open http://localhost:8000. Or turn on **GitHub Pages** (Settings → Pages → Deploy from branch `main`, folder `/`) to play it online.

Based on the Oyla Critical Thinking Crash Course and “Thinking Skills” (Butterworth & Thwaites).
