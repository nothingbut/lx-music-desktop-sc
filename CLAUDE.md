# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

LX Music Desktop is an Electron-based music player application built with Vue 3. It's a cross-platform desktop music assistant supporting Windows 7+, macOS, and Linux.

**Tech Stack:**
- Electron 35+ (target: Electron 22.3.0 for browserslist)
- Vue 3.3
- TypeScript
- Webpack 5
- Pug templates
- Less for styling

**Node Version Requirements:**
- Node >= 22
- npm >= 8.5.2

## Development Commands

### Development
```bash
npm run dev                    # Start development server with hot reload
```

This command starts:
- Main process webpack compilation
- Renderer process webpack-dev-server on port 9080
- Lyric window renderer process
- Scripts renderer process
- Electron process with hot module replacement

### Building
```bash
npm run build                  # Build all processes (main, renderer, renderer-lyric, renderer-scripts)
npm run build:main             # Build main process only
npm run build:renderer         # Build renderer process only
npm run build:renderer-lyric   # Build lyric window only
npm run build:renderer-scripts # Build renderer scripts only
npm run build:theme            # Generate theme files
```

### Linting
```bash
npm run lint                   # Lint all .ts, .js, .vue files
npm run lint:fix               # Lint and auto-fix issues
```

### Packaging
```bash
# Windows
npm run pack:win:setup:x64     # Windows 64-bit installer
npm run pack:win:setup:x86     # Windows 32-bit installer
npm run pack:win:setup:arm64   # Windows ARM64 installer

# macOS
npm run pack:mac:dmg           # macOS x64 DMG
npm run pack:mac:dmg:arm64     # macOS ARM64 DMG

# Linux
npm run pack:linux:deb:amd64   # Linux Debian x64
npm run pack:linux:appImage    # Linux AppImage
npm run pack:linux:rpm         # Linux RPM
```

## Project Architecture

### Multi-Process Architecture

This is an Electron multi-process application with separate bundles:

1. **Main Process** (`src/main/`)
   - Entry: `src/main/index.ts`
   - Manages application lifecycle, native OS features, and window management
   - Initializes modules: user API, windows (main/lyric), hotkeys, tray, app menu
   - Uses worker threads for database operations (better-sqlite3)

2. **Renderer Process** (`src/renderer/`)
   - Entry: `src/renderer/main.ts`, Template: `src/renderer/App.vue`
   - Main application UI with Vue 3
   - Layout: Aside (left sidebar) + Toolbar + View + PlayBar
   - Store pattern for state management (not Vuex/Pinia, custom implementation)

3. **Lyric Window Renderer** (`src/renderer-lyric/`)
   - Separate renderer process for desktop lyrics overlay window
   - Independent window that can be controlled separately from main window

4. **Renderer Scripts** (build-config/renderer-scripts/)
   - Additional renderer utilities and scripts

### Directory Structure

```
src/
├── main/                    # Main process (Node.js/Electron)
│   ├── modules/            # Feature modules (userApi, winMain, winLyric, hotKey, tray, appMenu, sync, openApi)
│   ├── worker/             # Worker threads for DB operations (better-sqlite3)
│   │   └── dbService/      # Database service with modules for lists, downloads, lyrics, music URLs
│   ├── utils/              # Main process utilities
│   └── index.ts            # Main process entry point
├── renderer/               # Main renderer process (Vue 3)
│   ├── components/         # Vue components
│   ├── views/              # Vue page views
│   ├── core/               # Core renderer functionality (apiSource, dislikeList, lyric, music, player)
│   │   └── useApp/         # App initialization hooks (sync, openAPI, statusbar, update, etc.)
│   ├── store/              # State management (custom, not Vuex)
│   ├── event/              # Event handling
│   ├── utils/              # Renderer utilities
│   ├── plugins/            # Vue plugins
│   └── assets/             # Static assets (images, styles)
├── renderer-lyric/         # Lyric window renderer
│   ├── components/         # Lyric-specific components
│   ├── core/               # Lyric window core logic
│   └── useApp/             # Lyric window initialization
├── common/                 # Shared code between main and renderer
│   ├── types/              # TypeScript type definitions
│   ├── utils/              # Shared utilities
│   ├── theme/              # Theme generation and definitions
│   ├── constants.ts        # Shared constants
│   ├── defaultSetting.ts   # Default application settings
│   ├── hotKey.ts           # Hotkey definitions
│   ├── ipcNames.ts         # IPC channel names
│   ├── mainIpc.ts          # Main process IPC helpers
│   └── rendererIpc.ts      # Renderer process IPC helpers
├── lang/                   # Internationalization
└── static/                 # Static resources
build-config/               # Build configuration
├── main/                   # Main process webpack configs
├── renderer/               # Renderer process webpack configs
├── renderer-lyric/         # Lyric window webpack configs
├── renderer-scripts/       # Renderer scripts webpack configs
├── pack.js                 # Production build orchestrator
├── runner-dev.js           # Development mode runner
└── build-pack.js           # Electron-builder wrapper
```

### Key Architectural Patterns

**IPC Communication:**
- IPC channel names defined in `src/common/ipcNames.ts`
- Main process handlers in `src/common/mainIpc.ts`
- Renderer helpers in `src/common/rendererIpc.ts`
- Message2call library used for IPC abstraction

**Database Architecture:**
- SQLite database via better-sqlite3
- Database operations run in worker threads (`src/main/worker/dbService/`)
- Modular design: separate modules for lists, downloads, lyrics, music URLs, dislike list
- Uses prepared statements for performance

**State Management:**
- Custom store pattern in `src/renderer/store/`
- Modules: player, list, search, download, dislikeList, songList, leaderboard, etc.
- Settings stored in `src/renderer/store/setting.ts`

**Module Registration:**
- Main process modules registered in `src/main/modules/index.ts`
- Modules: userApi, commonRenderers, winMain, hotKey, tray, appMenu, winLyric
- Sync service and OpenAPI are optional features

**Window Management:**
- Main window: `src/main/modules/winMain/`
- Lyric window: `src/main/modules/winLyric/`
- Common renderers: `src/main/modules/commonRenderers/`

### Build System

**Webpack Configuration:**
- Separate webpack configs for each process (main, renderer, renderer-lyric, renderer-scripts)
- Development configs with hot module replacement
- Production configs with minification and optimization
- Uses webpack-dev-server for renderer development

**Build Process:**
1. `npm run build` clears dist/ and build/, then compiles all processes in parallel
2. Main process: TypeScript → JavaScript (dist/main.js)
3. Renderer processes: Vue SFC + TypeScript + Pug → bundled JavaScript + HTML
4. Electron-builder packages the application with platform-specific installers

**Packaging:**
- Uses electron-builder for creating installers
- Configuration in `build-config/build-pack.js`
- Supports Windows (setup/portable/7z), macOS (DMG), Linux (deb/rpm/AppImage/pacman)
- Protocol handler: `lxmusic://` for scheme URL support

## Code Style

**EditorConfig:**
- UTF-8 encoding
- LF line endings
- 2 spaces indentation
- Trim trailing whitespace

**ESLint:**
- Base config: `.eslintrc.base.cjs`
- TypeScript with strict rules
- Vue 3 + Pug linting
- Standard style with TypeScript extensions

**TypeScript:**
- Strict mode enabled
- Path aliases not configured in tsconfig (handled by webpack)
- baseUrl: `./src`

## Important Notes

**Data Storage:**
- Windows: `%APPDATA%/lx-music-desktop` (or `portable` folder if present)
- macOS: `~/Library/Application Support/lx-music-desktop`
- Linux: `$XDG_CONFIG_HOME/lx-music-desktop` or `~/.config/lx-music-desktop`

**Development Branch:**
- Main development happens on `dev` branch
- PRs should target `dev`, not `master`
- Master is for stable releases

**Features:**
- Scheme URL support (lxmusic://) for browser integration
- Data sync service support (optional, self-hosted)
- Open API server (optional, local HTTP server for third-party integration)
- Desktop lyrics (separate overlay window)
- Hotkey support
- System tray integration

**Native Dependencies:**
- better-sqlite3 (SQLite database)
- font-list (system font detection)
- bufferutil, utf-8-validate (WebSocket optimization)
- needle (HTTP client)
- ws (WebSocket)

**Pug Templates:**
- Vue components use Pug template syntax
- Configured with vue-loader and pug-plain-loader
