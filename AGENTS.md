# LX Music Desktop - Agent Guidelines

This file provides essential information for AI agents working on the LX Music Desktop codebase.

## Build & Development Commands

```bash
# Development (watch mode)
npm run dev

# Production build
npm run build              # Full build (webpack + themes)
npm run build:main         # Main process only
npm run build:renderer     # Renderer process only
npm run build:theme        # Generate theme CSS

# Linting
npm run lint               # Check code style
npm run lint:fix           # Auto-fix issues

# Testing
# No automated tests exist - manual testing required
```

## Code Style Guidelines

### Imports & Module Resolution
- Use path aliases defined in `tsconfig.json`:
  - `@common/*` → Shared utilities and types
  - `@renderer/*` → Main renderer code
  - `@main/*` → Electron main process
- Import order: external deps → internal deps (no blank lines required)
- Prefer named exports over default exports

```typescript
import { ref, reactive } from '@common/utils/vueTools'
import { formatDate } from '@common/utils/common'
import useApp from '@renderer/core/useApp'
```

### Naming Conventions
- **Variables/Functions**: camelCase (`formatPlayCount`, `musicInfo`)
- **Components**: PascalCase (`Btn`, `Modal`, `SearchInput`)
- **Constants**: UPPER_SNAKE_CASE (`STORE_NAMES`, `APP_EVENT_NAMES`)
- **Types/Interfaces**: PascalCase (`MusicInfo`, `AppSetting`)
- **Files**: camelCase for utils/components, PascalCase for main files

### TypeScript Guidelines
- Types defined in `src/common/types/*.d.ts` under `LX` namespace
- Use `LX.` prefix for shared types (e.g., `LX.Music.MusicInfo`)
- `@ts-expect-error` is allowed (see line 80 in index.ts example)
- `any` is used sparingly but accepted for compatibility
- Explicit function return types preferred for exported functions

```typescript
export const formatPlayCount = (num: number): string => {
  // ...
}

export const updateSetting = (setting?: Partial<LX.AppSetting>, isInit: boolean = false) => {
  // ...
}
```

### Vue 3 Patterns
- Use `<script setup>` for new components
- Use Composition API with `reactive`, `ref`, `computed`
- CSS modules or scoped styles preferred
- Props defined with type inference or explicit types

```vue
<script setup>
import { onMounted } from '@common/utils/vueTools'
import { ref } from 'vue'

const isVisible = ref(false)
onMounted(() => {
  // init logic
})
</script>

<style lang="less" module>
.btn {
  // styles
}
</style>
```

### Error Handling
- No specific patterns observed - errors often logged or thrown
- Use `console.error` for debugging in development
- Try-catch for async operations that may fail
- No global error handlers visible in UI

### ESLint Rules
- Base config: `eslint-config-standard`
- Extends: `standard-with-typescript`
- Key overrides (from `.eslintrc.base.cjs`):
  - `camelcase: off`
  - `eqeqeq: off`
  - `no-var: error`
  - `@typescript-eslint/naming-convention: off`
  - `space-before-function-paren: never`

### Project Structure
```
src/
├── main/           # Electron main process
├── renderer/       # Vue 3 main UI
├── renderer-lyric/ # Desktop lyric window
├── common/         # Shared utils, types, constants
│   ├── types/      # LX namespace type definitions
│   └── utils/      # Common utilities
```

### Key Patterns to Follow
1. **Async/await**: All async I/O uses promises
2. **Event-driven**: IPC and custom events for communication
3. **Worker threads**: Heavy operations moved to web workers
4. **Reactive state**: Vue 3 reactivity for UI state
5. **Theme support**: CSS custom properties for theming

### When Working on This Codebase
- No automated tests - verify manually by running `npm run dev`
- Check LSP diagnostics after edits (`lsp_diagnostics` in agent tools)
- Follow existing file organization by module
- Use existing type definitions - don't create duplicate types
- Maintain LX namespace for all shared types

### Important Notes
- Target: Electron 30+, Vue 3, TypeScript 5.8
- Node.js >= 22, npm >= 8.5.2
- Chinese comments are common and acceptable
- Project is production software - be conservative with changes
