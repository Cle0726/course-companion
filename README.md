# Course Companion · 网课伴学

Turn any lecture video into timestamped notes, a mind map, and spaced-repetition cards — in one self-contained HTML file, with optional AI help using your own API key.

Built for ForgeHacks (December 2026).

## Try it

Open `index.html` in any modern browser. No install, no account, no build step.
Click the built-in sample lesson （示例微课《信号与系统》) to try everything immediately, or import your own local lecture video.

## Features

- **Watch & capture** — play a local lecture video (or the embedded 40-second sample lesson), capture knowledge points at the current timestamp, and click any point to jump back to that exact moment. Playback speed 0.5×–2×, keyboard shortcuts (space, ←/→).
- **Timestamped notes** — in-class notes with one-click timestamp insertion; clicking a timestamp seeks the video.
- **Mind map** — organize knowledge points into a draggable, zoomable parent/child mind map; nodes keep their video timestamps.
- **Spaced repetition** — every point becomes a flashcard with due scheduling (again / hard / good / easy), plus one-click export as Anki TSV.
- **AI study assistant (BYOK)** — bring your own OpenAI-compatible API key:
  - *AI 总结笔记*: summarizes your knowledge points + notes, flags confusable concepts, and poses a self-test question.
  - *AI 出题生成卡片*: generates 3 review questions from your points and adds them as flashcards (visible in the mind map and Anki deck, exportable like the rest).
  - Default preset: Synap `qwen3-coder-30b` (free tier, CORS-verified). Any OpenAI-compatible endpoint works — just change Base URL and model.
  - Your key is stored only in your browser's `localStorage`, is never written into this file or repo, and requests go directly from your browser to the endpoint you configured. No key is bundled.
- **Offline-first** — everything except the optional AI calls runs offline from the single file; progress is saved locally per course.

## How it works

One self-contained HTML file with embedded CSS and JavaScript. Video playback, timestamp capture, mind-map rendering, flashcard scheduling, and Anki export are all client-side; the sample lesson video and data are embedded so judges can try it with zero setup. The AI features call a chat-completions endpoint (`POST {base}/chat/completions`) from the browser with the user's own key; generated cards are parsed from a strict JSON array and merged into the same local data model as hand-made cards.

## AI / ML usage

AI is a real, user-triggered feature, not a mock: with a valid key, the summary and quiz generation above call a live LLM (default preset model `qwen3-coder-30b` via Synap) and the generated cards are added to your deck. Without a key the app still works fully offline; the AI panel explains that a key is required instead of faking a result.

## Privacy

No accounts, no tracking, no server. Notes, points, and review progress stay in your browser. The only network traffic is the optional AI request to the endpoint you configure, containing the course title, your knowledge points, and your notes for that course.

## License

MIT
