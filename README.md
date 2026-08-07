# Music Bot — Feature-Rich Discord Music Bot

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A self-hosted Discord music bot with **multi-source audio**, **audio filters**, **autoplay with genre management**, **interactive UI with persistent buttons**, and **queue management**. Built on [wavelink 3.5](https://pypi.org/project/wavelink/) (Lavalink) for high-quality audio from YouTube, Spotify, SoundCloud, and YouTube Music.

## Features

### Playback & Queue
- 🎵 **Multi-source streaming** — YouTube, YouTube Music, SoundCloud, Spotify (via `/source`)
- 📋 **Full queue management** — add, remove, move, shuffle, repeat (single/queue/off)
- 🔁 **Resilient playback** — survives crashes and internet drops; auto-resumes on restart
- 💾 **Persistent queue** — saved to disk on every change; resume with `/continue`

### Audio Filters
- 🎛️ **Bassboost** — low/moderate/strong low-end enhancement
- ⚡ **Nightcore** — tempo speed-up + pitch shift
- 🌐 **8D** — spatial left/right panning oscillation
- 📊 **Equalizer** — 10-band graphic EQ with custom levels

### Autoplay
- 🔄 **Automatic recommendations** — fills the queue when it runs out
- 🎸 **Genre management** — add/remove/clear genres for targeted recommendations
- 🧠 **Smart fallback** — recommends based on current track when no genres set

### Interactive UI
- 🖼️ **Now-Playing embed** — track info, artist, duration
- ⏱️ **Live progress bar** — updates every 5 seconds
- 🔘 **Persistent buttons** — ⏮⏸⏭🔄🔀 for skip, pause, repeat, shuffle

### Commands
- `/lyrics` — fetch song lyrics from Genius API
- `/info` — dashboard with genre, autoplay state, latency, next songs
- `/restart`, `/kill`, `/revoke` — admin commands
- `/playlist edit` — modify playlist name, visibility, description

## Prerequisites

| Dependency | Notes |
|------------|-------|
| Python 3.10+ | Uses modern async features |
| [uv](https://docs.astral.sh/uv/) | Package and venv manager (or use plain `pip`) |
| Lavalink server | Java-based audio processing server (public relay or self-hosted) |
| A Discord bot token | Create one at [discord.com/developers](https://discord.com/developers/applications) |
| Spotify API keys | Required for Spotify source (free at [developer.spotify.com](https://developer.spotify.com)) |
| Genius API key | Required for `/lyrics` (free at [genius.com/developers](https://genius.com/developers)) |

### Lavalink

A Lavalink server must be accessible. The bot ships configured with a public relay:
- Host: `losingtime.dpaste.org`
- Port: `2124`
- Password: `SleepingOnTrains`

For self-hosting, see [Lavalink GitHub](https://github.com/lavalink-devs/Lavalink) and use Docker:
```bash
docker run -d --name lavalink -p 2333:2333 ghcr.io/lavalink-devs/lavalink:latest
```

## Setup

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USER/Music_Bot.git
cd Music_Bot

# 2. Create a virtual environment and install dependencies
uv venv
uv pip install -r requirements.txt

# 3. Create your .env file and add your token
cp .env.example .env
```

Then edit `.env`:
```ini
DISCORD_TOKEN=your_discord_bot_token
LAVALINK_HOST=losingtime.dpaste.org
LAVALINK_PORT=2124
LAVALINK_PASSWORD=SleepingOnTrains
SPOTIFY_CLIENT_ID=your_spotify_client_id     # optional
SPOTIFY_CLIENT_SECRET=your_spotify_secret    # optional
GENIUS_API_KEY=your_genius_api_key           # optional
```

> **Never commit `.env`** — it holds your secret tokens. It is already listed in `.gitignore`.

### Discord developer portal

When you generate the bot's invite URL, enable:
- **Scopes:** `bot` and `applications.commands`
- **Bot permissions:** Connect, Speak, Send Messages, Embed Links

No privileged gateway intents are required.

## Running

```bash
uv run python bot.py
```

Slash commands are registered globally on startup. Global commands can take up to an hour to appear in every server the first time.

## Running as a systemd service (Linux)

The bot ships with a systemd unit and an install script:
```bash
chmod +x install-service.sh
./install-service.sh
sudo systemctl start music-bot
sudo systemctl enable music-bot  # auto-start on boot
```

## Commands

### Connection & Playback
| Command | Description |
|---------|-------------|
| `/join` | Join your current voice channel |
| `/play <query>` | Play a song (URL or search with dropdown) |
| `/pause` | Pause playback |
| `/resume` / `/start` | Resume paused playback |
| `/stop` | Stop playback and clear queue (save/discard prompt) |
| `/clear` | Stop and discard queue (no prompt) |

### Queue Management
| Command | Description |
|---------|-------------|
| `/add <query>` | Add to queue without interrupting playback |
| `/queue` / `/list` / `/q` | Show queue (simple list or paginated embed) |
| `/skip` / `/next` | Skip current track |
| `/remove <index>` | Remove a track by index |
| `/delete <index>` | Alias for remove |
| `/move <from> <to>` | Move a track to a new position |
| `/shuffle` | Randomize queue order |
| `/repeat [mode]` | Toggle repeat: off → single → queue |

### Source Configuration
| Command | Description |
|---------|-------------|
| `/source <provider>` | Set provider: youtube, youtube_music, soundcloud, spotify |

### Audio Filters
| Command | Description |
|---------|-------------|
| `/filter bassboost [level]` | Bassboost: low/moderate/strong |
| `/filter nightcore` | Speed + pitch shift |
| `/filter 8d` | Spatial panning oscillation |
| `/equalizer <band1>..<band10>` | 10-band graphic EQ (-1.0 to 1.0 per band) |
| `/filter_reset` | Reset all filters |

### Autoplay
| Command | Description |
|---------|-------------|
| `/autoplay` | Toggle autoplay on/off |
| `/autoplay genre add <genre>` | Add a genre for recommendations |
| `/autoplay genre remove <genre>` | Remove a genre |
| `/autoplay genre clear` | Clear all genres |
| `/autoplay genre list` | Show current genres |

### Playlists
| Command | Description |
|---------|-------------|
| `/playlist create <name>` | Create a new playlist |
| `/playlist add <name> <query>` | Add a track to a playlist |
| `/playlist addcurrent <name>` | Add current track to a playlist |
| `/playlist remove <name> <track>` | Remove a track from a playlist |
| `/playlist edit <name> [new_name] [visibility] [description]` | Edit playlist metadata |
| `/playlist show <name>` | Show tracks in a playlist |
| `/playlist list` | List all playlists |
| `/playlist play <name> [mode] [shuffle]` | Play a playlist |

### Utilities
| Command | Description |
|---------|-------------|
| `/lyrics` | Fetch lyrics for the current song |
| `/info` | Show playback dashboard (genre, latency, next songs, autoplay) |
| `/continue` | Resume a saved queue |

### Administration (Admin only)
| Command | Description |
|---------|-------------|
| `/restart` | Soft reboot the bot |
| `/kill` | Shutdown the bot |
| `/revoke <user>` | Prevent a user from using the bot |

## Project structure

```
Music_Bot/
├── bot.py              # Entry point: Lavalink config, wavelink, cogs, event listeners
├── player.py           # Queue orchestrator: state, persistence, event-driven playback
├── session.py          # Persistent session storage (JSON)
├── storage.py          # Persistent playlist storage (JSON)
├── blacklist.py        # Shared blacklist dict for /revoke
├── cogs/
│   ├── music.py        # Playback, queue, source commands
│   ├── playlists.py    # Playlist management commands
│   ├── filters.py      # Audio filter commands (bassboost, nightcore, 8d, EQ)
│   ├── autoplay.py     # Autoplay toggle and genre management
│   ├── info.py         # /info dashboard command
│   ├── admin.py        # /restart, /kill, /revoke commands
│   └── lyrics.py       # /lyrics command (Genius API)
├── lavalink/
│   └── application.yml # Lavalink configuration for Docker
├── Dockerfile          # Docker build for bot
├── docker-compose.yml  # Docker Compose (Lavalink + bot)
├── plans/
│   └── architecture-spec.md  # Detailed architecture specification
├── requirements.txt    # Python dependencies
├── .env.example        # Template for .env
├── install-service.sh  # systemd service installer
├── music-bot.service   # systemd unit file
├── LICENSE
└── README.md
```

## Audio Quality

The bot is configured for **highest quality audio**:
- Uses Lavalink's best-quality codec (Opus at 128kbps or higher)
- Prefers explicit original versions of songs
- Never uses cleaned/edited versions
- Source selection via `/source` for YouTube, YouTube Music, SoundCloud, Spotify

## Contributing

Issues and pull requests are welcome. If you find a bug or have a feature idea, please open an issue first to discuss it.

## Disclaimer

This project is intended for personal, self-hosted use. You are responsible for ensuring your usage complies with [YouTube's Terms of Service](https://www.youtube.com/t/terms), [Spotify's Terms](https://developer.spotify.com/terms), and the laws in your jurisdiction.

## License

MIT — see [LICENSE](LICENSE).
