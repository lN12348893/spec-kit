# Spec Kit - AI Assistant Context

## Project Overview

**Spec Kit** is an open-source toolkit that implements **Specification-Driven Development (SDD)**, a methodology where specifications become executable and directly generate working implementations rather than just guiding them. The project provides the `specify` CLI tool and a comprehensive template system that works with 16+ AI coding agents to facilitate structured, high-quality software development.

### Purpose

- Enable "intent-driven development" where specifications define the "what" before the "how"
- Provide rich specification creation using guardrails and organizational principles
- Support multi-step refinement rather than one-shot code generation
- Work across multiple AI agents (Claude Code, GitHub Copilot, Gemini CLI, Cursor, etc.)

### Key Philosophy

Spec-Driven Development **inverts the traditional power structure**: specifications don't serve code—code serves specifications. The PRD isn't a guide for implementation; it's the source that generates implementation.

---

## Repository Structure

```
/home/user/spec-kit/
├── .devcontainer/              # Development container configuration
├── .github/                    # GitHub workflows, CI/CD, and release automation
├── docs/                       # Documentation site (DocFX)
├── media/                      # Images, logos, and media assets
├── memory/                     # Project memory/context files
│   └── constitution.md         # Project constitution template
├── scripts/                    # Automation scripts
│   ├── bash/                   # POSIX shell scripts (5 files)
│   └── powershell/             # PowerShell scripts (5 files)
├── src/                        # Python CLI source code
│   └── specify_cli/            # Main CLI module
│       └── __init__.py         # Complete CLI implementation (1,357 lines)
├── templates/                  # Template files and slash commands
│   ├── commands/               # Slash command definitions (9 commands)
│   ├── agent-file-template.md # AI agent context template
│   ├── checklist-template.md  # Quality checklist template
│   ├── plan-template.md        # Implementation plan template
│   ├── spec-template.md        # Feature specification template
│   ├── tasks-template.md       # Task breakdown template
│   └── vscode-settings.json    # VS Code configuration
├── pyproject.toml              # Python project configuration
├── README.md                   # Main project documentation
├── spec-driven.md              # SDD methodology deep-dive
├── AGENTS.md                   # Agent integration guide
└── CONTRIBUTING.md             # Contribution guidelines
```

### Critical File Paths

**CLI Source Code:**
- `/home/user/spec-kit/src/specify_cli/__init__.py` - Complete CLI implementation

**Templates:**
- `/home/user/spec-kit/templates/` - All templates
- `/home/user/spec-kit/templates/commands/` - Slash commands

**Scripts:**
- `/home/user/spec-kit/scripts/bash/` - Linux/Mac scripts
- `/home/user/spec-kit/scripts/powershell/` - Windows scripts

**Configuration:**
- `/home/user/spec-kit/pyproject.toml` - Package configuration
- `/home/user/spec-kit/.github/workflows/` - CI/CD workflows

---

## Core Components

### 1. Specify CLI (`src/specify_cli/__init__.py`)

**Framework:** Typer (CLI) + Rich (terminal formatting)

**Dependencies:**
- `typer` - CLI framework
- `rich` - Terminal output formatting
- `httpx[socks]` - HTTP client with SOCKS proxy support
- `platformdirs` - Cross-platform directory paths
- `readchar` - Interactive terminal input
- `truststore>=0.10.4` - SSL/TLS certificate verification

**Commands:**
1. `specify init <project-name>` - Initialize new project from templates
2. `specify check` - Verify installed tools
3. `specify version` - Display version information

**Key Functions:**
- `download_template_from_github()` - Fetches latest release templates
- `download_and_extract_template()` - Downloads and extracts project templates
- `init_git_repo()` - Initializes git repository
- `check_tool()` - Verifies tool installation
- `select_with_arrows()` - Interactive selection UI
- `ensure_executable_scripts()` - Sets execute permissions on scripts

**Agent Configuration (`AGENT_CONFIG` dictionary):**
Supports 16 AI agents with metadata:
- `name` - Display name
- `folder` - Installation folder path
- `url` - Installation/documentation URL
- `cli_required` - Whether CLI tool is required

### 2. Template System

**Core Templates:**

1. **spec-template.md** - Feature specification structure
   - User scenarios with priorities (P1, P2, P3)
   - Functional requirements
   - Success criteria
   - Edge cases and clarifications
   - Review & acceptance checklist

2. **plan-template.md** - Implementation plan structure
   - Technical context and analysis
   - Constitution check and alignment
   - Project structure
   - Phase-based workflow
   - Implementation details

3. **tasks-template.md** - Task breakdown structure
   - Organized by user story
   - Parallelization markers `[P]`
   - Test-first approach support
   - File path conventions
   - Checkpoint validation

4. **checklist-template.md** - Quality validation
   - Requirement completeness checks
   - Content quality validation
   - Feature readiness assessment

5. **agent-file-template.md** - AI agent context
   - Technology stack tracking (auto-updated)
   - Recent changes log (auto-updated)
   - Custom content preservation zones

### 3. Slash Commands (`templates/commands/`)

**Command Structure:**
```markdown
---
description: "Command description"
handoffs:
  - label: "Next step"
    agent: speckit.other-command
    prompt: "Transition prompt"
    send: true/false
scripts:
  sh: scripts/bash/script-name.sh [args]
  ps: scripts/powershell/script-name.ps1 [args]
agent_scripts:
  sh: scripts/bash/update-agent-context.sh __AGENT__
  ps: scripts/powershell/update-agent-context.ps1 -AgentType __AGENT__
---

Command content with instructions for AI agent
```

**Available Commands:**

1. **`/speckit.constitution`** - Establish project governing principles
   - Creates/updates `.specify/memory/constitution.md`
   - Defines development guidelines and decision-making framework
   - Referenced throughout all subsequent phases

2. **`/speckit.specify`** - Create feature specification
   - Auto-generates feature numbers (001, 002, etc.)
   - Creates Git branch (e.g., `001-feature-name`)
   - Generates spec from template
   - Script: `create-new-feature.sh|ps1`

3. **`/speckit.clarify`** - Clarify underspecified areas
   - Identifies ambiguities in specifications
   - Asks targeted questions (max 5)
   - Updates spec with answers in Clarifications section
   - Run before `/speckit.plan` to reduce rework

4. **`/speckit.plan`** - Generate implementation plan
   - Analyzes spec and constitution
   - Creates technical plan with chosen tech stack
   - Generates data models, API contracts, research docs
   - Updates agent context file
   - Script: `setup-plan.sh|ps1`

5. **`/speckit.tasks`** - Break down into actionable tasks
   - Organizes tasks by user story
   - Marks parallelizable tasks with `[P]`
   - Generates dependency graph
   - Validates task completeness

6. **`/speckit.implement`** - Execute implementation
   - Validates prerequisites (constitution, spec, plan, tasks)
   - Loads implementation context
   - Executes tasks phase by phase
   - Tracks progress and handles errors

7. **`/speckit.analyze`** - Cross-artifact analysis
   - Consistency checking across spec, plan, tasks
   - Alignment verification
   - Run after `/speckit.tasks`, before `/speckit.implement`

8. **`/speckit.checklist`** - Generate quality checklists
   - Validates completeness and clarity
   - "Unit tests for English"
   - Custom quality validation

9. **`/speckit.taskstoissues`** - Convert tasks to GitHub issues
   - Creates GitHub issues from tasks.md
   - Requires GitHub CLI (`gh`)

**Placeholder Conventions:**
- `$ARGUMENTS` - User input (Markdown agents)
- `{{args}}` - User input (TOML agents: Gemini, Qwen)
- `{SCRIPT}` - Replaced with script path
- `{ARGS}` - JSON-encoded arguments
- `__AGENT__` - Replaced with agent type

### 4. Scripts

**Bash Scripts (`scripts/bash/`):**

1. **create-new-feature.sh** (282 lines)
   - Creates feature branches with auto-numbering
   - Initializes spec directory structure
   - Handles branch conflicts
   - Returns JSON with paths and metadata

2. **update-agent-context.sh** (753 lines)
   - Updates AI agent context files (CLAUDE.md, GEMINI.md, etc.)
   - Parses plan.md for tech stack information
   - Preserves manual edits outside managed sections
   - Supports all 16 agents

3. **setup-plan.sh** (52 lines)
   - Initializes implementation plan structure
   - Creates plan directory
   - Copies plan template

4. **check-prerequisites.sh** (157 lines)
   - Validates repository state
   - Checks for required files
   - Returns JSON output with validation results

5. **common.sh** (165 lines)
   - Shared utility functions
   - Path management
   - Feature detection
   - Sourced by other scripts

**PowerShell Scripts (`scripts/powershell/`):**
Identical functionality to bash scripts for Windows/cross-platform support.

**Managed Content Sections:**
Agent context files use markers for auto-updated content:
```markdown
<!-- SPECIFY_MANAGED_START -->
Auto-updated content here
<!-- SPECIFY_MANAGED_END -->
```
Manual additions outside these markers are preserved.

---

## Development Workflows

### SDD Workflow Sequence

```
specify init
  ↓
/speckit.constitution (create principles)
  ↓
/speckit.specify (define requirements)
  ↓
/speckit.clarify (clarify ambiguities) [Optional but recommended]
  ↓
/speckit.plan (create technical plan)
  ↓
/speckit.tasks (break down into tasks)
  ↓
/speckit.analyze (validate consistency) [Optional]
  ↓
/speckit.implement (execute implementation)
```

### Typical User Flow

1. **Initialize Project**
   ```bash
   uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
   specify init my-project --ai claude
   cd my-project
   ```

2. **Establish Constitution** (in AI agent)
   ```
   /speckit.constitution Create principles focused on code quality,
   testing standards, user experience consistency, and performance requirements
   ```

3. **Create Specification**
   ```
   /speckit.specify Build a photo album application that allows users
   to organize photos by date with drag-and-drop reorganization...
   ```

4. **Clarify Requirements** (before planning)
   ```
   /speckit.clarify
   ```

5. **Generate Plan**
   ```
   /speckit.plan Use Vite with minimal libraries. Vanilla HTML, CSS,
   JavaScript. SQLite for metadata storage.
   ```

6. **Break Down Tasks**
   ```
   /speckit.tasks
   ```

7. **Implement**
   ```
   /speckit.implement
   ```

### Git Integration

**Branch Naming Convention:**
- Feature branches: `001-feature-description`, `002-next-feature`, etc.
- Auto-numbered based on existing specs

**Directory Structure After Init:**
```
.specify/
├── memory/
│   └── constitution.md          # Project principles
├── scripts/
│   ├── bash/                    # Linux/Mac automation
│   └── powershell/              # Windows automation
├── specs/
│   └── 001-feature-name/
│       ├── spec.md              # Feature specification
│       ├── plan.md              # Implementation plan
│       ├── tasks.md             # Task breakdown
│       ├── data-model.md        # Data models
│       ├── research.md          # Research notes
│       ├── quickstart.md        # Validation guide
│       └── contracts/           # API contracts
└── templates/                   # Template files
```

**Agent Configuration:**
- `.claude/commands/` - Claude Code
- `.github/agents/` - GitHub Copilot
- `.gemini/commands/` - Gemini CLI
- `.cursor/` - Cursor
- `.qwen/commands/` - Qwen Code
- And 11 more agent configurations...

---

## Key Conventions

### Coding Standards

**Python:**
- Python 3.11+ required
- Type hints encouraged but not enforced in current code
- Use `typer` for CLI commands
- Use `rich` for terminal output
- Follow PEP 8 style guidelines

**Scripts:**
- Bash: POSIX-compliant, use `#!/usr/bin/env bash`
- PowerShell: Use `-ErrorActionPreference Stop` for safety
- Both versions must provide identical functionality
- Return JSON for structured output
- Use `common.sh|ps1` for shared utilities

**Templates:**
- Markdown format
- YAML frontmatter for metadata
- Support variable substitution
- Preserve user customizations

### File Naming Conventions

**Scripts:**
- Bash: `kebab-case.sh`
- PowerShell: `kebab-case.ps1`
- Mirrored naming between bash/PowerShell

**Templates:**
- `*-template.md` for templates
- `*.md` for slash commands

**Specs:**
- Directory: `NNN-feature-name/` (auto-numbered)
- Files: `spec.md`, `plan.md`, `tasks.md`, `data-model.md`, etc.

### Version Management

**Current Version:** 0.0.22 (in `pyproject.toml`)

**Version Update Process:**
1. `.github/workflows/scripts/get-next-version.sh` calculates next version
2. `.github/workflows/scripts/update-version.sh` updates `pyproject.toml`
3. Release workflow creates GitHub release with updated version

**Semantic Versioning:**
- MAJOR.MINOR.PATCH format
- Currently in 0.0.x (pre-1.0)

### Environment Variables

**`SPECIFY_FEATURE`:**
Override feature detection for non-Git repositories. Set to feature directory name (e.g., `001-photo-albums`) when not using Git branches.

**Usage:** Must be set in agent context before `/speckit.plan` or follow-up commands.

---

## Testing and Validation

### Local Testing Workflow

**1. Install CLI Locally:**
```bash
# Clone the repository
git clone https://github.com/github/spec-kit.git
cd spec-kit

# Install dependencies
uv sync

# Test CLI
uv run specify --help
```

**2. Test Template Changes:**
```bash
# Generate release packages locally
./.github/workflows/scripts/create-release-packages.sh v1.0.0

# Copy to test project
cp -r .genreleases/sdd-claude-package-sh/. /path/to/test-project/

# Open AI agent in test project and validate
```

**3. Test Script Changes:**
```bash
# Bash scripts
cd scripts/bash
./create-new-feature.sh "test-feature"

# PowerShell scripts
cd scripts/powershell
pwsh -File create-new-feature.ps1 -FeatureName "test-feature"
```

### Quality Checks

**Pre-commit Checks:**
- Markdown linting (markdownlint-cli2)
- Script syntax validation
- Template variable validation

**CI/CD Validation:**
- `.github/workflows/lint.yml` - Markdown linting
- `.github/workflows/release.yml` - Release automation
- `.github/workflows/docs.yml` - Documentation build

### Agent Testing

**Test with Multiple Agents:**
When making changes that affect slash commands or templates, test with:
- Claude Code (primary)
- GitHub Copilot
- At least one TOML-based agent (Gemini or Qwen)

**Validation Points:**
- Command discovery
- Script execution
- Handoff transitions
- Context file updates

---

## Common Development Tasks

### Adding a New Slash Command

1. **Create command file:**
   ```bash
   touch templates/commands/speckit.newcommand.md
   ```

2. **Add YAML frontmatter:**
   ```yaml
   ---
   description: "Brief description of command"
   handoffs:
     - label: "Next step"
       agent: speckit.nextcommand
       prompt: "Transition prompt"
       send: true
   scripts:
     sh: scripts/bash/script-name.sh $ARGUMENTS
     ps: scripts/powershell/script-name.ps1 -Args $ARGUMENTS
   ---
   ```

3. **Write command content:**
   - Provide clear instructions for AI agent
   - Reference templates and examples
   - Use placeholders: `$ARGUMENTS`, `{SCRIPT}`, `{ARGS}`

4. **Test with agents:**
   - Generate release packages
   - Copy to test project
   - Validate in multiple agents

### Updating the CLI

**Main file:** `src/specify_cli/__init__.py`

**Adding a command:**
```python
@app.command()
def newcommand(
    arg: str = typer.Argument(..., help="Description"),
    option: bool = typer.Option(False, help="Description")
):
    """Command description."""
    # Implementation
```

**Adding an agent:**
Update `AGENT_CONFIG` dictionary:
```python
AGENT_CONFIG = {
    "newagent": {
        "name": "New Agent",
        "folder": ".newagent/commands",
        "url": "https://example.com/install",
        "cli_required": True,
    },
    # ... existing agents
}
```

**Update script integration:**
Add agent detection in `update-agent-context.sh|ps1` if needed.

### Modifying Templates

**Template location:** `templates/`

**Best practices:**
- Preserve placeholder structure
- Maintain consistent formatting
- Update all agent variants if needed
- Test with `specify init` locally

**Example modification:**
1. Edit `templates/spec-template.md`
2. Generate release packages: `./.github/workflows/scripts/create-release-packages.sh v1.0.0`
3. Copy to test project
4. Validate with `/speckit.specify`

### Updating Scripts

**Script locations:**
- Bash: `scripts/bash/`
- PowerShell: `scripts/powershell/`

**Synchronization requirement:**
Both bash and PowerShell versions must provide identical functionality.

**Testing checklist:**
- [ ] Bash version works on Linux
- [ ] Bash version works on macOS
- [ ] PowerShell version works on Windows
- [ ] PowerShell version works on Linux (pwsh)
- [ ] JSON output format identical
- [ ] Error handling consistent

### Release Process

**Automated via `.github/workflows/release.yml`:**

**Triggers:**
- Push to `main` branch affecting `memory/`, `scripts/`, or `templates/`
- Manual workflow dispatch

**Steps:**
1. Get next version number
2. Check if release already exists
3. Create 32 release packages (16 agents × 2 script types)
4. Generate release notes
5. Create GitHub release
6. Update `pyproject.toml` version

**Manual release:**
```bash
# Trigger via GitHub Actions UI
# Or tag a commit:
git tag -a v0.0.23 -m "Release v0.0.23"
git push origin v0.0.23
```

---

## Important Considerations

### Cross-Platform Compatibility

**Script execution:**
- Bash scripts: Linux, macOS, WSL, Git Bash
- PowerShell scripts: Windows, Linux (pwsh), macOS (pwsh)
- Auto-detection in CLI based on platform

**Path handling:**
- Use `platformdirs` for system paths
- Use forward slashes in templates (works cross-platform)
- Test on Windows and Unix-like systems

### Agent-Specific Quirks

**Markdown Agents (Claude, Copilot, Cursor, etc.):**
- Use `$ARGUMENTS` placeholder
- Support full handoff workflow
- Standard slash command format

**TOML Agents (Gemini, Qwen):**
- Use `{{args}}` placeholder
- TOML-based command definitions
- Different file structure

**Amazon Q Developer:**
- Does NOT support custom arguments in slash commands
- Limited compatibility (⚠️ in README)
- Workarounds may be needed

### Template Managed Sections

Agent context files have auto-managed sections:
```markdown
<!-- SPECIFY_MANAGED_START -->
This section is automatically updated by scripts.
Do not edit manually.
<!-- SPECIFY_MANAGED_END -->

You can add custom content here.
It will be preserved across updates.
```

**Scripts that update managed sections:**
- `update-agent-context.sh|ps1`

**Preserved content:**
- Anything outside `SPECIFY_MANAGED_START/END` markers
- Manual additions are safe

### Security Considerations

**SSL/TLS:**
- Uses `truststore` for certificate verification
- `--skip-tls` flag available (not recommended)
- Proper HTTPS for GitHub API requests

**Script Execution:**
- Scripts are marked executable on Unix
- PowerShell scripts require execution policy
- No remote script execution

**Credentials:**
- GitHub token support via `--github-token` or env vars
- No credentials stored in repository
- Rate limiting handled gracefully

### Performance Optimization

**GitHub API:**
- Caches release information
- Handles rate limiting
- Shows progress for large downloads

**Template Extraction:**
- Efficient ZIP handling
- Minimal disk I/O
- Progress tracking for user feedback

### Common Pitfalls

1. **Forgetting to test both script variants**
   - Always test bash AND PowerShell versions
   - Functionality must be identical

2. **Breaking template placeholders**
   - Don't modify `$ARGUMENTS`, `{SCRIPT}`, etc.
   - Test placeholder substitution

3. **Ignoring managed sections**
   - Don't manually edit between `SPECIFY_MANAGED_START/END`
   - Use scripts for updates

4. **Not updating agent configurations**
   - When adding agents, update all relevant locations
   - Test with the actual agent

5. **Version mismatch**
   - Let release workflow handle version updates
   - Don't manually edit version in multiple places

---

## Contributing

### Prerequisites

- Python 3.11+
- uv (package manager)
- Git
- At least one supported AI coding agent
- Docker (optional, for dev containers)

### Development Setup

```bash
# Fork and clone
git clone https://github.com/YOUR_USERNAME/spec-kit.git
cd spec-kit

# Install dependencies
uv sync

# Test CLI
uv run specify --help

# Create feature branch
git checkout -b feature/my-feature
```

### Pull Request Guidelines

**Before submitting:**
- [ ] Test CLI commands work
- [ ] Test bash scripts (Linux/macOS)
- [ ] Test PowerShell scripts (Windows)
- [ ] Update documentation if needed
- [ ] Test with at least one AI agent
- [ ] Follow coding conventions
- [ ] Write descriptive commit messages

**AI Assistance Disclosure:**
If using AI assistance (ChatGPT, Copilot, etc.), disclose in PR:
- Extent of AI usage
- What was AI-generated vs. manual
- Testing and validation performed

**Examples:**
> This PR was written primarily by GitHub Copilot.

> I consulted Claude to understand the codebase but the solution was fully authored manually.

### Code Review Process

1. Automated checks run (linting, etc.)
2. Maintainer review
3. Feedback and iteration
4. Approval and merge

---

## Troubleshooting

### Common Issues

**Issue: `specify` command not found**
- Solution: Install with `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git`
- Check: `uv tool list` should show `specify-cli`

**Issue: Scripts not executable**
- Solution: `chmod +x scripts/bash/*.sh`
- Or use `ensure_executable_scripts()` in CLI

**Issue: GitHub API rate limiting**
- Solution: Use `--github-token` flag or set `GH_TOKEN`/`GITHUB_TOKEN` env var
- Check: Rate limit status at https://api.github.com/rate_limit

**Issue: Agent commands not found**
- Solution: Verify agent is installed and in PATH
- Run: `specify check` to verify installations

**Issue: Template extraction fails**
- Solution: Check network connection and GitHub access
- Try: `--debug` flag for detailed output
- Alternative: `--skip-tls` (not recommended)

**Issue: PowerShell execution policy**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Debug Mode

Enable detailed logging:
```bash
specify init my-project --debug
```

Provides:
- HTTP request/response details
- File operation logging
- Script execution output
- Error stack traces

### Getting Help

**Documentation:**
- README.md - Quick start and overview
- spec-driven.md - Methodology deep-dive
- AGENTS.md - Agent integration guide
- CONTRIBUTING.md - Contribution guidelines

**Support:**
- GitHub Issues: https://github.com/github/spec-kit/issues
- Discussions: https://github.com/github/spec-kit/discussions

**Maintainers:**
- Den Delimarsky ([@localden](https://github.com/localden))
- John Lam ([@jflam](https://github.com/jflam))

---

## Quick Reference

### CLI Commands

```bash
# Initialize project
specify init <project-name> [--ai <agent>] [--script <sh|ps>]

# Initialize in current directory
specify init . [--force]
specify init --here [--force]

# Check installed tools
specify check

# Show version
specify version

# Help
specify --help
```

### Slash Commands

```
/speckit.constitution    # Establish project principles
/speckit.specify        # Create feature specification
/speckit.clarify        # Clarify requirements [Optional]
/speckit.plan           # Generate implementation plan
/speckit.tasks          # Break down into tasks
/speckit.analyze        # Cross-artifact analysis [Optional]
/speckit.implement      # Execute implementation
/speckit.checklist      # Generate quality checklists
/speckit.taskstoissues  # Convert tasks to GitHub issues
```

### Key File Paths

```
src/specify_cli/__init__.py          # CLI implementation
templates/commands/                  # Slash commands
scripts/bash/                        # Bash automation
scripts/powershell/                  # PowerShell automation
memory/constitution.md               # Constitution template
pyproject.toml                       # Package config
.github/workflows/release.yml        # Release automation
```

### Supported Agents

Claude Code, GitHub Copilot, Gemini CLI, Cursor, Qwen Code, opencode, Codex CLI, Windsurf, Kilo Code, Auggie CLI, Roo Code, CodeBuddy CLI, Amp, SHAI, Amazon Q Developer (limited)

---

## Additional Resources

- **Official Documentation:** https://github.github.io/spec-kit/
- **Repository:** https://github.com/github/spec-kit
- **License:** MIT
- **Python Version:** 3.11+
- **Current Version:** 0.0.22

---

*Last Updated: 2025-11-15*
*This file is maintained for AI assistants working with the Spec Kit codebase.*
