<p align="center">
  <img src="assets/omega.svg" alt="Omega logo" width="120" />
</p>

<!-- omega-product-overview -->
<h1 align="center">Ω — Omega AI</h1>
<p align="center"><strong>AI Agent &amp; Multi-Blockchain MCP</strong></p>

Omega is the intelligent interaction layer of OmegaShell, designed to serve humans and applications through the Omega Agent and connect external AI agents to public blockchain services through MCP.

<!-- omega-maturity-v2 -->

## Development at a glance

<img src="https://raw.githubusercontent.com/OmegaShell/.github/main/profile/assets/maturity-4.svg" width="156" alt="Service — 4/6"/> **Service · 4/6** — AI service with integrated product tools

Existing Omega chat API is ready and its registered executors returned real Pi balance, Psi history and market radar data on 2026-12-21. The shared chat client is present in Pi, Psi, Phi and Tau. Primary runtime selection and external MCP integration remain open; the end-to-end chat test was not repeated for each tool.

**Source strategy:** [Pinned source collection](https://github.com/OmegaShell/Omega/tree/source-collection/sources). Runtime baseline: [OpenCode](https://github.com/anomalyco/opencode). [OmegaHermes](https://github.com/OmegaShell/OmegaHermes) · [Omega-OpenCode](https://github.com/OmegaShell/Omega-OpenCode) · [Omega-CraftAI](https://github.com/OmegaShell/Omega-CraftAI) · [Omega-Gateway](https://github.com/OmegaShell/Omega-Gateway)

**Next step:** Verify host-application integration and external MCP discovery and calls; complete runtime and account integration.

**Commercial launch:** separate product-owner acceptance; not certified by this review.

[Six-stage maturity model](https://github.com/OmegaShell#six-stage-product-maturity) · Updated 2026-12-21

<!-- end omega-maturity-v2 -->

## Capabilities & Development Goals

- Blockchain MCP tools
- Natural-language blockchain queries and analysis
- Local and remote language model integration
- Persistent agent identity, memory and context
- Extensible tools and autonomous workflows
- Wallet interaction with explicit authorization.

## Ecosystem Integration

Omega is designed to access RPC infrastructure through OmegaPi and interact with other Omega products through standardized interfaces.

## Current Status

Runtime evaluation and product development. Independent Omega identity, memory and full MCP integration are not yet complete.

## Origin & License

The current source baseline is derived from [OpenCode](https://github.com/anomalyco/opencode), with [Hermes Agent](https://github.com/OmegaShell/OmegaHermes) as an additional runtime reference.

[OmegaShell ecosystem](https://github.com/OmegaShell)


<!-- end omega-product-overview -->

## Upstream reference

<details>
<summary>Original OpenCode documentation (expand)</summary>

<p align="center">
  <a href="https://opencode.ai">
    <picture>
      <source srcset=".github/assets/logo-ornate-dark.svg" media="(prefers-color-scheme: dark)">
      <source srcset=".github/assets/logo-ornate-light.svg" media="(prefers-color-scheme: light)">
      <img src=".github/assets/logo-ornate-light.svg" alt="OpenCode logo">
    </picture>
  </a>
</p>
<p align="center">The open source AI coding agent.</p>
<p align="center">
  <a href="https://opencode.ai/discord"><img alt="Discord" src="https://img.shields.io/discord/1391832426048651334?style=flat-square&label=discord" /></a>
  <a href="https://www.npmjs.com/package/@opencode/cli"><img alt="npm" src="https://img.shields.io/npm/v/@opencode/cli?style=flat-square" /></a>
  <a href="https://github.com/anomalyco/opencode/actions/workflows/release.yml"><img alt="Build status" src="https://img.shields.io/github/actions/workflow/status/anomalyco/opencode/release.yml?style=flat-square&branch=dev" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.zht.md">繁體中文</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.de.md">Deutsch</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.fr.md">Français</a> |
  <a href="README.it.md">Italiano</a> |
  <a href="README.da.md">Dansk</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.pl.md">Polski</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.bs.md">Bosanski</a> |
  <a href="README.ar.md">العربية</a> |
  <a href="README.no.md">Norsk</a> |
  <a href="README.br.md">Português (Brasil)</a> |
  <a href="README.th.md">ไทย</a> |
  <a href="README.tr.md">Türkçe</a> |
  <a href="README.uk.md">Українська</a> |
  <a href="README.bn.md">বাংলা</a> |
  <a href="README.gr.md">Ελληνικά</a> |
  <a href="README.vi.md">Tiếng Việt</a>
</p>

[![OpenCode Terminal UI](services/site/public/v1/docs/assets/lander/screenshot.png)](https://opencode.ai)

---

### Installation

```bash
# YOLO
curl -fsSL https://opencode.ai/v2/install | bash

# Package managers
npm i -g @opencode/cli@latest      # or bun/pnpm/yarn
brew install anomalyco/tap/opencode-v2 # macOS and Linux (recommended, always up to date)
brew install opencode              # macOS and Linux (official brew formula, updated less)
sudo pacman -S opencode            # Arch Linux (Stable)
paru -S opencode-beta              # Arch Linux (Latest from AUR)
mise use -g opencode               # Any OS
nix run github:anomalyco/opencode  # Nix
```

> [!TIP]
> Remove versions older than 0.1.x before installing.

### Desktop App (BETA)

OpenCode is also available as a desktop application. Download it from [opencode.ai/download](https://opencode.ai/download).

| Platform              | Download                           |
| --------------------- | ---------------------------------- |
| macOS (Apple Silicon) | `opencode-desktop-mac-arm64.dmg`   |
| macOS (Intel)         | `opencode-desktop-mac-x64.dmg`     |
| Windows               | `opencode-desktop-win-x64.exe`     |
| Linux                 | `.deb`, `.rpm`, or `.AppImage`     |

```bash
# macOS (Homebrew)
brew install --cask opencode-desktop
```

#### Installation Directory

The install script installs OpenCode to `$HOME/.opencode/bin`.

### Agents

OpenCode includes two built-in agents you can switch between with the `Tab` key.

- **build** - Default, full-access agent for development work
- **plan** - Read-only agent for analysis and code exploration
  - Denies file edits by default
  - Asks permission before running bash commands
  - Ideal for exploring unfamiliar codebases or planning changes

Also included is a **general** subagent for complex searches and multistep tasks.
This is used internally and can be invoked using `@general` in messages.

Learn more about [agents](https://opencode.ai/docs/agents).

### Documentation

For more info on how to configure OpenCode, [**head over to our docs**](https://opencode.ai/docs).

### Contributing

If you're interested in contributing to OpenCode, please read our [contributing docs](./CONTRIBUTING.md) before submitting a pull request.

### Building on OpenCode

If you are working on a project that's related to OpenCode and is using "opencode" as part of its name, for example "opencode-dashboard" or "opencode-mobile", please add a note to your README to clarify that it is not built by the OpenCode team and is not affiliated with us in any way.

---

**Join our community** [Discord](https://discord.gg/opencode) | [X.com](https://x.com/opencode)

</details>
