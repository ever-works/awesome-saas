## Overview

Vexa is an open-source meeting-bot-API server that joins Google Meet, Microsoft Teams, and Zoom calls (Jitsi offline-proven, live validation pending) and streams speaker-attributed transcripts in real time. Captured meetings compile into a Markdown knowledge base (an Open Knowledge Format kg/ bundle) in a git repo, which sandboxed agents read and write. The platform is Apache-2.0 licensed and built for air-gapped, regulated enterprise deployments.

## Deployment Options

- **Hosted service**: Sign in at vexa.ai/signin, get an API key, and send bots via https://api.cloud.vexa.ai. New accounts receive $2 of free bot credit (no card required), approximately 6 hours of bot time at $0.30/hr.
- **Self-hosted**: Full Docker Compose stack (`make all`) or single-container all-in-one (`make lite`) on Linux (Ubuntu 24.04) or Mac with Docker Desktop. Kubernetes/OpenShift deployment via Helm chart in `deploy/helm` with `RUNTIME_BACKEND=k8s`.
- **Air-gapped**: Fully offline deployment with your own models and infrastructure; nothing phones home.

## Key Features

- Real-time bot joining for Google Meet, Microsoft Teams, Zoom, and Jitsi
- Speaker-attributed real-time transcription (Whisper-based; attribution ~93-96% under heavy crosstalk)
- Standalone Meetings API (send bot, fetch transcripts, list bots, stop bots, list recordings)
- Sandboxed agent runtime (Docker, process, or Kubernetes backend) for chat, routines, events, and invocations
- Markdown workspace / knowledge base compiled from meetings (Open Knowledge Format kg/ bundle)
- Agent capabilities: chat, cron routines, event triggers (e.g., email triage), one-shot invocations
- Calendar sync (ICS) with planned meetings and scheduled auto-join
- Shared workspaces and shared meetings with real-time feed
- Bring your own LLM endpoint; no inference leaves your network
- Recordings to your own object storage (S3; versitygw in Lite and Compose)
- MCP endpoint at /mcp for agent clients

## API Reference

Authenticated with `X-API-Key`. Self-host base URL: `http://localhost:18056`; hosted base URL: `https://api.cloud.vexa.ai`.

### Meetings API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /bots | Send a bot into a meeting |
| GET | /transcripts/{platform}/{native_meeting_id} | Fetch real-time transcript |
| GET | /bots/status | List running bots |
| DELETE | /bots/{platform}/{native_meeting_id} | Stop / remove the bot |
| GET | /meetings · /recordings | List meetings; list recordings |

### Agent API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /agent/chat | Chat over workspace (streams SSE) |
| POST | /agent/invocations | Dispatch a one-shot agent |
| POST | /agent/routines | Create scheduled (cron) agent routine |
| POST | /agent/events | Fire integration event to dispatch agent |
| GET | /agent/workspace/tree · /agent/workspace/file | Browse and read Markdown workspace |

Supported platforms: `google_meet`, `teams`, `zoom`, `jitsi`.

## Pricing

- **Hosted**: $0.30/hr bot time; new accounts get $2 free credit (~6 hours), no card required.
- **Self-hosted**: Free and open source under Apache-2.0; you pay only for your own infrastructure.

## License

Apache-2.0. Repository: https://github.com/vexa-ai/vexa

## Documentation

- Official docs: https://docs.vexa.ai
- Status page: mirrored in the repository
- Discord: https://discord.gg/Ga9duGkVz9

## Listed in

- [Awesome AI Meeting Assistants](https://meeting-assistants.ever.works/item/vexa)
