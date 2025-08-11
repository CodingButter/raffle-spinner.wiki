# Development Setup

Set up your development environment to contribute to the Raffle Winner Spinner.

## Prerequisites

### Required Software

| Software | Minimum Version | Recommended Version |
|----------|----------------|-------------------|
| Node.js | 20.0.0 | 20.x LTS |
| pnpm | 9.0.0 | Latest |
| Git | 2.0.0 | Latest |
| Chrome | 110 | Latest |

### Recommended Tools

- **VS Code**: With extensions for TypeScript, React, and Tailwind CSS
- **React Developer Tools**: Chrome extension
- **Chrome DevTools**: Built into Chrome

## Initial Setup

### 1. Fork and Clone

```bash
# Fork the repository on GitHub first, then:
git clone https://github.com/YOUR_USERNAME/raffle-spinner.git
cd raffle-spinner
```

### 2. Install Dependencies

```bash
pnpm install
```

This installs dependencies for all packages in the monorepo.

### 3. Set Up Git Hooks

```bash
./scripts/setup-husky.sh
```

This sets up pre-commit hooks for code quality.

## Development Workflow

### Start Development Servers

```bash
# Start all packages in watch mode
pnpm dev

# Or start specific package
pnpm --filter @raffle-spinner/extension dev
```

### Build the Project

```bash
# Build all packages
pnpm build

# Build specific package
pnpm --filter @raffle-spinner/extension build
```

### Run Quality Checks

```bash
# Run all checks
pnpm quality

# Individual checks
pnpm lint        # ESLint
pnpm typecheck   # TypeScript
pnpm format      # Prettier
```

## Project Structure

```
raffle-spinner/
├── apps/
│   └── extension/          # Chrome extension app
│       ├── src/
│       │   ├── components/ # React components
│       │   ├── pages/      # Page components
│       │   ├── hooks/      # Custom hooks
│       │   └── contexts/   # React contexts
│       └── public/         # Static assets
├── packages/
│   ├── csv-parser/        # CSV parsing logic
│   ├── spinner-physics/   # Wheel physics
│   ├── storage/          # Storage abstraction
│   └── *-config/         # Shared configs
└── scripts/              # Build scripts
```

## Loading the Extension

### Development Build

1. Run `pnpm dev` to start watch mode
2. Open Chrome → `chrome://extensions/`
3. Enable "Developer mode"
4. Click "Load unpacked"
5. Select `apps/extension/dist`

### Production Build

1. Run `pnpm build`
2. The ZIP file is created at `apps/extension/raffle-spinner-extension.zip`

## Making Changes

### 1. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Your Changes

Follow the coding standards:
- TypeScript for all code
- React functional components
- Tailwind CSS for styling
- Comments for complex logic

### 3. Test Your Changes

```bash
# Run tests (when available)
pnpm test

# Manual testing
1. Load extension in Chrome
2. Test all affected features
3. Check console for errors
```

### 4. Commit Your Changes

```bash
git add .
git commit -m "feat: add awesome feature"
```

Commit message format:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Code style
- `refactor:` Refactoring
- `test:` Tests
- `chore:` Maintenance

### 5. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

## Environment Variables

No environment variables required for basic development.

For advanced features (future):
```bash
# .env.local
VITE_API_URL=http://localhost:3000
VITE_DEBUG=true
```

## Common Tasks

### Adding a New Package

```bash
# Create package directory
mkdir packages/new-package
cd packages/new-package

# Initialize package.json
pnpm init

# Add to workspace
# Edit package.json name to @raffle-spinner/new-package
```

### Adding Dependencies

```bash
# Add to specific package
pnpm add typescript --filter @raffle-spinner/csv-parser

# Add to root (dev dependency)
pnpm add -D eslint -w

# Add to all packages
pnpm add lodash -r
```

### Updating Dependencies

```bash
# Update all dependencies
pnpm update -r

# Update specific package
pnpm update react --filter @raffle-spinner/extension
```

## Debugging

### Chrome Extension Debugging

1. Open the extension options/popup
2. Right-click → "Inspect"
3. Use Chrome DevTools

### VS Code Debugging

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Launch Chrome",
      "url": "chrome://extensions",
      "webRoot": "${workspaceFolder}"
    }
  ]
}
```

### Common Issues

#### Build Errors

```bash
# Clear all build artifacts
pnpm clean
pnpm install
pnpm build
```

#### Type Errors

```bash
# Regenerate types
pnpm typecheck
```

#### Extension Not Updating

1. Go to `chrome://extensions/`
2. Click the refresh icon
3. Or disable/enable the extension

## Performance Profiling

### React DevTools Profiler

1. Install React DevTools extension
2. Open extension
3. Go to Profiler tab
4. Record interactions

### Chrome Performance Tab

1. Open DevTools → Performance
2. Start recording
3. Perform actions
4. Stop and analyze

## Testing Guidelines

### Unit Tests (Coming Soon)

```bash
# Run all tests
pnpm test

# Run with coverage
pnpm test:coverage

# Watch mode
pnpm test:watch
```

### Manual Testing Checklist

- [ ] CSV upload works
- [ ] Column mapping detects correctly
- [ ] Competition creates successfully
- [ ] Spinner wheel renders
- [ ] Winner selection works
- [ ] Settings persist
- [ ] No console errors

## Resources

- [React Documentation](https://react.dev)
- [TypeScript Documentation](https://www.typescriptlang.org/docs)
- [Chrome Extension Docs](https://developer.chrome.com/docs/extensions/mv3)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [pnpm Documentation](https://pnpm.io)

---

*Ready to contribute? Check out [[Contributing Guidelines]] for more details!*