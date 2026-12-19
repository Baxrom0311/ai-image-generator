# AI Booth

Photobooth web app: take a shot, have Gemini restyle it, then collect the result
from a gallery via QR code. Runs entirely on one box with a local SQLite store.

[![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)](package.json)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](package.json)
[![Gemini](https://img.shields.io/badge/Gemini-@google%2Fgenai-4285F4?logo=google&logoColor=white)](app/api/generate/route.ts)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Routes

| Endpoint | What it does |
|---|---|
| `POST /api/generate` | Generates an image from the prompt and the captured frame |
| `GET  /api/image/[id]` | Serves a stored image |
| `GET  /api/photos` | Gallery listing |
| `POST /api/chat` | Conversational prompt refinement |
| `POST /api/transcribe` | Speech → text, so a visitor can talk instead of type |
| `POST /api/speak` | Text → speech for the booth's voice prompts |

`components/Booth.tsx` drives the capture flow and `components/Keyboard.tsx` is an
on-screen keyboard for touch-only kiosk hardware. Photos are stored with
`better-sqlite3` in `data/photobooth.db`; `qrcode.react` renders the pickup code.

## Run

```bash
cp .env.example .env.local     # add the Gemini API key
npm ci
npm run dev                    # http://localhost:3000
```

A service worker (`public/sw.js`) and `manifest.json` are included so the booth can
be installed full-screen on a tablet.

## License

MIT — see [LICENSE](LICENSE).
