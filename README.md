# Sound Memory Game

> A memory card game for learning English vocabulary: every card shows a picture and plays the English word when it is turned.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-4-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)

---

## How to Play

1. Tap a card to reveal its image and hear the word in English.
2. Tap a second card. If both show the same word, the pair stays open and the current player scores a point.
3. If they do not match, the cards flip back after one second and the turn passes to the next player.
4. Keep going until every pair has been found; the player with the most points wins.

## Features

- **Audio for every card**, so players connect the picture, the written word and its pronunciation.
- **Several players** taking turns, each with their own score.
- **Game size:** 26 pairs by default, or 8 pairs for a shorter game.
- **Shuffled deck** on every game (Fisher–Yates).
- **Remote assets:** images and sounds are loaded from an HTTP endpoint backed by S3-compatible storage (MinIO), so new cards can be added without changing the code.

## Tech Stack

| Area | Technologies |
|---|---|
| UI | React 18, TypeScript, Tailwind CSS |
| State | React Context |
| Build | Vite, ESLint |
| Assets | HTTP API returning image and audio URLs (MinIO / S3) |

## Configuration

Create a `.env` file (it is git-ignored) with the endpoint that lists the cards:

```bash
VITE_BASE_URL=https://example.com/cards
```

The endpoint must return a JSON array:

```json
[
  {
    "name": "butterfly",
    "imageUrl": "https://example.com/images/butterfly.png",
    "soundUrl": "https://example.com/sounds/butterfly.mp3"
  }
]
```

## Running Locally

Requirements: Node.js 18 or newer.

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and production build in dist/
npm run lint
```

## Project Structure

```text
src/
├── components/
│   ├── MemoryGame.tsx   # Board
│   ├── Card.tsx         # Card flip and audio playback
│   ├── Players.tsx      # Players and scores
│   ├── PlayerForm.tsx   # Add players
│   ├── GameConfig.tsx   # Settings panel
│   ├── GameLevel.tsx    # Level selection
│   └── Header.tsx
├── contexts/
│   └── MemoryContext.tsx  # Game state: flipped cards, found pairs, turns and scores
├── hooks/
│   └── useFetch.ts        # Loads cards from VITE_BASE_URL, builds pairs and shuffles them
└── constants/             # Card names and timings
```
