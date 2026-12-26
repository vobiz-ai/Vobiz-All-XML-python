# Bare-metal AI voice agent on VobizXML Stream

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-all-xml)

Build a real-time AI voice agent on Vobiz with only the VobizXML `<Stream>` element and your own code: no LiveKit, no Pipecat and no other SDK between the call and your models.

**Built with:** Python, VobizXML `<Stream>`, the Vobiz stream WebSocket protocol, Deepgram streaming speech-to-text, OpenAI `gpt-4o-mini` and `tts-1`

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="Vobiz fetches /answer, your server returns Stream XML, and the call audio flows over a WebSocket through Deepgram, OpenAI and back to the caller.">
</picture>

1. A call reaches your Vobiz number, or `make_call.py` places one.
2. The phone network delivers the call to Vobiz.
3. Vobiz fetches `/answer` and then streams the call audio to `/ws` as base64 μ-law frames. The server sends them to Deepgram's streaming speech-to-text.
4. The transcript goes to `gpt-4o-mini`; the reply is turned into speech with OpenAI `tts-1`, encoded and sent back over the WebSocket, and Vobiz plays it. The model can also call `transfer_call` or `end_call`.

The answer XML is the only Vobiz-specific part of the pipeline:

```xml
<Response>
    <Stream bidirectional="true" keepCallAlive="true"
            contentType="audio/x-mulaw;rate=8000"
            statusCallbackUrl="https://your-server.com/stream-status"
            statusCallbackMethod="POST">
        wss://your-server.com/ws
    </Stream>
</Response>
```

Use this when you want the most control over latency and audio. For a quicker start, use a LiveKit or Pipecat example. To connect a SIP trunk, set its inbound URI to `/sip` and the outbound trunk webhook to `/trunk-webhook`.

## Before you start

- Python 3.9 or newer.
- A Vobiz account with a phone number (DID).
- An OpenAI API key and a Deepgram API key.
- A public HTTPS URL for your server. Locally, the app opens an [ngrok](https://ngrok.com) tunnel for you; in production, set `PUBLIC_URL`.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Vobiz-All-XML-python.git
cd Vobiz-All-XML-python
```

### 2. Install the dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Leave `PUBLIC_URL` empty to use ngrok locally.

### 4. Start the server

```bash
python server.py
```

The banner prints the server's public URL, including the **Answer URL** and **Hangup URL**.

### 5. In the Vobiz console: point your number at the server

Create a [voice application](https://console.vobiz.ai/app/voice/applications) with the printed **Answer URL** and **Hangup URL**, both `POST`, then attach your number to it.

### 6. Place a test call

```bash
python make_call.py
```

It calls `TO_NUMBER` unless you pass `--to`.

### 7. Test it

Answer the call and talk: the agent replies within a sentence or two. Ask to be transferred or say goodbye, and the model calls `transfer_call` or `end_call`. To test each VobizXML element instead, set `SERVER_MODE=test` and call your number for the test menu.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `OPENAI_API_KEY` | Yes | None | Used for `gpt-4o-mini` and `tts-1`. |
| `DEEPGRAM_API_KEY` | Yes | None | Deepgram key for streaming speech-to-text. |
| `VOBIZ_AUTH_ID` | Yes | None | Your Vobiz Auth ID, sent as `X-Auth-ID` to place calls. |
| `VOBIZ_AUTH_TOKEN` | Yes | None | Your Vobiz Auth Token, sent as `X-Auth-Token`. Keep it out of version control. |
| `FROM_NUMBER` | Yes | None | Your Vobiz number: caller ID for outbound calls and transfers. |
| `TO_NUMBER` | Yes | None | Number `make_call.py` calls when you don't pass `--to`. |
| `SERVER_MODE` | No | `stream` | `stream` runs the AI agent; `test` runs the VobizXML test menu. |
| `AGENT_SYSTEM_PROMPT` | No | A short assistant prompt | The agent's instructions. |
| `OPENAI_TTS_VOICE` | No | `alloy` | `alloy`, `echo`, `fable`, `onyx`, `nova` or `shimmer`. |
| `DIAL_TEST_NUMBER` | No | None | Transfer target for the `<Dial>` test in test mode. |
| `TEST_AUDIO_URL` | No | A short beep | Audio played by the `<Play>` test in test mode. |
| `HTTP_PORT` | No | `8000` | Port the server listens on, and the port ngrok tunnels to. |
| `PUBLIC_URL` | No | Empty | Your server's public HTTPS URL. When set, ngrok is skipped and every callback URL is built from it. |
| `NGROK_AUTH_TOKEN` | No | Empty | ngrok auth token for local development. Without it, ngrok opens a short-lived anonymous tunnel. |
| `AGENT_WS_PORT` | No | `8001` | Port for `agent.py` when you run it on its own. Under `server.py` the agent runs on `/ws`. |
| `NGROK_URL` | No | Empty | Public URL for `agent.py` when you run it on its own. Without it, `agent.py` asks the server for the URL. |

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/answer` | The **Answer URL**. Returns `<Stream>` XML in `stream` mode, or the test menu in `test` mode. |
| POST | `/hangup` | The **Hangup URL**. |
| WS | `/ws` | The media stream the agent runs on. |
| POST | `/stream-status` | Stream status callbacks. |
| GET, POST | `/sip` | Inbound URI for a SIP trunk. |
| GET, POST | `/trunk-webhook` | Outbound SIP trunk webhook. |
| GET | `/health` | Health check. |

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `Address already in use` on startup | A previous run or a stale ngrok process still holds port 8000 or 8001 | `pkill -9 ngrok && lsof -ti:8000,8001 \| xargs kill -9` |
| `Failed to setup ngrok: … ERR_NGROK_334` then exit | An ngrok agent session is already online for that token | `pkill -9 ngrok && python server.py`. The code already retries `ngrok.connect` with `pooling_enabled=True` first. |
| Call connects but you hear nothing | The Answer URL in the Vobiz console still points at a previous ngrok URL — it changes on every restart | Read the new URL from the startup banner or `curl /health`, and update the console. Set `PUBLIC_URL` on a server to make the URL stable. |
| `Deepgram connection error` in the log, agent never responds | `DEEPGRAM_API_KEY` is missing, wrong, or out of credit | Check the key. The greeting still plays because it does not depend on STT, which is the usual clue. |
| `OpenAI TTS error` or `OpenAI TTS returned empty audio` | `OPENAI_API_KEY` is invalid, rate-limited, or out of quota | Check the key and account balance; `generate_tts_audio` returns empty bytes and nothing is played. |
| Test 4 speaks *"No test phone number configured"* | `DIAL_TEST_NUMBER` is not set | Add `DIAL_TEST_NUMBER=+15550003333` to `.env` and restart. |
| Dial test ends with `ORIGINATOR_CANCEL` | The `callerId` is not a DID owned by your account, or the balance is insufficient | Verify `FROM_NUMBER` is your Vobiz DID in E.164 and that the account is funded. |
| `Cannot transfer: VOBIZ_AUTH_ID/TOKEN not set` | The agent process cannot see the Vobiz credentials | Confirm they are in `.env`, or passed through `environment:`/`--env-file` in Docker. |
| `Cannot transfer: ngrok URL not available` | The agent could not resolve the public URL from `/health` | Set `PUBLIC_URL` (or `NGROK_URL`), and check `HTTP_PORT` matches the port the server actually bound. |
| Transfer never fires despite the caller asking | The model did not select the tool | Look for `Executing tool: transfer_call` in the log. If it is absent, make `AGENT_SYSTEM_PROMPT` more explicit about when to transfer. |
| `make_call.py` exits with *"Could not connect to server.py"* | No local server is running and `PUBLIC_URL` is empty | Start `server.py` first, set `PUBLIC_URL`, or pass `--answer-url` explicitly. |
| Agent replies feel slow (roughly 2–3 s) | The turn only starts after a fixed 1.2 s silence window in `_process_after_silence` | Lower the `asyncio.sleep(1.2)` in `agent.py` to around `0.8` — shorter windows respond faster but cut off slower speakers. |
| Caller cannot interrupt the agent | `streamId` was never captured, so `clearAudio` is skipped | Check the `Stream started — streamId=…` log line; a missing ID means the `start` event did not carry one. |
| Container restarts in a loop and `/health` is unhealthy | A required key is missing, so the process exits before Uvicorn binds | `docker compose logs -f` and check the first traceback; the health check probes `http://localhost:8000/health` every 30 s. |
| Vobiz cannot open the media WebSocket | `PUBLIC_URL` is an `http://` address, so the stream URL becomes `ws://` and may be blocked | Put the service behind HTTPS and set `PUBLIC_URL` to the `https://` address so the URL resolves to `wss://`. |

## Before you go to production

- **The `.env` file holds four sets of credentials** — OpenAI, Deepgram, and the
  Vobiz Auth ID and Token. `.gitignore` excludes `.env` and `.env.*` while
  keeping `.env.example`; keep it that way and never commit a filled-in file.
- **The Dockerfile copies `.env*` into the image** for convenience during local
  builds. Any image built that way contains your keys — do not push it to a
  shared registry. For anything beyond your own machine, build without a `.env`
  present and inject the values at run time with `--env-file` or the Compose
  `environment:` block.
- **The webhook endpoints are unauthenticated.** `/answer`, `/sip`,
  `/menu-choice`, `/trunk-webhook`, and every `/test-*` endpoint will answer any
  caller that finds them, and `/transfer-to-number` takes its destination from a
  query parameter. Before exposing the service beyond a demo, restrict inbound
  traffic to Vobiz source addresses at the firewall or add a shared secret to the
  callback URLs.
- **Run it over TLS.** Media frames and transcripts cross the `/ws` socket in the
  clear on a plain `ws://` connection. Terminate HTTPS in front of the container
  and set `PUBLIC_URL` to the `https://` address so the derived URL is `wss://`.
- **Call audio leaves your infrastructure.** Inbound audio goes to Deepgram and
  reply text goes to OpenAI. If you handle regulated or personal data, check that
  against your own data-processing obligations and your providers' terms.
- **Recordings are hosted by the platform.** Test 3 writes a recording and the
  callback receives a `RecordUrl`. Treat those URLs as sensitive and do not paste
  them into logs you share.
- **Logs are verbose by design.** Caller numbers, transcripts, and full XML bodies
  are written at INFO level, which is what makes this a good learning tool and a
  poor default for a production log sink. Lower the level or filter the fields
  before shipping logs anywhere shared.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-all-xml)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Pipecat voice agent on Vobiz audio streams](https://github.com/vobiz-ai/Vobiz-X-Pipecat): the same streaming approach with a Pipecat pipeline.
- [Bun WebSocket server for Vobiz call audio](https://www.vobiz.ai/docs/examples/vobiz-bun-media-stream): a minimal WebSocket media server in Bun.
- [LiveKit all-in-one voice agent for Vobiz](https://github.com/vobiz-ai/Livekit-Vobiz-All-feature-Example): a LiveKit agent over SIP instead of a stream.
- [Stream events: the WebSocket message flow](https://www.vobiz.ai/docs/xml/stream/stream-events): every event on the stream.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Vobiz-All-XML-python/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
