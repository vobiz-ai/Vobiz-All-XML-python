# Reference: Bare-metal AI voice agent on VobizXML Stream

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

```
Caller (Phone)
  <--PSTN--> Vobiz Cloud
    <--HTTP/WSS--> server.py  (FastAPI — port 8000)
      |                |
      |                +--> /answer, /sip, /test-*, /transfer-*
      |                     /trunk-webhook (SIP events)
      |
      <--WebSocket /ws--> agent.py  (CallSession in-process)
            |
            |--> Deepgram Nova-2  (real-time STT)
            |--> OpenAI GPT-4o-mini  (LLM + function calling)
            |--> OpenAI TTS-1  (speech synthesis)
            |--> Vobiz Call Transfer API  (live transfer / hangup)
```

**Local dev:** an ngrok tunnel is created automatically — no manual setup needed.
**Production:** `PUBLIC_URL` is set to the server's public address, and ngrok is
skipped entirely.

A single turn of conversation, in order:

1. Vobiz sends a `start` event on `/ws`. `CallSession` records `streamId` and
   `callId`, opens a Deepgram WebSocket, and plays a greeting.
2. Each `media` event carries a base64 mu-law frame. The session base64-decodes
   it and forwards the raw bytes straight to Deepgram — no transcoding on the
   inbound leg, because Deepgram is asked for `encoding=mulaw&sample_rate=8000`.
3. Deepgram returns interim and final transcripts. Finals are appended to a
   buffer and a 1.2-second silence timer is restarted; `UtteranceEnd` restarts
   it too. When the timer fires, the buffered text is one user turn.
4. If the agent is still speaking, a `clearAudio` event is sent first so the
   caller can interrupt — that is the barge-in path.
5. The turn goes to GPT-4o-mini with `tools=AGENT_TOOLS` and `tool_choice="auto"`.
   The model either replies with text or requests `transfer_call` / `end_call`.
6. Text replies go to OpenAI TTS as 24 kHz PCM, are resampled to 8 kHz,
   converted to mu-law, split into 160-byte frames, and sent as `playAudio`
   events, followed by a `checkpoint` so the server learns when playback ends.
7. Tool calls play an announcement, then POST to the Vobiz Call Transfer API to
   point the live A-leg at `/transfer-to-number` or `/agent-hangup`, which
   return `<Dial>` or `<Hangup>` XML.

## Architecture

| File | Responsibility |
|---|---|
| `server.py` | FastAPI application. Owns every HTTP webhook, the mode switch, the ngrok tunnel, the startup banner, and the `/ws` WebSocket endpoint that hosts the agent session in-process. |
| `agent.py` | `CallSession` — per-call state, Deepgram STT socket, LLM turn handling with function calling, OpenAI TTS, mu-law conversion and resampling, barge-in, and the Vobiz transfer/hangup API calls. |
| `make_call.py` | CLI that places an outbound call through the Vobiz REST API. Resolves the answer URL from `--answer-url`, `PUBLIC_URL`, or a running local server's `/health`, and prints the equivalent `curl`. |
| `generate_docs.py` | Compiles `DOCS.md` from the metadata for every example in the Vobiz XML Python series. |
| `DOCS.md` | Generated reference covering all the sibling XML examples. Regenerate with `python generate_docs.py` rather than editing by hand. |
| `Dockerfile` | `python:3.11-slim` image with `curl` for the container health check, dependencies installed from `requirements.txt`, port 8000 exposed, `CMD ["python", "server.py"]`. |
| `docker-compose.yml` | Single `vobiz-agent` service: builds the image, maps 8000, passes the environment through, `restart: unless-stopped`, and caps JSON log files at 10 MB × 3. |
| `ec2-setup.sh` | One-shot Ubuntu bootstrap — installs Docker and Compose, clones the repo, seeds `.env` from `.env.example`, and prints the remaining steps. |
| `requirements.txt` | Pinned dependencies: FastAPI, Uvicorn, `websockets`, `openai`, `deepgram-sdk`, `pyngrok`, `requests`, `python-dotenv`, `python-multipart`. |
| `.env.example` | Every environment variable the code reads, with placeholder values. |

```
├── server.py           # FastAPI HTTP server — webhooks, ngrok tunnel, WS handler
├── agent.py            # WebSocket AI agent — STT/LLM/TTS pipeline + function calling
├── make_call.py        # CLI to trigger outbound calls via Vobiz REST API
├── generate_docs.py    # Builds DOCS.md from the XML example series metadata
├── DOCS.md             # Generated docs for the whole XML example series
├── Dockerfile          # Docker image definition (python:3.11-slim)
├── docker-compose.yml  # Docker Compose service config
├── ec2-setup.sh        # One-command Ubuntu server bootstrap script
├── requirements.txt    # Pinned Python dependencies
├── .env.example        # All environment variables documented
├── .dockerignore
└── .gitignore
```

## Running it

```bash
source venv/bin/activate
python server.py
```

The startup banner shows the resolved public URL and every webhook path:

```
============================================================
  Vobiz Voice Agent Server

   Mode:           STREAM
   Public URL:     https://xxxx.ngrok-free.app
   Answer URL:     https://xxxx.ngrok-free.app/answer
   Hangup URL:     https://xxxx.ngrok-free.app/hangup
   Health:         https://xxxx.ngrok-free.app/health

   SIP Trunk Endpoints:
     /sip            -> Inbound URI  (Console → SIP → Inbound Trunks)
     /trunk-webhook  -> Webhook URL  (Console → SIP → Outbound Trunks)

============================================================
```

In `test` mode the banner also lists the `/test-*` endpoints.

**Make an outbound call:**

```bash
python make_call.py                              # calls TO_NUMBER from .env
python make_call.py --to +15550003333            # specific number
python make_call.py --from +15550001111          # override the caller ID
python make_call.py --curl                       # print curl, then place the call
python make_call.py --test-endpoint test-speak   # jump straight to a test endpoint
python make_call.py --answer-url https://example.ngrok-free.app/answer
```

`--test-endpoint` accepts `answer`, `test-speak`, `test-play`, `test-record`,
`test-dial`, `test-stream`, `test-wait`, `test-hangup`, and `test-gather-speech`.

**What you should observe.** Answering the call in `stream` mode, you hear
*"Hello! This is the Vobiz AI assistant. How can I help you today?"* and the log
prints `Stream started`, then `Deepgram STT WebSocket connected`, then alternating
`[STT Final]`, `LLM response:`, and `TTS audio generated: … bytes of mulaw` lines.
Interrupting the agent logs `Sent clearAudio (barge-in)`. Asking for a transfer
logs `Executing tool: transfer_call({…})` followed by `Transfer API response:`.

**Check health without a call:**

```bash
curl http://127.0.0.1:8000/health
# {"status":"healthy","ngrok_url":"…","public_url":"…","mode":"stream","production":false}
```

**Kill stale processes if the ports are busy:**

```bash
pkill -9 ngrok
lsof -ti:8000,8001 | xargs kill -9
```

## Deployment

The image is self-contained: `python:3.11-slim`, `curl` for the health check,
pinned dependencies, and `python server.py` as the entrypoint. Port **8000** is
the only port to expose — the WebSocket runs on `/ws` on the same port, so there
is nothing else to open.

**Build and run with Compose:**

```bash
cp .env.example .env
# edit .env — and set PUBLIC_URL to this server's public address
docker compose up -d --build
docker compose logs -f
curl http://localhost:8000/health
```

**Or with plain Docker**, passing the environment at run time rather than baking
it into the image:

```bash
docker build -t vobiz-agent .
docker run -d --name vobiz-agent -p 8000:8000 --env-file .env vobiz-agent
```

`PUBLIC_URL` is the variable that makes the difference between the two modes of
operation. Set it and the server skips ngrok, uses it verbatim for every action,
callback, and redirect URL, and derives the WebSocket URL from it — `https://`
becomes `wss://`, `http://` becomes `ws://`. Prefer an HTTPS address so the
media WebSocket is `wss://`.

Required in the container: `OPENAI_API_KEY`, `DEEPGRAM_API_KEY`, `VOBIZ_AUTH_ID`,
`VOBIZ_AUTH_TOKEN`, `FROM_NUMBER`, `TO_NUMBER`, `PUBLIC_URL`. Optional:
`SERVER_MODE`, `OPENAI_TTS_VOICE`, `AGENT_SYSTEM_PROMPT`, `DIAL_TEST_NUMBER`,
`TEST_AUDIO_URL`.

### Bootstrapping an Ubuntu server

`ec2-setup.sh` handles a fresh Ubuntu instance end to end.

```bash
# 1. Launch Ubuntu 24.04 (t2.micro is enough) and open ports 22 and 8000
# 2. SSH in
ssh -i <your-key>.pem ubuntu@<server-ip>

# 3. Install Docker, clone the repo, seed .env
curl -fsSL https://raw.githubusercontent.com/vobiz-ai/Vobiz-All-XML-python/main/ec2-setup.sh | bash

# 4. Fill in credentials and set the public address
nano /home/ubuntu/Vobiz-All-XML-python/.env
#    PUBLIC_URL=https://<your-server-hostname>

# 5. Start
cd /home/ubuntu/Vobiz-All-XML-python
newgrp docker
docker compose up -d --build

# 6. Verify
curl http://<server-ip>:8000/health
```

Then set the Answer URL in **Vobiz Console → Applications** to
`<PUBLIC_URL>/answer`.

**Update after a code change:**

```bash
ssh -i <your-key>.pem ubuntu@<server-ip> \
  'cd /home/ubuntu/Vobiz-All-XML-python && git pull && sudo docker compose up -d --build'
```

**Day-to-day commands:**

```bash
sudo docker compose logs -f                             # live logs
sudo docker compose restart                             # restart container
sudo docker compose down && sudo docker compose up -d   # full restart
```

## XML test pipeline

Set `SERVER_MODE=test` to activate the IVR test menu. Calling your number plays:

```
"Welcome to the Vobiz XML test suite.
 Press 1 to test Speak.     Press 2 to test Play.
 Press 3 to test Record.    Press 4 to test Dial transfer.
 Press 5 to test AI Stream. Press 6 to test Wait.
 Press 9 to repeat.         Press 0 to hang up."
```

Each option exercises a specific Vobiz XML element:

| Key | Endpoint | XML elements used |
|---|---|---|
| 1 | `/test-speak` | `<Speak>` (WOMAN/MAN, en-US/en-GB), `<Redirect>` |
| 2 | `/test-play` | `<Play loop="1">` (remote audio URL), `<Speak>`, `<Redirect>` |
| 3 | `/test-record` | `<Record>` (`maxLength="15"`, `playBeep`, `finishOnKey="*"`, `fileFormat="mp3"`), callback reads duration |
| 4 | `/test-dial` | `<Dial>`, `<Number>`, `callerId`, `timeout`, `timeLimit`, action and callback URLs |
| 5 | `/test-stream` | `<Stream bidirectional="true" streamTimeout="120">` (full AI conversation) |
| 6 | `/test-wait` | `<Wait length="3"/>` then `<Wait length="10" silence="true" minSilence="2000"/>` |
| 0 | `/test-hangup` | `<Speak>`, `<Hangup reason="rejected"/>` |
| Menu | `/answer` + `/menu-choice` | `<Gather inputType="dtmf" numDigits="1" executionTimeout="20">`, `<Redirect>` |
| — | `/test-gather-speech` | `<Gather inputType="speech" speechModel="phone_call" speechEndTimeout="3">` — not on the menu, reachable via `--test-endpoint` |

Jump directly to any test from the CLI:

```bash
python make_call.py --test-endpoint test-speak
python make_call.py --test-endpoint test-record
```

Every test endpoint logs the parameters Vobiz posts to it, which is the point of
the exercise — `/test-record-callback` logs `RecordUrl`, `RecordingDuration`,
`RecordingID`, and `RecordingEndReason`; `/test-dial-status` logs `DialStatus`,
`DialHangupCause`, `DialALegUUID`, and `DialBLegUUID`.

## LLM function calling

The AI agent has two tools it can invoke mid-conversation.

### `transfer_call`

Triggered when the caller says something like *"transfer me to +1 555 000 3333"*.

1. GPT detects intent and calls `transfer_call(phone_number="+15550003333")`.
2. The agent plays the announcement via TTS: *"Transferring your call now. Please hold."*
3. The agent POSTs to the Vobiz Transfer API at
   `POST /api/v1/Account/{auth_id}/Call/{call_uuid}/` with
   `{"legs": "aleg", "aleg_url": "<public-url>/transfer-to-number?number=…", "aleg_method": "POST"}`.
4. Vobiz interrupts the `<Stream>` and fetches `/transfer-to-number`.
5. That endpoint returns `<Speak>` plus `<Dial callerId="FROM_NUMBER"><Number>…</Number></Dial>`.
6. The caller is connected. `/transfer-complete` runs when the B-leg ends.

The `announcement` argument is optional; the tool falls back to
*"Transferring your call to &lt;number&gt;. Please hold."* If the API call fails,
the agent speaks an apology and the conversation continues.

### `end_call`

Triggered when the caller says *"goodbye"*, *"bye"*, *"I'm done"*, and similar.

1. GPT calls `end_call(goodbye_message="Goodbye! Have a great day!")`.
2. The agent plays the goodbye via TTS and waits two seconds for playback.
3. The agent points the same Transfer API at `<public-url>/agent-hangup`.
4. Vobiz fetches that endpoint and gets `<Speak>` followed by `<Hangup/>`.

Both tools need `VOBIZ_AUTH_ID` and `VOBIZ_AUTH_TOKEN`, and a resolvable public
URL. The agent resolves that URL from `NGROK_URL` if set, otherwise from the
local `/health` endpoint.

## SIP trunk integration

### Inbound URI — `/sip`

Configure in **Vobiz Console → SIP → Inbound Trunks → Inbound URI**:

```
https://<your-public-host>/sip
```

When a call arrives on the SIP trunk, Vobiz sends a request here and gets back
XML — the AI `<Stream>` or the IVR menu, depending on `SERVER_MODE`. The handler
accepts both POST and GET, and reads call parameters from the form body or the
query string, whichever is present.

### Trunk webhook — `/trunk-webhook`

Configure in **Vobiz Console → SIP → Outbound Trunks → Webhook URL**:

```
https://<your-public-host>/trunk-webhook
```

Events arrive as JSON (the handler falls back to form parsing). The response is
informational only and does not affect the call.

**`CallInitiated`** — fires on every outbound attempt:

```json
{
  "Event": "CallInitiated",
  "CallUUID": "uuid",
  "From": "+15550001111",
  "To": "+15550003333",
  "Allowed": true,
  "Reason": "",
  "TrunkID": "trunk-id",
  "Timestamp": "..."
}
```

A rejected attempt (`"Allowed": false`) is logged at warning level with the
`Reason`.

**`Hangup`** — fires when the call ends, with the CDR:

```json
{
  "Event": "Hangup",
  "Duration": 125,
  "Billsec": 120,
  "RingTime": 4,
  "Cost": 0.75,
  "Currency": "INR",
  "MOS": 4.2,
  "Jitter": 12
}
```

## Webhook reference

| Method | Endpoint | Trigger | Returns |
|---|---|---|---|
| POST | `/answer` | Call connects (stream mode) | `<Stream>` XML |
| POST | `/answer` | Call connects (test mode) | `<Gather>` IVR menu XML |
| POST, GET | `/sip` | Inbound SIP trunk call | `<Stream>` or IVR XML |
| POST | `/hangup` | Call ends | `200 OK` |
| POST | `/stream-status` | Stream lifecycle events | `200 OK` |
| POST, GET | `/trunk-webhook` | SIP trunk events (JSON) | `{"status":"received"}` |
| POST | `/menu-choice` | DTMF digit from Gather | `<Redirect>` XML |
| POST | `/test-speak` | Test 1 | `<Speak>` XML |
| POST | `/test-play` | Test 2 | `<Play>` XML |
| POST | `/test-record` | Test 3 | `<Record>` XML |
| POST | `/test-record-callback` | Record action URL | `<Speak>` + duration, `<Redirect>` |
| POST | `/test-record-result` | Recording file ready | `200 OK` |
| POST | `/test-dial` | Test 4 | `<Dial>` XML |
| POST | `/test-dial-status` | Dial action URL | `<Speak>` + status, `<Redirect>` |
| POST | `/test-dial-events` | Real-time dial events | `200 OK` |
| POST | `/test-stream` | Test 5 | `<Stream>` XML |
| POST | `/test-wait` | Test 6 | `<Wait>` XML |
| POST | `/test-hangup` | Test 0 | `<Hangup>` XML |
| POST | `/test-gather-speech` | Speech Gather demo | `<Gather inputType="speech">` XML |
| POST | `/test-gather-speech-result` | Speech Gather result | `<Speak>` + transcript, `<Redirect>` |
| POST | `/transfer-to-number` | Agent-triggered transfer | `<Dial>` XML |
| POST | `/transfer-complete` | Transfer ended | `<Hangup>` or menu redirect |
| POST | `/transfer-events` | Real-time transfer events | `200 OK` |
| POST | `/agent-hangup` | Agent-triggered hangup | `<Hangup>` XML |
| GET | `/health` | Health check / auto-discovery | JSON |
| WS | `/ws` | Vobiz audio stream | Direct `CallSession` handler |

## WebSocket event protocol

### Events from Vobiz to the agent

```json
{ "event": "start",       "streamId": "s-123", "callId": "c-456" }
{ "event": "media",       "media": { "payload": "<base64-mulaw>", "track": "inbound" } }
{ "event": "playedStream","name": "response-3" }
{ "event": "clearedAudio","streamId": "s-123" }
{ "event": "stop",        "streamId": "s-123" }
```

On `start`, the agent reads the call identifier from `callId`, `start.callId`,
`start.callUUID`, or `CallUUID` — whichever the platform sends — because that
identifier is what the Transfer API needs later.

### Commands from the agent to Vobiz

```json
{ "event": "playAudio",  "media": { "contentType": "audio/x-mulaw", "sampleRate": 8000, "payload": "<base64>" } }
{ "event": "clearAudio", "streamId": "s-123" }
{ "event": "checkpoint", "streamId": "s-123", "name": "response-3" }
```

`checkpoint` is sent after the last audio frame of a reply. Vobiz echoes it back
as `playedStream` with the same `name` once playback finishes, which is how the
agent knows it has stopped speaking and clears `is_playing`.

## Audio engineering

### Outbound pipeline: OpenAI TTS to Vobiz

```
OpenAI TTS-1 (PCM 16-bit, 24kHz)
  → resample_linear(24000 → 8000)    3:1 ratio, linear interpolation
  → pcm16_to_mulaw()                 logarithmic 16-bit → 8-bit compression
  → chunk into 160-byte frames       20ms @ 8kHz mono
  → base64 encode
  → playAudio WebSocket event → Vobiz → Caller
```

### Inbound pipeline: Vobiz to Deepgram

Inbound audio needs no conversion at all. Deepgram is opened with
`encoding=mulaw&sample_rate=8000&channels=1`, so the base64-decoded frame from
Vobiz is forwarded byte for byte. The socket also enables `interim_results`,
`vad_events`, `utterance_end_ms=1000`, and `endpointing=300`.

Vobiz uses **G.711 mu-law (PCMU)** — the global telephony standard. Mu-law uses
a logarithmic scale that prioritizes the amplitude range of human speech,
halving bandwidth against linear 16-bit PCM while maintaining perceptual quality
on voice calls.
