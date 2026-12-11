# Qualitarr - Claude Instructions

## Project Description

Qualitarr is a CLI tool that monitors and compares expected vs actual quality scores (Custom Formats) for Radarr/Sonarr downloads. It detects discrepancies between the score announced by the indexer and the actual score after import.

## Project Structure

```
qualitarr/
├── src/
│   ├── cli.ts              # CLI entry point
│   ├── commands/           # Commands (batch, import, search)
│   ├── services/           # Services (radarr, discord, queue, score)
│   ├── types/              # TypeScript types (config, radarr, score)
│   └── utils/              # Utilities (logger, env, history)
├── tests/                  # Vitest tests
│   ├── services/
│   └── utils/
├── .github/workflows/      # CI/CD GitHub Actions (Navino16/.github kit)
├── Dockerfile              # Multi-stage build Node 26 Alpine
├── vitest.config.ts        # Test configuration
└── config.example.yaml     # Configuration example
```

## Essential Commands

```bash
# Development
npm run build        # Compile TypeScript
npm run dev          # Build in watch mode
npm run lint         # Lint and format check with Biome
npm run lint:fix     # Apply Biome fixes
npm run format       # Format with Biome

# Tests
npm test             # Run tests (vitest run)
npm run test:watch   # Tests in watch mode
npm run test:coverage # Tests with coverage

# Packaging
npm run package      # Create binaries with @yao-pkg/pkg
```

## Pre-commit Workflow

**For code files (`.ts`, `.js`, etc.):**
```bash
npm run lint && npm run format && npm run build
```

**For markdown files (`.md`) only:** No lint/format needed.

@.github/repo-kit.md

## Git Workflow

- For each feature/bug: create a `feature/<slug>` or `fix/<slug>` branch from an up-to-date `develop`
- Commit signing: ask for confirmation if it fails
- Create the pull request via `gh pr create` only when the user requests it

### Documentation Updates
Always update these files when implementing features/fixes:
- `PLAN.md` - Mark tasks as completed
- `CLAUDE.md` - Update if relevant to project instructions
- `README.md` - Update configuration examples and features
- `config.example.yaml` - Add new configuration options

## Biome Configuration

`biome.json`: recommended rules, plus:
- `noUnusedVariables` / `noUnusedFunctionParameters` as errors (`_`-prefixed names are ignored)
- `useLiteralKeys` off, because `noPropertyAccessFromIndexSignature` in `tsconfig.json` requires `process.env["x"]`

TypeScript 7 (native compiler) has no JS API, so type-aware lint rules are not available: `tsc` (`npm run build`) is the type check.

## CI/CD

### GitHub Actions Workflows

The workflows call the reusable workflows of the [Navino16/.github](https://github.com/Navino16/.github) kit; Renovate (`renovate.json`) extends its preset.

| Workflow | Trigger | Description |
|----------|---------|-------------|
| `ci.yml` | PR to `main`/`develop` | Kit CI (`ci / Lint`, `ci / Build`, `ci / Test` with Codecov) + qualitarr's own `Package` job (binaries + smoke test) |
| `build.yml` | Push to `develop`, tag | Kit CI, `Package`, then the kit's Docker build (amd64 + arm64); on a tag, GitHub release with the binaries and Discord notification |
| `scheduled.yml` | Monday 05:00 UTC, manual | Kit CI on `develop` and `main`, without Codecov |
| `close-issues.yml` | PR merged into `develop` | Closes the linked issues |
| `labels.yml` | Push to `develop` (when it changes), manual | Syncs the kit's labels |

The `Main/Develop` ruleset is the kit's (`scripts/apply-ruleset.sh --check Package Navino16/qualitarr` in Navino16/.github): a PR with one approval, squash merge, green `ci / Lint`, `ci / Build`, `ci / Test`, `Package` and CodeQL checks.

### Generated Binaries

Packaging creates binaries for:
- `qualitarr-linux-amd64` (renamed from linux-x64)
- `qualitarr-linux-arm64`
- `qualitarr-macos-x64`
- `qualitarr-win-x64.exe`

### Docker

Docker image uses full TypeScript build (not pkg binaries because Alpine uses musl, incompatible with glibc).

## Code Conventions

- Code and commits in **English**
- Communication in **French** (user preference)
- No emojis unless explicitly requested
- Strict types, no `any`

## Main Types

### ScoreComparison
```typescript
interface ScoreComparison {
  expectedScore: number;   // Score from grabbed event
  actualScore: number;     // Score from imported file
  difference: number;      // actual - expected
  isOverScore: boolean;    // Above limits
  isUnderScore: boolean;   // Below limits
  isWithinLimits: boolean; // Within acceptable limits
}
```

### Config
See `src/types/config.ts` - Zod schema with validation.

## Radarr API Used

- `GET /api/v3/movie` - List movies
- `GET /api/v3/history/movie?movieId=X` - Movie history
- `GET /api/v3/moviefile?movieId=X` - Movie file
- `POST /api/v3/command` - Trigger search
- `GET/POST /api/v3/tag` - Tag management

## Tests

Framework: **Vitest** with v8 coverage

Test files:
- `tests/services/score.test.ts` - Score calculation and handling
- `tests/utils/history.test.ts` - Radarr history parsing
- `tests/utils/env.test.ts` - Radarr/Sonarr environment variables
- `tests/utils/logger.test.ts` - Logger

Current coverage: **100%** on tested files.

## Releases

- Git-flow release, tag `X.Y.Z` (no `v`), see `.github/repo-kit.md`
- Commit signing: if it fails, ask user for confirmation before retrying or aborting
