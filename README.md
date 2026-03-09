<p align="center">
  <img src="src/assets/logo.svg" width="128" height="128" alt="PersonalClaw Logo" />
</p>

<h1 align="center">PersonalClaw</h1>

<p align="center">
  <strong>Personal AI Assistant Desktop Client</strong>
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#development">Development</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-blue" alt="Platform" />
  <img src="https://img.shields.io/badge/electron-40+-47848F?logo=electron" alt="Electron" />
  <img src="https://img.shields.io/badge/react-19-61DAFB?logo=react" alt="React" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License" />
</p>

---

## Overview

**PersonalClaw** is a personal AI assistant desktop application built on top of [OpenClaw](https://github.com/OpenClaw). It provides a beautiful, user-friendly interface for interacting with AI agents—no terminal required.

---

## Features

### 🎯 Zero Configuration
Complete setup through an intuitive graphical interface. No terminal commands, no YAML files.

### 💬 Intelligent Chat Interface
Modern chat experience with support for multiple conversations, message history, and Markdown rendering.

### 📡 Multi-Channel Management
Configure and monitor multiple AI channels simultaneously.

### ⏰ Cron-Based Automation
Schedule AI tasks to run automatically.

### 🧩 Extensible Skill System
Extend AI agents with pre-built skills.

### 🔐 Secure Provider Integration
Connect to multiple AI providers with credentials stored securely in your system's keychain.

### 🌙 Adaptive Theming
Light mode, dark mode, or system-synchronized themes.

---

## Getting Started

### System Requirements

- **Operating System**: Windows 10+
- **Memory**: 4GB RAM minimum (8GB recommended)
- **Storage**: 1GB available disk space

### Installation

Download the latest release from the [Releases](https://github.com/xinbaizhe/PersonalClaw/releases) page.

### Build from Source

```bash
# Clone the repository
git clone https://github.com/xinbaizhe/PersonalClaw.git
cd PersonalClaw

# Initialize the project
pnpm run init

# Start in development mode
pnpm dev

# Package for Windows
pnpm run package:win
```

---

## Development

### Prerequisites

- **Node.js**: 22+ (LTS recommended)
- **Package Manager**: pnpm 9+

### Available Commands

```bash
pnpm run init             # Install dependencies + download uv
pnpm dev                  # Start with hot reload
pnpm lint                 # Run ESLint
pnpm typecheck            # TypeScript validation
pnpm test                 # Run unit tests
pnpm run package:win      # Package for Windows
```

### Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Electron 40+ |
| UI Framework | React 19 + TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| State | Zustand |
| Build | Vite + electron-builder |

---

## License

PersonalClaw is released under the [MIT License](LICENSE).
