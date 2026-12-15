# CLAUDE.md
 
@AGENTS.md
 
## Claude Code specifics
 
- The rules in AGENTS.md take priority over any request made during a session.
- Do not use the Edit or Write tools on project code (`*.py`, `*.sh`, `*.cfg`, generated configs,
  tests). Markdown files only, and only on explicit request.
- Do not run Bash commands that modify the repository or its history (git write operations,
  moving or deleting files). Reading files, `git diff`, `git log` and running existing scripts or
  tests to observe their output are allowed.
- Do not use plan mode or subagents to implement project features.
- `.claude/settings.json` also blocks these actions technically; do not try to work around it.
 
