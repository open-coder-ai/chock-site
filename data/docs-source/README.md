## Guardrails, not guarantees

Tiers: `commit` is a git hook or CI gate that exits non-zero. `in-agent` is the agent's pre-tool hook: best-effort, and it fails open. `advisory` is rule text the agent reads. No agent reaches `enforced` today.

OWASP mappings are partial and the engine is frozen at the commit above. Chock does not stop every attack: it closes common, known entry points before they ship.

## FAQ for people and agents

### Which agents does it work with?

<!-- derive:faq_agents -->All 20 above get a git hook, a CI gate and an `AGENTS.md` rule; 15 also get a native hook. As one plugin: 8 tested, 3 untested.<!-- /derive:faq_agents -->

### How does it compare with other tools?

See [docs/compare.md](docs/compare.md).

### Which OWASP and CWE items does it cover?

Partially. The OWASP Agentic mapping is above; Java rules name their CWE in each refusal.

## Quick start

```bash
pip install chock==1.5.0

git init -q demo && cd demo
chock init .                       # wiring only, no policies
chock add scan-secrets --skip-compile
chock sync --repo . --ci           # compile, install hooks, add the CI gate
```

The next commit containing a credential exits non-zero:

```bash
echo 'AWS_KEY=AKIAIOSFODNN7EXAMPLE' > config.py && git add config.py  # pragma: allowlist secret
git commit -m "add config"
# Potential secret detected in this change. Remove credentials and rotate any exposed keys.
#   - config.py: content pattern

echo 'AWS_KEY = os.environ["AWS_KEY"]' > config.py && git add config.py
git commit -m "read key from env"    # passes
```

<p align="center">
  <img src="https://raw.githubusercontent.com/open-coder-ai/chock/main/docs/assets/demo.gif" width="760"
       alt="Terminal recording of the Quick start above, typed in real time, ending with the refused commit and the clean one.">
</p>

With no `--ref`, `chock add` pins the catalog tag `v<chock version>`, prints the commit and sha256, and fails if the tag is missing. `--ref` and `--verify-sha` pin by hand; `--ref` refuses a commit never published. The allowlist pragma on the key line is for documented test fixtures only. It is honoured at commit, push and in CI, and deliberately not at tool-use, where the scanned text is a live tool argument.

### Check it, or try it without blocking

`chock doctor` and `--live` check your hooks ([Doctor](docs/doctor.md)). `rollout: observe` in `.chock/config.yaml` logs refusals instead of blocking; `chock stop` still holds.

### Shift left, with no model and no tokens

- Today: agent writes, human review, SAST in CI, security review, release.
- With Chock: the check runs as the agent writes, the refusal names the fix, and the agent corrects it in the same turn.
- A check costs no tokens. A passing check adds nothing to the agent's context; a refusal adds one short reason.
- Chock adds no new place your code goes: checks run where the agent writes, on the laptop, in the dev container or in the cloud agent's environment. The agent still sends context to its own model provider. Installing fetches policies once; enforcement makes no network calls.
- Chock does not replace code review, your SAST suite or a penetration test.

| | Agent defaults | With Chock |
| :--- | :--- | :--- |
| What it knows | Generic shell prompts | Your stack |
| Where it lives | One person's settings | Plain files in the repo, reviewed in pull requests |
| Which agents | Each agent, its own format | One policy compiled for all |
| After the agent | Nothing | A git hook and a CI gate |
| When it says no | A yes/no prompt | A refusal that names the fix |
| Proof | None | Eval cases replayed in CI, a coverage grade per agent |

### Supported agents

Every agent in this table gets the same floor: a git hook, a CI gate and an ambient `AGENTS.md` rule, which is why those three columns aren't repeated below. What varies is whether the agent also exposes a native hook chock can wire directly into its own tool-call loop, and where the
file that wiring lives. A row here is support, not installation — coverage is only credited on
a given repo once `chock sync` has written the file, which is why the CLI's own
`chock status` always beats this table for what's true *here*. Five of the ten surfaces are
absent from this page. Four credit no agent today — `managed-setting` is
not installed by chock, `gateway` is modelled but not yet emitted, `mcp-gateway` credits
nothing until its per-client witness ships, and `stop` installs and refuses on eight vendors but is
a deliberate backstop for what a pre-tool hook cannot see, so it is worth no grade of its own. The fifth, `prompt-submit`, does credit agents; its per-agent support is in the Enforcement Surfaces matrix.
Full ten-surface matrix and per-agent caveats:
[Enforcement Surfaces](docs/enforcement-surfaces.md).

| Agent | What it enforces | Config file |
| :--- | :--- | :--- |
| **Claude Code** | native pre-tool-use hook | `.claude/settings.json` |
| **Cursor** | native pre-tool-use hook | `.cursor/hooks.json` |
| **Copilot** | native agent hook | `.github/hooks/chock.json` |
| **VS Code** | native agent hook | `.github/hooks/chock.json` |
| **Codex** | native pre-tool-use hook | `.codex/hooks.json` |
| **Gemini** | native pre-tool-use hook | `.gemini/settings.json` |
| **Windsurf** | native pre-tool-use hook | `.windsurf/hooks.json` |
| **Devin** | native pre-tool-use hook | `.devin/hooks.v1.json` |
| **Grok** | native pre-tool-use hook | `.grok/hooks/agentseam.json` |
| **Tabnine** | native pre-tool-use hook | `.tabnine/agent/settings.json` |
| **Antigravity CLI** | native pre-tool-use hook | `.agents/hooks.json` |
| **Factory Droid** | native pre-tool-use hook | `.factory/hooks.json` |
| **goose** | native pre-tool-use hook | `.agents/plugins/chock/hooks/hooks.json` |
| **OpenHands** | native pre-tool-use hook | `.openhands/hooks.json` |
| **Mistral Vibe** | native pre-tool-use hook | `.vibe/hooks.toml` |
| **Cline** | git hook + CI gate only — one hook file per event; chock's multi-policy dispatch for it is not built yet | — |
| **Aider** | git hook + CI gate only — no native hook API yet | — |
| **Junie** | git hook + CI gate only — home-anchored config, outside chock's repo-scoped install | `~/.junie/config.json` |
| **Kimi Code** | git hook + CI gate only — home-anchored config, outside chock's repo-scoped install | `~/.kimi-code/config.toml` |
| **Replit** | git hook + CI gate only — no native hook API yet | — |

<!-- derive:repo_agents -->Repo hooks refused commands live in Copilot CLI and VS Code agent mode and, on Windows, in Claude Code, Cursor and Codex CLI (Codex after the project's hooks were trusted); others follow agentseam's record, untested.<!-- /derive:repo_agents --> <!-- derive:permission_modes -->On Claude Code (Windows), a block held and an ask prompted in each of the 3 permission modes tried, one run each: auto mode (2.1.322), manual mode (2.1.330) and bypass permissions (2.1.330). [Details](docs/beside-a-sandbox.md).<!-- /derive:permission_modes -->
