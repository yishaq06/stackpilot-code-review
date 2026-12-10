![StackPilot](assets/stackpilot-banner.png)

# StackPilot Code Review (free)

**Make your AI agent review code like a senior dev.**

One free agent skill that reviews your changes in **Laravel, Flutter and React** projects
and ranks what it finds as `BLOCKER`, `MAJOR`, `MINOR` or `NIT`, with the exact fix for each.
Works with Claude Code, Cursor, GitHub Copilot and any AI chat.

It catches the bugs that slip through most often:
missing authorization and N+1 queries in Laravel, `BuildContext` after `await` and undisposed
controllers in Flutter, and broken `useEffect` dependencies and index keys in React.

See a real-style result in [examples/sample-review.md](examples/sample-review.md).

## Install (1 minute)

Run these from the root of your project.

**Claude Code**
```bash
mkdir -p .claude/skills
cp -r path/to/stackpilot-code-review-free/.claude/skills/code-review .claude/skills/
```
Then type `/code-review`, or just ask "review my changes".
To use it in every project, copy it to `~/.claude/skills/` instead.

**Cursor**
```bash
mkdir -p .cursor/rules
cp path/to/stackpilot-code-review-free/.cursor/rules/stackpilot-code-review.mdc .cursor/rules/
```
Then ask "review my changes" in Agent mode.

**GitHub Copilot (VS Code)**
```bash
mkdir -p .github/prompts
cp path/to/stackpilot-code-review-free/.github/prompts/code-review.prompt.md .github/prompts/
```
Then type `/code-review` in Copilot Chat.

**Anything else (ChatGPT, Codex, Gemini, Windsurf)**
Paste [code-review-prompt.md](code-review-prompt.md) into the chat, then paste your diff
(`git diff | pbcopy` on macOS).

> Folders that start with a dot are hidden on macOS and Linux.
> Press `Cmd+Shift+.` in Finder or use `ls -a` to see them.

## What it checks

| Stack | Examples |
|---|---|
| Any | Secrets in code, unescaped user input, swallowed errors, missing tests |
| Laravel | Missing policies, IDOR, mass assignment, N+1 queries, writes without transactions |
| Flutter | `BuildContext` after `await`, undisposed controllers, work in `build()`, unsafe `!` |
| React | `useEffect` bugs, XSS, index keys, `any` and unsafe casts |

## Want the full kit?

This free skill is a sample of **StackPilot**. The paid packs give your agent:

- **20+ checks per stack** in the review skill, not 4 or 5
- **Project rules** in `CLAUDE.md`, `AGENTS.md`, Cursor and Copilot formats, so the agent writes better code in the first place
- **15 skills** in total: build a feature, safe migrations, Pest tests, widget tests, release checklist, React performance audit, bug hunt, plan before code, commits and PRs
- Free 1.x updates

**Full Pack (all 3 stacks) $39 · single-stack packs $19 · Team License $99**
👉 [whop.com/stackpilot-f697](https://whop.com/stackpilot-f697)

## Feedback

Found a false positive or a check you want added? Open an issue.

## License

MIT for this free sample. See [LICENSE](LICENSE).
