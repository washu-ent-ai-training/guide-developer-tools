<p align="center"><sub>Washington University in St. Louis</sub></p>

<h1 align="center">Developer Tools Setup</h1>

<p align="center">
  <b>Set up the everyday tools for coding with AI at WashU: Git, GitHub Desktop, the GitHub CLI, VS Code, Python, Node.js, Go, C#/.NET, and Claude</b><br>
  WashU IT Enterprise AI
</p>

> [!WARNING]
> **DRAFT.** This guide is still being reviewed and may change. For current AI tools, approvals, and policies at
> WashU, see **[ai.wustl.edu](https://ai.wustl.edu/)**.

> [!IMPORTANT]
> **Personal accounts aren't covered, even with a @wustl.edu email.** An account you sign up for yourself isn't
> protected by any WashU agreement. Use only the **WashU-managed workspace** you reach through WashU sign-in, and
> remember that only specific tools and APIs are approved for PHI. Check **[ai.wustl.edu](https://ai.wustl.edu/)**.

---

## Contents

1. [Which Claude to use](#1-which-claude-to-use)
2. [Before you start: a package manager](#2-before-you-start-a-package-manager)
3. [Git and GitHub Desktop](#3-git-and-github-desktop)
4. [GitHub CLI (`gh`)](#4-github-cli-gh)
5. [Visual Studio Code](#5-visual-studio-code)
6. [Claude Code and the Claude desktop app](#6-claude-code-and-the-claude-desktop-app)
7. [Python](#7-python)
8. [Node.js](#8-nodejs)
9. [Go](#9-go)
10. [C# and .NET](#10-c-and-net)
11. [Habits that keep you safe](#11-habits-that-keep-you-safe)
12. [Templates in this repository](#12-templates-in-this-repository)

## 1. Which Claude to use

| | Workspace | Use it for | Coding tools |
|:-:|---|---|---|
| 🟩 | **Claude Edu** | Everyday work, teaching, research, and software development, *except* patient or participant health information | Claude chat, the Claude desktop app, **Claude Code** (terminal, desktop, and VS Code) |
| 🟥 | **Claude Secure** | Protected health information (PHI), at the minimum necessary, under WashU's HIPAA agreement | Chat and Projects. **Not for Claude Code.** |

- **Sign in to the WashU-managed workspace** in every AI tool, through WashU sign-in. A personal account isn't covered by WashU's agreements, even if it uses your @wustl.edu email. In Claude Code, run `/status` to check.
- **Never put PHI in Claude Code** or in a repository it can read. If a project needs PHI in an application or pipeline, talk to WashU IT before you build.
- Your IRB protocol or data use agreement still applies. See [ai.wustl.edu](https://ai.wustl.edu/) for approved tools and data guidance.

## 2. Before you start: a package manager

A package manager installs and updates your tools with one command. Every section below shows both.

| | macOS | Windows |
|---|---|---|
| Package manager | [Homebrew](https://brew.sh): paste the install line from brew.sh into Terminal | **winget** is built into Windows 10 and 11. Open **Terminal** or PowerShell |
| Update everything | `brew update && brew upgrade` | `winget upgrade --all` |

> [!TIP]
> On a WashU-managed computer, some installs may need admin rights or may already be available in your software
> center. If an install is blocked, contact the IT Help Desk.

## 3. Git and GitHub Desktop

**Git** tracks every change to your code, so you can always see what changed and undo it. That matters even more
when an AI tool is editing files for you. **GitHub Desktop** is a free app that makes Git visual: you see each
changed line before you commit it.

```bash
# macOS
brew install git
brew install --cask github          # GitHub Desktop

# Windows
winget install --id Git.Git -e
winget install --id GitHub.GitHubDesktop -e
```

Set your name and email once (use your GitHub noreply address if you don't want your email in public history):

```bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

**Using it with AI**

- **Commit before you start an AI task.** Then you can review exactly what Claude changed, and undo it if needed.
- **Review in GitHub Desktop before you commit.** Its diff view shows every line Claude added or removed. Uncheck anything you don't want.
- Work on a **branch** for each task: **Branch → New branch** in GitHub Desktop, or `git switch -c my-task`.

Learn more: [GitHub Desktop docs](https://docs.github.com/en/desktop) · [Git basics](https://git-scm.com/doc)

## 4. GitHub CLI (`gh`)

`gh` brings GitHub to your terminal: clone, open pull requests, check CI, and more. Claude Code can use it too.

```bash
# macOS
brew install gh

# Windows
winget install --id GitHub.cli -e

# then sign in (opens a browser)
gh auth login
gh auth status
```

**Handy commands**

```bash
gh repo clone OWNER/REPO       # clone a repository
gh pr create --fill            # open a pull request from your branch
gh pr checks                   # see CI status
gh pr view --web               # open the pull request in your browser
```

**Using it with AI**

- If your GitHub organization uses single sign-on, you may need to **authorize** `gh` for it (GitHub shows a link when this is needed).
- When Claude Code wants to run `gh` commands that change things (push, open or merge pull requests), **read the command before you approve it**.

Learn more: [GitHub CLI manual](https://cli.github.com/manual/)

## 5. Visual Studio Code

A free, popular code editor with extensions for every language, and an official **Claude Code** extension.

```bash
# macOS
brew install --cask visual-studio-code

# Windows
winget install --id Microsoft.VisualStudioCode -e
```

**Recommended extensions** (open the Extensions view with `Cmd+Shift+X` / `Ctrl+Shift+X` and search for the name)

| Extension | ID | For |
|---|---|---|
| Claude Code for VS Code (Anthropic) | `anthropic.claude-code` | Claude Code inside the editor |
| Python (Microsoft) | `ms-python.python` | Python |
| ESLint (Microsoft) | `dbaeumer.vscode-eslint` | JavaScript and TypeScript |
| Go (Go Team at Google) | `golang.go` | Go |
| C# Dev Kit (Microsoft) | `ms-dotnettools.csdevkit` | C# and .NET |
| GitHub Pull Requests (GitHub) | `github.vscode-pull-request-github` | Reviewing pull requests in VS Code |

Install from the terminal with `code --install-extension <ID>`. Put [`templates/vscode-extensions.json`](templates/vscode-extensions.json)
in your project's `.vscode/` folder so VS Code suggests these to everyone who opens it.

**Only install extensions from publishers you recognize.** Extensions run with your permissions and can read your files.

Learn more: [VS Code docs](https://code.visualstudio.com/docs)

## 6. Claude Code and the Claude desktop app

**Claude Code** is an AI coding agent that reads your project, runs commands, and edits files with your approval.
The **Claude desktop app** gives you Claude chat plus a Code view. Sign in to both with the WashU-managed Claude Edu account.

The `curl ... | bash` and `irm ... | iex` lines run the vendor's install script; only run them from the official URLs shown.

```bash
# Claude Code: macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash
#   or with Homebrew
brew install --cask claude-code

# Claude Code: Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex

# Claude desktop app
brew install --cask claude                     # macOS
winget install --id Anthropic.Claude -e        # Windows

# start Claude Code in your project folder (never your home folder)
cd my-project
claude
```

**First steps**

1. Run `/status` and confirm it shows **WashU's organization**, not a personal account.
2. Run `/init` to create a `CLAUDE.md` with your project's commands and rules, then edit it. [`templates/CLAUDE.md`](templates/CLAUDE.md) is a starting point for any language.
3. Add deny rules for secrets. See [Claude Code at WashU](https://github.com/washu-ent-ai-training/guide-claude-code-at-washu).
4. Use the minimum data needed, and delete sessions when you're done.

**More:** [Claude Code at WashU](https://github.com/washu-ent-ai-training/guide-claude-code-at-washu) (guardrails and templates) ·
[Claude Code Tips and Tricks](https://github.com/washu-ent-ai-training/guide-claude-code-tips) ·
[Claude Code docs](https://code.claude.com/docs/en/overview)

## 7. Python

```bash
# macOS
brew install python uv

# Windows (pick the current Python 3 version)
winget install --id Python.Python.3.14 -e
winget install --id astral-sh.uv -e
```

**Use a virtual environment for every project**, so each one has its own packages:

```bash
cd my-project
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Or with **uv**, a fast all-in-one tool: `uv venv`, `uv pip install -r requirements.txt`, or `uv run script.py`.

**Using it with AI**

- Put your commands in `CLAUDE.md` (for example "activate `.venv`; run `pytest`"), so Claude runs and checks its own work.
- **Pin versions** in `requirements.txt` and check that any package Claude suggests is real and maintained before you install it.
- Keep data files with PHI or restricted data **outside** the project folder.

Learn more: [python.org](https://www.python.org/downloads/) · [venv](https://docs.python.org/3/library/venv.html) · [uv](https://docs.astral.sh/uv/)

## 8. Node.js

```bash
# macOS
brew install node

# Windows (Long Term Support version)
winget install --id OpenJS.NodeJS.LTS -e

node --version && npm --version
```

**Everyday commands**

```bash
npm ci              # install exactly what's in package-lock.json
npm test
npm run lint
```

**Using it with AI**

- **Commit `package-lock.json`** and use `npm ci`, so installs are repeatable.
- Before installing a package Claude suggests, check it on [npmjs.com](https://www.npmjs.com): real, maintained, and the exact name (look-alike names are a known attack).
- Run `npm audit` regularly.

Learn more: [nodejs.org](https://nodejs.org/) · [npm docs](https://docs.npmjs.com/)

## 9. Go

```bash
# macOS
brew install go

# Windows
winget install --id GoLang.Go -e

go version
```

**Everyday commands**

```bash
go mod init example.com/my-project   # start a module
go build ./...
go test ./...
go vet ./...
```

**Using it with AI**

- Ask Claude to run `go test ./...` and `go vet ./...` after each change. Fast, strict feedback is where Go shines with AI.
- Check new dependencies on [pkg.go.dev](https://pkg.go.dev) before adding them.

Learn more: [go.dev/doc](https://go.dev/doc/)

## 10. C# and .NET

```bash
# macOS
brew install --cask dotnet-sdk

# Windows (.NET 10 LTS)
winget install --id Microsoft.DotNet.SDK.10 -e

dotnet --info
```

**Everyday commands**

```bash
dotnet new console -n MyApp     # create a project
dotnet build
dotnet test
dotnet format                   # fix formatting
```

Use **VS Code with C# Dev Kit** on any platform, or **Visual Studio** on Windows.

**Using it with AI**

- Keep secrets out of `appsettings.json`. Use [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) for local development and a key vault in production.
- Add `bin/` and `obj/` to `.gitignore` (the starter in this repository does).

Learn more: [.NET docs](https://learn.microsoft.com/dotnet/)

## 11. Habits that keep you safe

| Habit | Why |
|---|---|
| **Start AI tools in the project folder**, never your home folder | Whatever the tool reads is sent to the model |
| **Keep secrets in `.env` or a vault**, and add them to `.gitignore` | Keys committed to Git are hard to remove and easy to find |
| **Commit before, review after** | You can see and undo every AI change |
| **Check every new dependency** | AI tools can suggest packages that don't exist, and attackers register look-alikes |
| **Read commands before approving them** | Approval is your last line of defense |
| **No PHI in Claude Code, repos, logs, or test data** | Use synthetic data; use Claude Secure for PHI work |

Copy [`templates/gitignore-starter`](templates/gitignore-starter) to `.gitignore` in a new project to cover the basics
for Python, Node.js, Go, and .NET.

## 12. Templates in this repository

| File | What it is |
|---|---|
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | Starter project instructions with commands for each language |
| [`templates/gitignore-starter`](templates/gitignore-starter) | `.gitignore` that keeps secrets and build output out of Git |
| [`templates/vscode-extensions.json`](templates/vscode-extensions.json) | Recommended VS Code extensions for a project |

## More from WashU Enterprise AI Training

- [Claude Code at WashU](https://github.com/washu-ent-ai-training/guide-claude-code-at-washu): guardrails and starter templates
- [Claude Code Tips and Tricks](https://github.com/washu-ent-ai-training/guide-claude-code-tips)
- [Codex Tips and Tricks](https://github.com/washu-ent-ai-training/guide-codex-tips)
- [Using the WashU AI API](https://github.com/washu-ent-ai-training/guide-washu-ai-api): call AI models from your own code
- AI tools, approvals, and policies at WashU: **[ai.wustl.edu](https://ai.wustl.edu/)**

---

<p align="center"><sub><b>DRAFT</b> · WashU IT Enterprise AI · Washington University in St. Louis<br>
Product names are trademarks of their owners. Read-only. For WashU internal use; see <a href="LICENSE">LICENSE</a>.</sub></p>
