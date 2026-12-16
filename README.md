# Media Extraction API

A self-hosted REST API for extracting and downloading media from YouTube, TikTok, Instagram, Twitter/X, Facebook, Reddit, Bilibili, SoundCloud, and Xiaohongshu — with playlist support, subtitles, rich metadata, and organized auto-download to disk.

<!-- TODO(demo): add screenshot/GIF of Swagger UI (/api-docs) or a sample request/response here -->

## Features

- **9 platforms** — video, audio, playlists, and metadata (see the support matrix below).
- **High quality** — up to 8K/HDR where available; H.264, AV1, and VP9 codecs.
- **Auto-download mode** — files saved server-side in an organized `downloads/<platform>/<author>/` tree.
- **Subtitles & metadata** — captions, titles, descriptions, and thumbnails.
- **Production basics** — rate limiting (optional Redis-backed), request timeouts, CORS, input validation, session support for authenticated content, and cluster mode for multiple instances.
- **Swagger UI** at `/api-docs`, health check at `/health`.

## Tech Stack

Node.js ≥ 18 (ES modules) · Express 4 · Puppeteer (+ stealth) · youtubei.js · FFmpeg (static) · Zod · Pino · Swagger

## Getting Started

```bash
git clone https://github.com/thang1834/Media-Extraction.git
cd Media-Extraction
npm install
cp env.example .env   # set API_URL and API_PORT at minimum
npm start
```

The API listens on `http://localhost:9000` by default.

```bash
curl -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ", "videoQuality": "1080"}'
```

Add `"downloadMode": "auto"` to save files on the server instead of returning tunnel URLs.

## Supported Services

| Service | Video | Audio | Playlists | Metadata |
|---|:---:|:---:|:---:|:---:|
| YouTube | ✅ | ✅ | ✅ | ✅ |
| TikTok | ✅ | ✅ | ✅ | — |
| Instagram | ✅ | ✅ | ✅ | — |
| Twitter/X | ✅ | ✅ | ✅ | — |
| Facebook | ✅ | — | — | — |
| Reddit | ✅ | ✅ | — | — |
| Bilibili | ✅ | ✅ | — | — |
| SoundCloud | — | ✅ | — | ✅ |
| Xiaohongshu | ✅ | ✅ | ✅ | — |

## Configuration

Key variables in `.env` (full reference in `docs/`):

```ini
API_URL=http://localhost:9000
API_PORT=9000
REQUEST_TIMEOUT=120000     # ms
TUNNEL_LIFESPAN=600        # seconds a tunnel URL stays valid
API_INSTANCE_COUNT=1       # cluster instances
API_REDIS_URL=             # optional, for distributed rate limiting
```

## Architecture

```
src/
├── core/         # Express app, middleware, rate limiting
├── processing/   # Per-platform extraction handlers
├── util/         # Shared utilities
└── api.js        # Entry point
docs/             # Getting started, API reference, configuration, services
```

Requests are validated with Zod, dispatched to a platform handler, and answered with direct/tunnel URLs or written to `downloads/` in auto mode. Full documentation lives in [`docs/`](docs/).

## License

AGPL-3.0, as declared in `package.json` — add the full `LICENSE` file so GitHub detects it.

> For personal and educational use. Respect each platform's terms of service and the rights of content owners.

## Author

**Thang Duc Nguyen** — [github.com/thang1834](https://github.com/thang1834)
