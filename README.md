# VibeAI

An AI chat assistant that combines web search, deep reasoning and fast replies in one app. VibeAI talks in a friendly Hinglish "bhai" tone and is built to help with coding errors, startup ideas and everyday questions.

## Features

- **Model modes:** Flash (fast), Pro (reasoning), Thinking, Lite, Search (Google Search grounding) and Maps (Google Maps grounding with your location)
- **Image input:** attach a photo and ask about it
- **Voice mode:** real-time voice conversation through the Gemini Live API
- **Chat history** saved per user in Firebase Firestore, with Google sign-in
- Markdown replies, smooth animations and an error boundary

## Tech stack

React 19, TypeScript, Vite, Tailwind CSS 4, Motion, `@google/genai`, Firebase (Auth and Firestore) and react-markdown.

## Getting started

Requirements: Node.js 20 or later.

```bash
git clone https://github.com/jangidpranshu1989-create/Ai-vhatbot.git
cd Ai-vhatbot
npm install
cp .env.example .env.local
```

Set these values in `.env.local`:

```env
GEMINI_API_KEY="your-gemini-key"
APP_URL="http://localhost:3000"
```

```bash
npm run dev           # http://localhost:3000
npm run build         # production build in dist/
npm run lint          # TypeScript type check
```

Firebase config is in `firebase-applet-config.json`, and the security rules are in `firestore.rules`. Replace them with your own Firebase project before you deploy.
