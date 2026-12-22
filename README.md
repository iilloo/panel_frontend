# Linux Server Management Panel — Frontend (panel_frontend)

> **Undergraduate Graduation Design & Thesis Defense Project (本科毕业设计 / 毕业答辩项目)**  
> **Institution:** College of Software, Jilin University (吉林大学软件学院)  
> **Major:** Software Engineering, Class of 2024 (2020级软件工程 · 14 Credits, Score: 88/100)  
> **Author:** Haipeng Wang (王海鹏)  
> **Companion Backend:** [iilloo/panel_backend](https://github.com/iilloo/panel_backend)

---

## Project Overview | 项目简介

This repository hosts the Vue frontend for a **Web-Based Linux Server Management Panel**, developed and defended as my undergraduate graduation thesis project at Jilin University (2024). It pairs with [panel_backend](https://github.com/iilloo/panel_backend) to provide an intuitive web dashboard for real-time server telemetry, interactive browser terminal sessions, file operations with live transfer progress, and scheduled task management.

本项目为 **吉林大学软件学院 2024 届软件工程本科毕业设计（毕业答辩项目）** 的前端工程，基于 **Vue 2 + Element UI + xterm.js** 构建，配合后端仓库 [panel_backend](https://github.com/iilloo/panel_backend) 实现可视化 Linux 运维管理界面。

---

## Core Features | 核心功能

- **Real-Time Host Status Dashboard (`HostStatus.vue`)**  
  Displays live CPU, memory, swap, disk, and physical network throughput metrics pushed from the Go backend over WebSocket, plus system architecture, kernel version, and uptime metadata.
- **Interactive Browser Terminal (`TerminalSys.vue`)**  
  Built with **`@xterm/xterm`** and **`@xterm/addon-fit`**, communicating with the backend `creack/pty` pseudo-terminal over WebSocket with debounced dynamic resizing (`cols` / `rows`).
- **Visual File System Manager (`FileSystem.vue`)**  
  Supports directory browsing, file/folder creation, inline editing, rename/delete/move, recursive copy and multi-file/folder upload with live **SSE (Server-Sent Events)** progress bars, and signed single/ZIP downloads.
- **Scheduled Task Management (`TimingTask.vue`)**  
  Web UI for creating, editing, listing, and deleting second-level cron jobs persisted in MySQL via the backend scheduler.
- **Authentication & Route Guards (`LoginView.vue`, `router/index.js`)**  
  JWT-based login/initial-setup flow with Axios interceptors, WebSocket token handshake, and global Vue Router navigation guards.

---

## Tech Stack | 技术栈

| Layer | Technologies |
| :--- | :--- |
| Framework & UI | Vue 2.6, Element UI, Vue Router |
| Networking | Axios (REST), WebSocket (`vue-native-websocket`), EventSource / SSE |
| Terminal & Editor | `@xterm/xterm`, `@xterm/addon-fit`, `vue-web-terminal`, `vue2-editor` |
| Build Tooling | Vue CLI 5, Babel, ESLint |

---

## Project Structure | 目录结构

```text
panel_frontend/
├── public/
├── src/
│   ├── assets/          # Static icons & login illustrations
│   ├── components/      # HeaderBar, SideBar, MainBody, File/Folder/Edit components
│   ├── eventBus/        # Lightweight global event bus
│   ├── pages/           # HostStatus, TerminalSys, FileSystem, TimingTask, LoginView, etc.
│   ├── router/          # Routes & JWT auth navigation guards
│   ├── utils/           # Axios & WebSocket wrappers
│   ├── App.vue
│   └── main.js
├── package.json
└── vue.config.js
```

---

## Quick Start | 快速启动

```bash
# 1. Install dependencies
npm install

# 2. Start development server (ensure panel_backend is running)
npm run serve

# 3. Build for production
npm run build
```

---

## License / Note

Academic graduation design project (Jilin University, 2024). Intended for learning, technical review, and demonstration purposes.
