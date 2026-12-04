# Synthro Chat UI

ChatGPT-style frontend for Synthro (28.97M parameter LLM by Shiva Saini).
Static site: `index.html` only, no build step. Chats are stored in the browser (localStorage).

Backend: Hugging Face Space `Shivasainiiii/anvaya-llm` (Gradio API, endpoint `chat`).
If the Space URL changes, edit `SPACE_URL` at the top of the script in `index.html`.

Deploy: import this repo on Vercel, Framework Preset = Other, leave Build Command and Output Directory empty.
