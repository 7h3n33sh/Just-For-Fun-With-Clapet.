# Clapet 🐱

A cat-themed AI chat app by Theneesh D. It runs as a single Cloudflare Worker and uses Google Gemini.

**Features:** chat in Tamil, Tanglish, Hindi and more, image creation, photo search, file upload, login with synced chats, installable on phones.

## Deploy
1. Create a Cloudflare Worker and paste in `worker.js`.
2. Add a **Secret** named `GEMINI_KEY` with your Gemini API key.
3. Add a **Workers AI** binding named `AI`.
4. Create a **D1** database and bind it as `DB`.
5. Deploy and open the `workers.dev` link.

Never commit an API key to this repository.
