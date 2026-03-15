# StashApp 📦

Ever used WhatsApp to save things to yourself? Yeah, me too.

One chat for college notes, another for random links, one more for things I want to learn — it works until it doesn't. Finding something you saved 3 weeks ago becomes a nightmare.

So I built StashApp. Same idea — create "Spaces" like WhatsApp chats, dump anything into them (notes, links, files), but actually organized. And with AI that can summarize and help you find what you saved.

---

## What it does

- Create **Spaces** — like personal folders, but chat-style
- Add anything to a Space — text notes, links, files
- **AI Summary** — Gemini reads your Space and tells you what's in it
- **Search** — ask in plain English, find what you saved

---

## Tech Stack

- **Frontend** — Next.js
- **Backend** — Flask (Python)
- **Database** — PostgreSQL
- **AI** — Gemini API

---

## Project Structure

```
stashapp/
├── backend/
│   ├── app.py                  # Flask entry point
│   ├── models/
│   │   ├── vault.py            # Vault class
│   │   ├── space.py            # Space class
│   │   └── item.py             # Item class (Note / Link / File)
│   ├── routes/
│   │   ├── spaces.py           # Space CRUD routes
│   │   └── items.py            # Item CRUD routes
│   ├── services/
│   │   └── gemini.py           # Gemini API integration
│   └── db/
│       └── connection.py       # PostgreSQL connection
├── frontend/
│   └── (Next.js app)
├── requirements.txt
└── README.md
```

---

## How it works

```
User creates a Space
  → Adds notes / links / files to it
    → Gemini summarizes the Space on demand
      → User can search across all Spaces in plain English
```

---

## Setup (local)

```bash
# Clone the repo
git clone https://github.com/Starkkk24/stashapp
cd stashapp

# Backend
cd backend
pip install -r requirements.txt

# Add your keys in .env
GEMINI_API_KEY=your_key_here
DATABASE_URL=your_postgresql_url

# Run Flask
python app.py

# Frontend
cd ../frontend
npm install
npm run dev
```

---

## Status

🚧 actively building — core spaces + items done, Gemini integration in progress.

---

## Why I built this

Built an alternative to the habit of using WhatsApp as a personal stash — organize your saves into Spaces, with AI that actually helps you find and summarize what's in them.