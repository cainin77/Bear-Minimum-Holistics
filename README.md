# Bear Assistant (Website Chat)

## Option A — No-code chat (fastest)
1) Pick a provider: **Tidio, Intercom, Crisp, Zendesk**.
2) Copy their embed script.
3) Paste it into `chatbot/nocode-snippet.html` and then include that file in your pages:
   Add this line before `</body>` in each HTML page:
   `<!--#include file='chatbot/nocode-snippet.html' -->` (use your host's include) 
   or just paste their script directly into each page.

## Option B — Your own AI endpoint (DIY)
1) Create an endpoint (serverless function) at `/api/chat` that accepts `{ message: string }` and returns `{ reply: string }`.
2) In `script.js`, replace the placeholder reply with a `fetch('/api/chat')` call, e.g.:
   fetch('/api/chat', { method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify({ message: text }) })
   .then(r=>r.json()).then(data => reply.textContent = data.reply)

Security tip: never expose API keys in client-side JS. Keep them on the server.
