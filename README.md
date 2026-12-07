# Freebeat 音乐 MV 创作原型 · React 版

这个版本把风格、配乐、剪辑和创作描述串成一个浏览器流程。选择风格后可以试听示例音乐、调整音频片段，再填写画面要求。生成页用定时器演示音频分析、场景生成和渲染进度。

![新版首页的三种创作风格，使用风景图和麦克风、文字、星光图标区分选项](docs/screenshots/style-selection.jpg)

## 本地运行

从包含 `turbo.json` 的仓库根目录启动。项目在 `package.json` 中指定 Bun 1.3.2。

```bash
bun install --frozen-lockfile
bun run dev:web
```

打开 `http://localhost:3001/`。点击任一风格进入 `/create/music`，选曲并确认片段，或点击 `Skip` 直接进入 `/create/prompt`。提交描述后，在 `/create/generating` 查看模拟进度。

[同一作品的静态网页初版](https://github.com/Tully-L/1229-AI_Music_MV-demo)

## Stack and project structure

This project was created with [Better-T-Stack](https://github.com/AmanVarshney01/create-better-t-stack), a modern TypeScript stack.

## Features

- **TypeScript** - For type safety and improved developer experience
- **TanStack Start** - SSR framework with TanStack Router
- **TailwindCSS** - Utility-first CSS for rapid UI development
- **shadcn/ui** - Reusable UI components
- **Turborepo** - Optimized monorepo build system

## Getting Started

First, install the dependencies:

```bash
bun install
```

Then, run the development server:

```bash
bun run dev
```

Open [http://localhost:3001](http://localhost:3001) in your browser to see the web application.

## Project Structure

```text
freebeat/
├── apps/
│   └── web/         # Frontend application (React + TanStack Start)
├── packages/
│   ├── env/         # Shared environment configuration
│   └── config/      # Shared TypeScript config
```

## Available Scripts

- `bun run dev`: Start all applications in development mode
- `bun run build`: Build all applications
- `bun run dev:web`: Start only the web application
- `bun run check-types`: Check TypeScript types across all apps
- `bun run check`: Run Biome linting and formatting
