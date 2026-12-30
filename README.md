# English Speaking Coach v4.0 – iPhone PWA

## Included
- Responsive PWA shell for iPhone Safari and Add to Home Screen.
- Learning dashboard, monthly calendar, daily tasks, XP, streak, achievement stickers, and 7-day progress chart.
- Retained 90-day curriculum file from v3 (`lessons.json`).
- Vocabulary game with 09:00 / 15:00 / 21:00 missions, quiz interactions, and local progress. The UI plans 50 new words/day (20+15+15); the included interactive game currently uses a starter pool of 20 sample words and should be expanded with the full vocabulary bank before production.
- Four speaking practice types, scenarios, typed answers, microphone recording, transcription endpoint, AI feedback endpoint, and corrected sentence playback.
- Sentence rewrite helper with tone selection.
- Offline cache for app shell, lessons, and localStorage history/progress. AI endpoints require internet and a separately deployed backend.

## Important limitations
- This package is a deployable starter, not a live hosted service. No GitHub repository, Railway service, or OpenAI key has been configured.
- The current backend can transcribe recorded audio and evaluate the resulting text. It intentionally does not award a pronunciation score from transcript text alone. Actual acoustic pronunciation scoring needs a dedicated audio-assessment implementation.
- Browser microphone recording depends on Safari support, HTTPS, and user permission.
- Progress and history are saved locally in the browser. Cross-device cloud sync and user authentication are not included.
- Browser local storage can be cleared. Export/backup should be added before production use.
- Scheduled push reminders are not implemented in this starter.

## Deploy frontend to GitHub Pages
1. Create a repository, e.g. `english-speaking-coach`.
2. Upload the contents of this folder to the repository root (`index.html` must be at root).
3. In Settings → Pages, select Deploy from a branch, choose `main` and `/ (root)`, then save.
4. Open the published HTTPS URL on iPhone Safari and use Share → Add to Home Screen.

## Deploy backend separately (Railway or another Node host)
1. Deploy the `server` folder as a Node service.
2. Set `OPENAI_API_KEY` as a secret environment variable on the backend host. Never put it in frontend files or commit it to GitHub.
3. Set `OPENAI_MODEL` if desired and `ALLOWED_ORIGIN` to the exact GitHub Pages origin.
4. After deployment, edit `config.js` and set `window.ESC_API_BASE` to the backend HTTPS URL (no trailing slash), then republish the frontend.
5. Add rate limiting, authentication, abuse controls, and privacy/retention policies before public production use.

## API routes
- `GET /health`
- `POST /api/transcribe` multipart field `audio`
- `POST /api/speaking-feedback` JSON `{question, answer, scenario, practiceType}`
- `POST /api/rewrite` JSON `{text, tone}`
