# Copilot Instructions

## Project Overview

This repo provides a Docker image that runs [Ollama](https://ollama.com/) with Intel GPU acceleration. It builds on top of `ollama/ollama:latest` and installs Intel graphics drivers (OpenCL, Level Zero, Vulkan, VA-API) from the `kobuk-team/intel-graphics` PPA, enabling GPU-accelerated inference on Intel Arc and integrated GPUs.

## Build & Run

```bash
# Build the image
docker build -t ollama-intel .

# Run with Intel GPU device access
docker run --rm -it \
  --device /dev/dri \
  -p 11434:11434 \
  ollama-intel
```

## Key Conventions

- **Base image**: Always extend `ollama/ollama:latest` (not a specific version tag) so the image stays current with upstream Ollama.
- **GPU backend**: Vulkan is the chosen backend (`OLLAMA_VULKAN=1`). Do not add `OLLAMA_ROCM` or CUDA-related packages — those are for AMD/NVIDIA.
- **Driver source**: Intel GPU packages come exclusively from the `kobuk-team/intel-graphics` PPA (Ubuntu). Do not mix in packages from `intel.com` repos or `apt.repos.intel.com` unless intentional.
- **Layer hygiene**: All `apt-get` steps are chained in a single `RUN` and end with `rm -rf /var/lib/apt/lists/*` to keep the image lean. Maintain this pattern when adding packages.
- **No entrypoint override**: The base Ollama image defines the entrypoint; do not redefine it unless there is a specific reason.
