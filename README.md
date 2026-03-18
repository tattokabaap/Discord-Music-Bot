# 🎵 Discord Music Bot

A fully-featured, production-ready Discord music bot with YouTube playback, playlists, queue management, looping, shuffling, and volume control.

---

## ✅ Features

| Feature | Details |
|---|---|
| **Play** | YouTube URLs, search terms, and full playlists |
| **Queue** | Unlimited track queue with position management |
| **Loop** | Off / Track / Queue modes |
| **Shuffle** | Randomize queue order |
| **Volume** | Per-server volume control (1–100%) |
| **Auto-leave** | Bot leaves after 30s alone in voice channel |
| **Rich embeds** | Now Playing cards with thumbnail, duration, requester |
| **Playlist support** | Import up to 50 tracks from a YouTube playlist URL |

---

## 🛠 Setup

### 1. Prerequisites

- **Node.js v18+** (check: `node -v`)
- **FFmpeg** installed on your system:
  - macOS: `brew install ffmpeg`
  - Ubuntu/Debian: `sudo apt install ffmpeg`
  - Windows: Download from [ffmpeg.org](https://ffmpeg.org/download.html)

### 2. Create a Discord Bot

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **New Application** → give it a name
3. Go to **Bot** → click **Add Bot**
4. Under **Privileged Gateway Intents**, enable:
   - ✅ MESSAGE CONTENT INTENT
   - ✅ SERVER MEMBERS INTENT (optional)
5. Copy your **Bot Token**
6. Go to **OAuth2 → URL Generator**:
   - Scopes: `bot`, `applications.commands`
   - Bot Permissions: `Connect`, `Speak`, `Send Messages`, `Embed Links`, `Read Message History`
7. Open the generated URL to invite the bot to your server

### 3. Install & Configure

```bash
# Clone or download this project
cd discord-music-bot

# Install dependencies
npm install

# Create your .env file
cp .env.example .env

# Edit .env and paste your bot token
nano .env   # or use any text editor
```

### 4. Run the Bot

```bash
# Production
npm start

# Development (auto-restarts on file changes)
npm run dev
```

---

## 📋 Commands

| Command | Aliases | Description |
|---|---|---|
| `!play <song/url>` | `!p` | Play a song or YouTube playlist |
| `!skip` | `!s` | Skip the current track |
| `!stop` | `!leave`, `!dc` | Stop music and disconnect |
| `!pause` | — | Pause playback |
| `!resume` | `!r` | Resume playback |
| `!nowplaying` | `!np` | Show current song info |
| `!queue` | `!q` | Show the queue |
| `!shuffle` | — | Shuffle the queue |
| `!clear` | — | Clear all queued tracks |
| `!remove <#>` | `!rm` | Remove track at position |
| `!volume <1-100>` | `!vol` | Set playback volume |
| `!loop <none/track/queue>` | — | Set loop mode |
| `!help` | `!h` | Show this help |

---

## 📁 Project Structure

```
discord-music-bot/
├── src/
│   ├── index.js          # Bot entry point & event handling
│   ├── MusicQueue.js     # Core playback engine
│   ├── resolver.js       # YouTube search & URL resolver
│   └── commands/
│       ├── play.js
│       ├── skip.js
│       ├── stop.js
│       ├── pause.js
│       ├── resume.js
│       ├── queue.js
│       ├── volume.js
│       ├── loop.js
│       ├── shuffle.js
│       ├── nowplaying.js
│       ├── clear.js
│       ├── remove.js
│       └── help.js
├── .env.example
├── package.json
└── README.md
```

---

## ⚠️ Troubleshooting

| Issue | Fix |
|---|---|
| `Cannot find module '@discordjs/opus'` | Run `npm install @discordjs/opus` |
| No audio / silent playback | Ensure FFmpeg is installed and in PATH |
| `Error: sign_ed25519` / sodium error | Run `npm install sodium-native` |
| Bot not responding to messages | Enable **MESSAGE CONTENT INTENT** in dev portal |
| YouTube errors / blocked | YouTube occasionally blocks IPs; try a VPN or use cookies with ytdl |

---

## 🔐 Hosting

For 24/7 uptime, consider:
- **Railway** (free tier available)
- **Fly.io**
- **DigitalOcean / VPS**
- **PM2** on a self-hosted server: `pm2 start src/index.js --name music-bot`
