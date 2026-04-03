# localWhisper

A GPU-accelerated, OpenAI-compatible speech-to-text server built on [faster-whisper-server](https://github.com/fedirz/faster-whisper-server). Exposes a drop-in replacement for the OpenAI `/v1/audio/transcriptions` endpoint, suitable for use with any client that supports a custom STT provider.

## Requirements

- Docker with the NVIDIA Container Toolkit (`nvidia-docker2`)
- An NVIDIA GPU with CUDA support

## Quick Start

```bash
cp .env.example .env   # edit as needed
docker compose up -d
```

The API will be available at `http://<HOST>:<PORT>/v1`.

## Configuration

All settings live in `.env`. Docker Compose reads this file automatically.

| Variable | Default | Description |
|---|---|---|
| `HOST` | `0.0.0.0` | IP address to bind (use a specific LAN IP to restrict access) |
| `PORT` | `8028` | Host port exposed on the network |
| `WHISPER_MODEL` | `deepdml/faster-whisper-large-v3-turbo-ct2` | HuggingFace model ID to load |
| `WHISPER_DEVICE` | `cuda` | Inference device (`cuda` or `cpu`) |
| `WHISPER_COMPUTE_TYPE` | `float16` | CTranslate2 precision (`float16`, `int8`, `float32`) |

### Example `.env`

```dotenv
HOST=172.16.1.222
PORT=8028
WHISPER_MODEL=deepdml/faster-whisper-large-v3-turbo-ct2
WHISPER_DEVICE=cuda
WHISPER_COMPUTE_TYPE=float16
```

On first start the model is downloaded from HuggingFace and cached in a Docker volume (`huggingface_cache`). Subsequent restarts load from cache.

## API Usage

The server implements the OpenAI audio transcription API. Any OpenAI-compatible client works without modification.

### Transcribe a file

```bash
curl -X POST http://172.16.1.222:8028/v1/audio/transcriptions \
  -F "file=@audio.wav" \
  -F "model=deepdml/faster-whisper-large-v3-turbo-ct2"
```

```json
{"text": "Hello, this is a transcription."}
```

### List available models

```bash
curl http://172.16.1.222:8028/v1/models
```

### Authentication

No API key is required. If your client requires a non-empty key, use any placeholder string (e.g. `cant-be-empty`).

## Custom AI Voice Model Form

For apps with a "Custom AI Voice Model" configuration screen:

| Field | Value |
|---|---|
| Name | `Local Whisper (Turbo)` |
| Provider Name | `openai` |
| Model ID | `deepdml/faster-whisper-large-v3-turbo-ct2` |
| API URL | `http://172.16.1.222:8028/v1` |
| API Key | *(any non-empty string)* |

## Model Selection

The default model is `deepdml/faster-whisper-large-v3-turbo-ct2` — the CTranslate2 conversion of OpenAI's `whisper-large-v3-turbo`. It offers near-`large-v3` quality at roughly 8x the speed.

Any [faster-whisper-compatible HuggingFace model](https://huggingface.co/models?search=faster-whisper) can be used by changing `WHISPER_MODEL` in `.env` and restarting the container.

| Model | Quality | Speed | VRAM |
|---|---|---|---|
| `deepdml/faster-whisper-large-v3-turbo-ct2` | Very High | Fast | ~3 GB |
| `Systran/faster-whisper-large-v3` | Highest | Moderate | ~6 GB |
| `Systran/faster-whisper-medium` | High | Faster | ~2 GB |
| `Systran/faster-whisper-small` | Good | Fastest | ~1 GB |

## Management

```bash
# Start
docker compose up -d

# Stop
docker compose down

# View logs
docker compose logs -f

# Restart after .env changes
docker compose up -d
```
