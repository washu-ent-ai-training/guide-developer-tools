# CLAUDE.md (starter for any language)

## Project
- One or two sentences on what this project does.

## Commands (pick the ones for your stack, delete the rest)
- Python:  `source .venv/bin/activate` · `pytest` · `ruff check .`
- Node:    `npm ci` · `npm test` · `npm run lint`
- Go:      `go build ./...` · `go test ./...` · `go vet ./...`
- C#/.NET: `dotnet build` · `dotnet test` · `dotnet format --verify-no-changes`

## How to work
- Make small, focused changes and run the tests after each one.
- Follow the style of nearby code. Don't reformat unrelated files.
- Ask before adding a new dependency.

## Data and secrets
- Never read or print `.env`, keys, tokens, or credentials. Use placeholders.
- Use only synthetic or de-identified test data. Never PHI.
