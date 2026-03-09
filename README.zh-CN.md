<p align="center">
  <img src="src/assets/logo.svg" width="128" height="128" alt="PersonalClaw Logo" />
</p>

<h1 align="center">PersonalClaw</h1>

<p align="center">
  <strong>个人 AI 助手桌面客户端</strong>
</p>

<p align="center">
  <a href="#功能特性">功能特性</a> •
  <a href="#快速上手">快速上手</a> •
  <a href="#开发指南">开发指南</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-blue" alt="Platform" />
  <img src="https://img.shields.io/badge/electron-40+-47848F?logo=electron" alt="Electron" />
  <img src="https://img.shields.io/badge/react-19-61DAFB?logo=react" alt="React" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License" />
</p>

---

## 概述

**PersonalClaw** 是基于 [OpenClaw](https://github.com/OpenClaw) 构建的个人 AI 助手桌面应用。提供美观、易用的图形界面，无需终端即可与 AI 智能体交互。

---

## 功能特性

### 🎯 零配置门槛
通过直观的图形界面完成全部设置，无需终端命令和配置文件。

### 💬 智能聊天界面
现代化聊天体验，支持多会话、消息历史和 Markdown 渲染。

### 📡 多频道管理
同时配置和监控多个 AI 频道。

### ⏰ 定时任务自动化
调度 AI 任务自动执行。

### 🧩 可扩展技能系统
通过预构建的技能扩展 AI 智能体能力。

### 🔐 安全的供应商集成
连接多个 AI 供应商，凭证安全存储在系统密钥链中。

### 🌙 自适应主题
支持浅色、深色或跟随系统主题。

---

## 快速上手

### 系统要求

- **操作系统**：Windows 10+
- **内存**：最低 4GB RAM（推荐 8GB）
- **存储空间**：1GB 可用磁盘空间

### 安装方式

从 [Releases](https://github.com/xinbaizhe/PersonalClaw/releases) 页面下载最新版本。

### 从源码构建

```bash
# 克隆仓库
git clone https://github.com/xinbaizhe/PersonalClaw.git
cd PersonalClaw

# 初始化项目
pnpm run init

# 以开发模式启动
pnpm dev

# 打包 Windows 版本
pnpm run package:win
```

---

## 开发指南

### 前置要求

- **Node.js**：22+（推荐 LTS 版本）
- **包管理器**：pnpm 9+

### 常用命令

```bash
pnpm run init             # 安装依赖并下载 uv
pnpm dev                  # 以热重载模式启动
pnpm lint                 # 运行 ESLint 检查
pnpm typecheck            # TypeScript 类型检查
pnpm test                 # 运行单元测试
pnpm run package:win      # 为 Windows 打包
```

### 技术栈

| 层级 | 技术 |
|------|------|
| 运行时 | Electron 40+ |
| UI 框架 | React 19 + TypeScript |
| 样式 | Tailwind CSS + shadcn/ui |
| 状态管理 | Zustand |
| 构建工具 | Vite + electron-builder |

---

## 许可证

PersonalClaw 基于 [MIT 许可证](LICENSE) 发布。
