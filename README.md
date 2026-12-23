# mora-tools

A curated collection of CLI tools, utilities, and projects built with the **[Mora](https://github.com/MuaraAI/Mora)** programming language (`.mr`).

## Tools & Projects

### CLI & Search
- **[mrgrep (`mg`) / `mora-grep`](https://github.com/madnaen/mrgrep)** — Fast text & binary/hex code search tool. Includes a pure Mora implementation (`src/main.mr`, ~2.60 ms warm avg) alongside a zero-copy `mmap` + `pthread` C99 engine (`src/mrgrep.c`).

### System Monitoring
- **[mrglances](https://github.com/madnaen/mrglances)** — Lightweight native system monitor inspired by `glances`, written **100% in Mora** (89 KB binary, ~3.03 ms startup vs ~530 ms for Python `glances 5.0.0`).

### AI & Memory
- **[Memora](https://github.com/MuaraAI/memora)** *(by MuaraAI)* — Always-on AI Second Brain compatible with Mem0 API patterns, written 100% in Mora (single native binary, REST API, Web Dashboard, OpenAPI 3.0.3, 14 MCP tools).

### Media & Downloaders
- **[Mediora](https://github.com/MuaraAI/mediora)** *(by MuaraAI)* — Native media downloader & extractor written 100% in Mora, inspired by `yt-dlp`.

### Core Language
- **[Mora](https://github.com/MuaraAI/Mora)** — The Mora AI-First systems, CLI/daemon, and backend programming language (`.mr`), including the self-hosting `morac` compiler.

## Quick Start

To build and run pure Mora tools locally, install Mora:

```bash
curl -fsSL https://raw.githubusercontent.com/MuaraAI/Mora/main/install.sh | sh
```

## Contributing

Built a tool with Mora? Open a PR or Issue — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).
