# Ollama with Intel GPU Support

A Docker image that runs [Ollama](https://ollama.com/) with hardware-accelerated inference on Intel GPUs (Arc, Iris Xe, and integrated graphics).

## How it works

Builds on top of `ollama/ollama:latest` and installs Intel graphics drivers from the [`kobuk-team/intel-graphics`](https://launchpad.net/~kobuk-team/+archive/ubuntu/intel-graphics) PPA:

- **Level Zero** — low-level GPU compute runtime
- **OpenCL** — GPU compute via Intel ICD
- **Vulkan** — GPU rendering/compute backend used by Ollama (`OLLAMA_VULKAN=1`)
- **VA-API / VPL** — media acceleration drivers

## Requirements

- Docker
- A Linux host with an Intel GPU (Arc, Iris Xe, or Intel integrated graphics)
- `/dev/dri` devices available on the host

## Usage

### Build

```bash
docker build -t ollama-intel .
```

### Run

```bash
docker run --rm -it \
  --device /dev/dri \
  -p 11434:11434 \
  ollama-intel
```

Then pull and run a model:

```bash
# In another terminal
docker exec -it <container_id> ollama run llama3.2
```

Or use the REST API:

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2",
  "prompt": "Hello!"
}'
```

### Verify GPU is detected

```bash
docker run --rm --device /dev/dri ollama-intel clinfo | grep -i "device name"
```

## License

MIT
