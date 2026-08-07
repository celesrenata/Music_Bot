# HelloDJ — Kube Deployment Plan

## Architecture Overview

The Music Bot is a Discord voice bot that uses **discord.py** + **wavelink** for audio playback.
It communicates with **Lavalink** (a standalone audio server) over a local TCP connection.

### Deployment Model

```
┌─────────────────────────────────────────────────┐
│  Pod: hellodj                                    │
│                                                   │
│  ┌─────────────┐    localhost:2333   ┌──────────┐ │
│  │  bot         │ ──────────────────→│ lavalink │ │
│  │  (python)    │                    │  (java)  │ │
│  └─────────────┘                    └──────────┘ │
│                                                   │
│  PVC: /app/data (sessions.json, playlists.json)   │
│  ConfigMap: lavalink config (application.yml)     │
│  Secret: DISCORD_TOKEN, SPOTIFY creds             │
└─────────────────────────────────────────────────┘
```

- **Bot container** — built from the existing Dockerfile, pushed to Harbor
- **Lavalink sidecar** — uses `ghcr.io/lavalink-devs/lavalink:latest` (official image)
- **Shared PVC** — mounted at `/app/data` for JSON persistence (sessions + playlists)
- **ConfigMap** — Lavalink `application.yml` injected into the sidecar
- **Secret** — `DISCORD_TOKEN` (required), `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` (optional), `GENIUS_API_KEY` (optional)

### Registry

- Harbor at `registry.celestium.life`
- Bot image: `registry.celestium.life/hellodj/bot:<sha>` and `:latest`
- Login: `admin` / `St0nks0racl3!` (from Harbor deploy script)

---

## Files to Create

All paths relative to `~/sources/kube/HelloDJ/`

### 1. `docker/Dockerfile`

Content identical to the existing [`Dockerfile`](/home/celes/sources/celesrenata/Music_Bot/Dockerfile) — copies the source, installs `ffmpeg`, runs `bot.py`.

### 2. `deployment.yaml`

Two containers in a single pod:

**Container: bot**
- Image: `registry.celestium.life/hellodj/bot:dev` (tag replaced by runmefirst.sh)
- Env: `DISCORD_TOKEN` from secret, `LAVALINK_HOST=localhost`, `LAVALINK_PORT=2333`, `LAVALINK_PASSWORD=youshallnotpass`
- Optional: `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `GENIUS_API_KEY`
- Volume mount: `/app/data` from PVC

**Container: lavalink**
- Image: `ghcr.io/lavalink-devs/lavalink:latest`
- Port: `2333`
- ConfigMap mount: `lavalink-config` at `/opt/lavalink/application.yml`
- No persistence needed (Lavalink state is ephemeral)

### 3. `service.yaml`

Minimal ClusterIP service — not strictly needed for Discord (outbound only) but useful for health checks.

### 4. `pvc.yaml`

PVC for bot data. 1Gi NFS-backed PVC mirroring the whisper pattern.

### 5. `configmap.yaml`

The Lavalink `application.yml` config from the bot's lavalink directory, as a ConfigMap.

### 6. `runmefirst.sh`

Follows the **dcos pattern** (build + push + kubectl apply):

1. Read secrets from `~/sources/kube/HelloDJ/*.secret` files
2. `docker login registry.celestium.life -u admin --password-stdin`
3. `docker build` bot image → tag with SHA
4. `docker push` to Harbor
5. Create namespace `hellodj-service` with Helm labels
6. Create ConfigMap from lavalink config
7. Create Secrets
8. Apply PVC, Service, Deployment (with SHA tag injection)
9. Rolling restart + wait for pods

### 7. `runmelast.sh`

Follows the **dcos/stonks-oracle teardown pattern**:

1. Delete deployments, services
2. Delete secrets, configmaps
3. Delete PVCs
4. Preserve namespace

### 8. Local Secret Files (not committed, created by user)

- `discord.token` — bot token
- `discord.appid` — Application ID: 1534778518137995325
- `discord.pubkey` — Public Key: c508d778c4ae03b78b45fcc6187bef6d281887ebeb0554d5999c8cc11805aae4
- `spotify.id` — optional Spotify client ID
- `spotify.secret` — optional Spotify client secret
- `genius.key` — optional Genius API key

---

## Deployment Flow

```
User creates secret files →
  bash runmefirst.sh
    
    [1/8] Read secrets
    [2/8] Docker login to Harbor
    [3/8] Build bot image (docker build)
    [4/8] Push to registry.celestium.life/hellodj/bot:<sha>
    [5/8] Create namespace hellodj-service
    [6/8] Create ConfigMap + Secrets
    [7/8] Apply PVC, Service, Deployment
    [8/8] Rolling restart + verify pods

  → Bot is running with Lavalink sidecar
  → Discord slash commands synced
  → Queue persistence on PVC
```

---

## Mermaid Diagram

```mermaid
flowchart LR
  subgraph Harbor [registry.celestium.life]
    BOT_IMAGE["hellodj/bot:sha"]
  end

  subgraph K8s [hellodj-service namespace]
    POD["Pod: hellodj"]
    BOT["Container: bot<br/>discord.py + wavelink"]
    LL["Container: lavalink<br/>audio streaming"]
    PVC["PVC: /app/data<br/>sessions + playlists"]
    CM["ConfigMap: lavalink config"]
    SEC["Secret: DISCORD_TOKEN"]
  end

  subgraph Discord
    GW["Discord Gateway"]
    API["Discord API"]
  end

  Harbor -->|docker push| BOT_IMAGE
  BOT_IMAGE -->|imagePull| BOT
  BOT -->|wavelink localhost:2333| LL
  BOT -->|persistence| PVC
  LL -->|config| CM
  BOT -->|token| SEC
  BOT <-->|websocket| GW
  BOT <-->|REST| API
```

---

## Implementation Order

1. Create `~/sources/kube/HelloDJ/` directory
2. Create `docker/Dockerfile` (copy from Music_Bot)
3. Create `deployment.yaml` (bot + lavalink sidecar)
4. Create `service.yaml`
5. Create `pvc.yaml`
6. Create `configmap.yaml`
7. Create `runmefirst.sh`
8. Create `runmelast.sh`
9. User runs `runmefirst.sh` to deploy
