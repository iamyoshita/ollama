# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Ollama is a Go application for running LLMs locally. It consists of a single server binary (HTTP API on port 11434) with native C/C++ inference backends compiled via CMake. See `docs/development.md` for full build/run instructions.

### Building & Running

- **Dev server**: `go run . serve` starts the API server on `localhost:11434`.
- **Native libraries**: `CC=gcc CXX=g++ cmake -B build && cmake --build build -j$(nproc)` builds CPU inference backends into `build/lib/ollama/`. The `CC=gcc CXX=g++` flags are required because the default Clang on this VM selects GCC 14 headers but only GCC 13 dev libs are installed, causing linker failures.
- Without the CMake-built native libraries, `go run . serve` still works but uses CPU-only fallback without optimized SIMD variants.

### Testing

- **Unit tests**: `GOEXPERIMENT=synctest go test ./... -short` — the `synctest` experiment is needed for CI parity (see `docs/development.md` for details).
- **Lint**: `go vet ./...`
- Integration tests (`integration/`) require a running server and a pulled model. They are not part of `go test ./...` by default.

### Key Gotchas

- The CMake build requires `libstdc++-13-dev` (apt package) to be installed. If missing, CMake will fail with `cannot find -lstdc++`.
- After pulling a model via the API (`/api/pull`), inference is available immediately — no server restart needed.
- Models are stored under `~/.ollama/models/` by default (configurable via `OLLAMA_MODELS` env var).
- The server auto-detects CPU acceleration libraries from `build/lib/ollama/` during development.
