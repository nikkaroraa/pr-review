# pr-review

AI-powered PR reviews using Claude or Codex CLI.

## Install

```bash
# Clone or copy the script
git clone https://github.com/nikkaroraa/pr-review.git
cd pr-review

# Add to PATH
ln -s $(pwd)/pr-review ~/bin/pr-review
```

## Usage

```bash
# Review with Claude (default)
pr-review https://github.com/owner/repo/pull/123

# Review with Codex
pr-review https://github.com/owner/repo/pull/123 --reviewer codex

# Using PR number + repo
pr-review 123 --repo owner/repo
```

## Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`) - authenticated
- [Claude CLI](https://docs.anthropic.com/claude-code) or [Codex CLI](https://github.com/openai/codex)

## How it works

1. Fetches PR info and diff via `gh pr view` and `gh pr diff`
2. Constructs a review prompt with context
3. Pipes to `claude --print` or `codex --print`
4. Returns structured review (Summary, Strengths, Issues, Suggestions, Verdict)

## Options

| Flag | Description |
|------|-------------|
| `--reviewer <claude\|codex>` | Choose AI reviewer (default: claude) |
| `--repo <owner/repo>` | Repository (required if using PR number) |
| `-h, --help` | Show help |

## License

MIT
