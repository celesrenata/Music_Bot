# Music Bot Fork — Architecture Specification

> **Project**: Fork of [CaptainShepard01/Music_Bot](https://github.com/CaptainShepard01/Music_Bot) used as scaffold
> **Core dependency**: [wavelink](https://pypi.org/project/wavelink/) v3.5.2 — Lavalink wrapper for discord.py (direct integration, no dismusic)
> **Underlying transport**: wavelink 3.5 Pool/Node (Lavalink v4 protocol)
> **Principle**: Always prefer explicit original version of songs; highest-quality audio source; never use cleaned/edited versions.

---

## 1. Current Codebase Analysis

### 1.1 Existing Architecture

```
Music_Bot/
├── bot.py              # Entry point — loads cogs, syncs slash commands, runs client
├── player.py           # Shared playback engine: yt-dlp helpers, queue state machine, player loop
├── session.py          # JSON-backed guild-scoped session persistence (crash resume)
├── storage.py          # JSON-backed guild-scoped playlist persistence
├── cogs/
│   ├── music.py        # Playback commands (join, play, pause, resume, skip, stop, queue, leave, continue)
│   └── playlists.py    # /playlist command group (create, delete, add, remove, list, show, play)
├── requirements.txt    # discord.py[voice], yt-dlp, python-dotenv
├── .env.example
├── music-bot.service
└── install-service.sh
```

### 1.2 Key Limitations

| Area | Current State | Gap |
|------|--------------|-----|
| **Sources** | YouTube-only via `yt-dlp` | No Spotify, SoundCloud, Apple Music |
| **Audio quality** | `bestaudio/best` format | No explicit original/cleanest-source enforcement |
| **Queue management** | Basic append, skip, pause/resume | No shuffle, remove-index, move, repeat modes |
| **Filters** | None | No bassboost, nightcore, 8d, equalizer |
| **Autoplay** | None | No auto-recommend, genre selection |
| **Interactive UI** | Plain text messages | No persistent buttons, progress bars, lyrics |
| **Admin** | None | No restart, kill, revoke commands |
| **Info display** | None | No /info with genre, latency, next songs |

---

## 2. wavelink 3.5 Direct Integration

### 2.1 Why Not dismusic

disamusic v1.2.1 was evaluated but **rejected due to version incompatibility**:

| Issue | Detail |
|-------|--------|
| **wavelink version** | dismusic requires `wavelink>=1.2.4` (v1 API) but latest wavelink is **v3.5.2** with completely different API (`Playable.search`, `TrackSource` enum) |
| **discord.py version** | dismusic v1.2.1 imports `InvalidArgument` from discord — removed in discord.py 2.7.1. Latest is 2.7.1+ |
| **Python 3.14** | dismusic doesn't support Python 3.14 |
| **Filters** | dismusic's filter feature is "coming soon" — no implementation in v1.2.1 |

**Decision: Use wavelink 3.5 directly** — full control, no deprecated dependencies, compatible with latest discord.py.

### 2.2 Final Architecture Pipeline

```
wavelink PIPELINE (implemented):
Lavalink node (Java server) ↔ wavelink 3.5 Pool/Node ↔ wavelink.Player ↔ discord gateway

Track resolution: Playable.search(query, source=TrackSource.YouTube)
Filters: player.filters.timescale.set(speed=1.25, pitch=1.25) → player.set_filters(filters)
Events: @bot.event → on_wavelink_track_start/end/exception (payload-based)
```

### 2.3 Key wavelink 3.5 API Patterns

| Pattern | Code |
|---------|------|
| **Lavalink connection** | `await wavelink.Pool.connect(nodes=[Node(uri=..., password=...)], client=bot)` |
| **Track search** | `await Playable.search(query, source=TrackSource.YouTube)` — returns `list[Playable]` |
| **Player creation** | `await wavelink.Player.connect(voice_channel)` |
| **Play track** | `await player.play(track)` |
| **Filter set** | `filters = player.filters; filters.equalizer.set(bands=[(i, g), ...]); await player.set_filters(filters)` |
| **Filter reset** | `filters.reset(); await player.set_filters(filters)` |
| **Events** | `on_wavelink_track_start(payload)` — payload has `.player`, `.track`, `.reason`, `.exception` |
| **Player state** | `player.playing` / `player.paused` / `player.connected` (properties, not methods) |
| **Pause/resume** | `player.pause(value)` / `player.resume()` / `player.stop()` |

---

## 3. Final Architecture

### 3.1 Architecture Overview

```
bot.py
├── wavelink Pool/Node            → Lavalink (audio engine)
├── cogs/music.py                 → player.py, session.py (custom commands)
├── cogs/playlists.py             → player.py, storage.py
├── cogs/filters.py               → wavelink Filters API (EQ/timescale/rotation)
├── cogs/autoplay.py              → player.py, session.py
├── cogs/admin.py                 → blacklist.py, (system operations)
├── cogs/lyrics.py                → Genius API
├── cogs/info.py                  → player.py
└── player.py                     → orchestrates wavelink events + queue logic
```

### 3.2 Key Architectural Pattern

wavelink dispatches events via `bot.dispatch("wavelink_<event>", payload)`. Our custom code listens to these events and bridges them to our queue/persistence system:

```python
# Pattern: wavelink event → our queue manager
@bot.event
async def on_wavelink_track_start(payload: wavelink.TrackStartEventPayload):
    wv_player = payload.player
    track = payload.track
    guild_id = int(wv_player.guild.id)
    await player.on_track_start(guild_id, wv_player, track)

@bot.event
async def on_wavelink_track_end(payload: wavelink.TrackEndEventPayload):
    wv_player = payload.player
    track = payload.track
    reason = payload.reason
    guild_id = int(wv_player.guild.id)
    await player.on_track_end(guild_id, wv_player, track, reason)
```

### 3.3 New/Modified Files

| File | Role | Changes |
|------|------|---------|
| `bot.py` | **Rewritten** | Lavalink node config via wavelink Pool, Spotify credentials, 7 custom cogs, wavelink event listeners |
| `player.py` | **Rewritten** | Replace yt-dlp player loop with wavelink event-driven queue manager; list-based queue; repeat/shuffle/remove/move; progress bar; NowPlayingView with 5 persistent buttons |
| `cogs/music.py` | **Rewritten** | wavelink `Playable.search()` for multi-source; `/add`, `/shuffle`, `/remove`, `/move`, `/repeat`, `/source`, `/list` (paginated), `/delete` |
| `cogs/filters.py` | **New** | Bassboost, nightcore, 8d, equalizer via wavelink `Filters.from_filters()` API |
| `cogs/autoplay.py` | **New** | Autoplay with genre management; recommendation engine |
| `cogs/admin.py` | **New** | `/restart`, `/kill`, `/revoke` (shared blacklist via `blacklist.py`) |
| `cogs/lyrics.py` | **New** | Lyrics from Genius API |
| `cogs/info.py` | **New** | Playback dashboard with status, latency, queue, repeat, autoplay, genres, source, next songs |
| `cogs/playlists.py` | **Extended** | wavelink `Playable.search()`; add `/playlist edit` with metadata (visibility, description) |
| `session.py` | **Extended** | Persist autoplay toggle, genres, source provider, repeat mode |
| `storage.py` | **Extended** | Add visibility, description fields |
| `blacklist.py` | **New** | Shared blacklist dict for `/revoke` across bot.py and admin.py |
| `.env.example` | **Extended** | Add Lavalink config, Spotify credentials, Genius API key |

---

## 4. wavelink Configuration

### 4.1 bot.py Startup Sequence

```python
# New bot.py startup (wavelink 3.5 direct):
async def setup_hook():
    storage.load()
    session.load()

    # Connect to Lavalink via wavelink Pool
    node = wavelink.Node(uri=LAVALINK_URI, password=LAVALINK_PASSWORD)
    await wavelink.Pool.connect(nodes=[node], client=bot)

    # Load our custom cogs (no dismusic extension)
    await bot.load_extension("cogs.music")
    await bot.load_extension("cogs.playlists")
    await bot.load_extension("cogs.filters")
    await bot.load_extension("cogs.autoplay")
    await bot.load_extension("cogs.admin")
    await bot.load_extension("cogs.lyrics")
    await bot.load_extension("cogs.info")

    await bot.tree.sync()
```

### 4.2 Environment Variables

```ini
# .env (extended)
DISCORD_TOKEN=your_discord_bot_token

# Lavalink (self-hosted or public relay)
LAVALINK_HOST=losingtime.dpaste.org
LAVALINK_PORT=2124
LAVALINK_PASSWORD=SleepingOnTrains

# Spotify (required for Spotify source)
SPOTIFY_CLIENT_ID=your_spotify_client_id
SPOTIFY_CLIENT_SECRET=your_spotify_client_secret

# Genius (for /lyrics)
GENIUS_API_KEY=your_genius_api_key
```

---

## 5. Player Architecture (player.py)

### 5.1 Role Change

**Before (yt-dlp):** `player.py` ran its own player loop that:
1. Called `yt_dlp_extract_info()` to get audio URL
2. Created `FFmpegPCMAudio` from the URL
3. Called `voice_client.play()` with the PCM audio
4. Ran an asyncio loop monitoring position and handling reconnects

**After (wavelink 3.5):** `player.py` is an **event-driven queue orchestrator** that:
1. Maintains per-guild state (queue, current track, filters, autoplay settings)
2. Listens to `on_wavelink_track_start` / `on_wavelink_track_end` events dispatched from `bot.py`
3. Resolves track entries lazily via `Playable.search()` when it's time to play
4. Manages now-playing embed updates and persistent button views
5. Handles persistence (save/load queue to/from `session.py`)

### 5.2 Guild State

```python
state = {
    "queue": [],                    # list of lightweight entries [{webpage_url, title}]
    "voice_channel": None,          # discord.VoiceChannel
    "text_channel": None,           # discord.TextChannel
    "current": None,                # current track info {webpage_url, title, author, duration}
    "persist_enabled": True,        # whether to save on every change
    "alone_task": None,             # asyncio task for auto-leave timer
    "player": None,                 # wavelink.Player instance
    "repeat_mode": "off",           # "off" | "single" | "queue"
    "source_provider": "youtube",   # youtube | youtube_music | soundcloud | spotify
    "autoplay_enabled": False,      # bool
    "autoplay_genres": [],          # list of genre strings
    "filters": {},                  # {bassboost: ..., nightcore: ..., equalizer: ..., 8d: ...}
    "now_playing_msg": None,        # discord.Message for the now-playing embed
    "now_playing_task": None,       # asyncio task for progress bar updates
}
```

### 5.3 Queue Operations

All queue mutations are **list-based** (not `asyncio.Queue`) for indexed access:

```python
# New queue ops
def clear_queue(state):       state["queue"].clear()
def shuffle_queue(state):     random.shuffle(state["queue"])
def remove_from_queue(state, index):  state["queue"].pop(index)
def move_in_queue(state, from_idx, to_idx):  pop + insert
def get_queue_page(state, page, page_size):  slice view
def set_repeat(state, mode):  "off"/"single"/"queue"
def add_track(state, entry):  state["queue"].append(entry)
```

### 5.4 Playback Flow

```
enqueue_and_start()
    ├── clear_queue() if replace=True
    ├── append entries to state["queue"]
    ├── if player exists and idle → _play_next_from_queue()
    └── persist()

_play_next_from_queue()
    ├── handle repeat modes (single → reinsert, queue → append)
    ├── pop from state["queue"]
    ├── set state["current"]
    ├── persist()
    └── _resolve_and_play()

_resolve_and_play(player, guild_id, entry)
    ├── Playable.search(entry.url, source=TrackSource.YouTube)
    ├── fallback: Playable.search(entry.title, source=TrackSource.YouTube)
    └── await player.play(track)

on_track_start() ← wavelink event
    ├── update state["current"] with resolved track info
    ├── persist()
    ├── start now-playing updater task
    └── send now-playing embed with NowPlayingView

on_track_end() ← wavelink event
    ├── cancel now-playing updater
    └── _play_next_from_queue()
```

### 5.5 Now-Playing Embed

- **Initial send**: Embed with song title, artist, duration, and `NowPlayingView` (5 persistent buttons)
- **Updater task**: Every 5 seconds, updates the embed with a live progress bar and timestamp
- **Button actions**: ⏮ skip to previous, ⏸ toggle pause/resume, ⏭ skip next, 🔄 cycle repeat (off→single→queue), 🔀 shuffle queue

---

## 6. Command Reference

### 6.1 Connection & Playback Control

| Command | Description | Implementation |
|---------|-------------|----------------|
| `/join` | Join voice channel | `wavelink.Player.connect(channel)` |
| `/play <query>` | Play URL/search (dropdown if multiple) | `Playable.search(query, source=TrackSource.<provider>)` |
| `/pause` | Pause | `player.pause(True)` |
| `/resume` | Resume | `player.resume()` |
| `/stop` | Stop + clear (save/discard prompt) | `player.stop()` + `clear_queue()` + `SaveQueueView` |
| `/clear` | Stop + discard (no prompt) | `player.stop()` + `clear_queue()` |
| `/leave` | Disconnect | `player.disconnect()` + save/discard prompt |
| `/continue` | Resume saved queue | Load from `session.py` → `enqueue_and_start()` |

### 6.2 Queue Management

| Command | Description |
|---------|-------------|
| `/add <query>` | Add to queue without interrupting |
| `/queue [view_type]` | Show queue (simple list or paginated embed) |
| `/list` | Alias for `/queue paginated` |
| `/q` | Alias for `/queue simple` |
| `/skip` | `player.stop()` → next track plays |
| `/next` | Alias for `/skip` |
| `/remove <index>` | 1-based index remove |
| `/delete <index>` | Alias for `/remove` |
| `/move <from> <to>` | 1-based position move |
| `/shuffle` | `random.shuffle(queue)` |
| `/repeat [mode]` | off → single → queue toggle or explicit |

### 6.3 Source & Stream Configuration

| Command | Description |
|---------|-------------|
| `/source <provider>` | Set `state["source_provider"]` — youtube, youtube_music, soundcloud, spotify |

### 6.4 Custom Playlist Management

| Command | Description |
|---------|-------------|
| `/playlist create <name>` | New empty playlist |
| `/playlist delete <name>` | Delete with `ConfirmView` |
| `/playlist add <name> <query>` | Search + add with dropdown |
| `/playlist addcurrent <name>` | Add currently playing track |
| `/playlist remove <name> <track>` | Remove by index |
| `/playlist edit <name> [new_name] [visibility] [description]` | Edit metadata |
| `/playlist list` | Show all playlists |
| `/playlist show <name>` | Show tracks |
| `/playlist play <name> [mode] [shuffle]` | Play playlist (append/replace) |

### 6.5 Bot & System Administration

| Command | Description | Restriction |
|---------|-------------|-------------|
| `/restart` | `os._exit(42)` — soft reboot | Admin only |
| `/kill` | `sys.exit(0)` — shutdown | Admin only |
| `/revoke <user>` | Add to blacklist | Admin only |

### 6.6 Filters

| Command | Description | wavelink 3.5 API |
|---------|-------------|-------------------|
| `/filter bassboost [level]` | Low/moderate/strong EQ boost | `filters.equalizer.set(bands=[(i,g)...])` |
| `/filter nightcore` | Speed 1.25x, pitch 1.25 | `filters.timescale.set(speed=1.25, pitch=1.25, rate=1.0)` |
| `/filter 8d` | Rotation 0.2 Hz pan | `filters.rotation.set(rotation_hz=0.2)` |
| `/equalizer <band1>..<band10>` | 10-band EQ (-1.0 to 1.0) | `filters.equalizer.set(bands=[(i,g)...])` |
| `/filter_reset` | Reset all filters | `filters.reset(); await player.set_filters(filters)` |

### 6.7 Autoplay Functionality

| Command | Description |
|---------|-------------|
| `/autoplay` | Toggle on/off |
| `/autoplay genre add <genre>` | Add genre |
| `/autoplay genre remove <genre>` | Remove genre |
| `/autoplay genre clear` | Clear all genres |
| `/autoplay genre list` | Show current genres |

**Autoplay logic** (in `_on_queue_empty`):
1. If genres set → search with genre keywords
2. If no genres but current track → search with current track title
3. Fallback → "popular music"
4. Add top 3 results to queue → `_play_next_from_queue()`

---

## 7. Interactive UI Features

### 7.1 Persistent Button Controls

`NowPlayingView` — 5 buttons attached to the now-playing embed:

| Button | Custom ID | Action |
|--------|-----------|--------|
| ⏮ Previous | `np_prev` | Move current to front, pop last to front, `player.stop()` |
| ⏸ Pause/Resume | `np_toggle` | Toggle `player.pause()` / `player.resume()` |
| ⏭ Next | `np_next` | `player.stop()` |
| 🔄 Cycle Repeat | `np_repeat` | Cycle off → single → queue |
| 🔀 Shuffle | `np_shuffle` | `shuffle_queue()` + `persist()` |

### 7.2 Dynamic Progress Bar

Updater task runs every 5 seconds while `player.playing or player.paused`:
```
`████████░░░░░░░░░░░░`  1:23 / 3:45
```
Bar width: 20 characters. Updates the embed description in-place.

### 7.3 Lyrics Integration

`/lyrics` command fetches from Genius API:
1. Search Genius for `{title} {artist}`
2. Get first hit → scrape lyrics from HTML
3. Display in embed (paginated if > 2000 chars)

---

## 8. Data Schema Extensions

### 8.1 sessions.json (extended)

```json
{
  "guild_id": {
    "auto_resume": true,
    "voice_channel_id": 123456789,
    "text_channel_id": 987654321,
    "current": {"webpage_url": "...", "title": "Song"},
    "queue": [{"webpage_url": "...", "title": "Song"}],
    "autoplay_enabled": false,
    "autoplay_genres": ["pop", "rock"],
    "source_provider": "youtube",
    "repeat_mode": "off"
  }
}
```

### 8.2 playlists.json (extended)

```json
{
  "guild_id": {
    "playlist_name": {
      "owner_id": 123456789,
      "tracks": [{"url": "...", "title": "Song", "duration": 240}],
      "visibility": "public",
      "description": "My favorite songs"
    }
  }
}
```

---

## 9. Implementation Phases

### Phase 1 — Lavalink & wavelink Foundation
- Rewrite `bot.py`: Lavalink node config, wavelink Pool connection, wavelink event listeners
- Rewrite `player.py`: Event-driven queue orchestrator, list-based queue, repeat modes, autoplay triggers
- Rewrite `cogs/music.py`: wavelink `Playable.search()` for multi-source, queue commands, `/source`
- Update `session.py`, `storage.py` schemas

### Phase 2 — Queue Management & Source Switching
- `/add`, `/remove`, `/move`, `/shuffle`, `/repeat`, `/clear`, paginated `/queue`
- `/source` command for multi-provider switching
- `/playlist edit` (visibility, description)

### Phase 3 — Filters & Audio Effects
- `cogs/filters.py` with wavelink 3.5 Filters API (equalizer, timescale, rotation)
- Bassboost (3 levels), nightcore, 8D, 10-band equalizer, filter_reset

### Phase 4 — Autoplay System
- `cogs/autoplay.py`: toggle, genre add/remove/clear/list
- Recommendation engine in `player.py._on_queue_empty()`

### Phase 5 — Interactive UI & Info
- Now-playing embed with `NowPlayingView` (5 persistent buttons)
- Progress bar updater (5-second intervals)
- `/info` dashboard, `/lyrics` with Genius API

### Phase 6 — Admin & Utilities
- `cogs/admin.py`: `/restart` (exit 42), `/kill` (exit 0), `/revoke` (blacklist)
- Shared `blacklist.py` module
- Docker Compose deployment (Lavalink + bot)
- systemd service for Linux

---

## 10. Mermaid Dependency Diagram

```mermaid
graph TD
    subgraph "Core Infrastructure"
        bot["bot.py - Entry Point"]
        player["player.py - Queue Orchestrator"]
        session["session.py - Session Storage"]
        storage["storage.py - Playlist Storage"]
        blacklist["blacklist.py - Shared Blacklist"]
    end

    subgraph "Cogs"
        music["cogs/music.py - Playback & Queue"]
        playlists["cogs/playlists.py - Playlist Management"]
        filters["cogs/filters.py - Audio Filters"]
        autoplay["cogs/autoplay.py - Autoplay"]
        admin["cogs/admin.py - Admin Commands"]
        lyrics["cogs/lyrics.py - Lyrics"]
        info["cogs/info.py - Dashboard"]
    end

    subgraph "External"
        lavalink["Lavalink Server (Java)"]
        wavelink["wavelink 3.5 Pool/Node"]
        genius["Genius API"]
        discord_gateway["Discord Gateway"]
    end

    wavelink --> lavalink
    bot --> wavelink
    bot --> player
    bot --> session
    bot --> storage
    bot --> blacklist
    player --> session
    player --> wavelink
    music --> player
    music --> session
    music --> wavelink
    playlists --> player
    playlists --> storage
    playlists --> wavelink
    filters --> player
    filters --> wavelink
    autoplay --> player
    autoplay --> session
    admin --> blacklist
    lyrics --> genius
    info --> player
    bot --> discord_gateway
```

---

## 11. Risks & Considerations

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Lavalink availability** | Bot cannot play audio | Support public relays + self-hosted; Docker Compose for easy setup |
| **wavelink API changes** | Future wavelink versions may break | Pin `wavelink>=3.5.0,<4.0.0` in requirements; abstract wavelink calls behind player.py |
| **Spotify source reliability** | Spotify may break without credentials | `/source` falls back to YouTube if Spotify fails; Spotify is optional |
| **Genius scraping fragility** | Genius HTML structure changes | Fallback extraction patterns; paginated view handles partial failures |
| **Discord rate limits** | Button spam could trigger rate limits | `interaction_check` guards; ephemeral responses for button feedback |
| **Session persistence conflicts** | Two processes writing same JSON | `asyncio.Lock` in session.py and storage.py; single-process design |
| **Queue desync on crash** | Queue saved but not current track | `persist()` called on every mutation; `_snapshot()` captures full state |
