# whence

*Whence came this pull request?*

**Trace every PR back to the agent, machine, and terminal tab that made it — so you can jump straight back to the session that's still running.**

If you drive a lot of AI coding agents (Claude Code, Codex) across several
machines and a wall of [cmux](https://cmux.com) tabs, your PR queue turns into a
black box: every PR is opened by the same bot, and there's no way to tell *which
agent, on which machine, in which tab* pushed it. When something needs a
follow-up you have no idea which of your twelve open sessions to go ask.

`whence` fixes that. On every PR it stamps:

- **Color-coded queue labels** — the agent (any cmux agent — `claude`, `codex`,
  `opencode`, `gemini`, `cursor`, …), the machine (any name you choose), the cmux
  **workspace** name, and the **tab** title — so the queue is legible at a glance.
  (Two tabs sharing a title get the cmux `surface:N` ref appended so you can still
  tell them apart.)

  Every PR gets all five numbered identity labels (`1·` agent, `2·` host, `3·` workspace,
  `4·` tab, `5·` route), always in that format. When the terminal client is known,
  Whence also adds an optional `6·` client label (`cmux`, `orca`, or `herdr`). A value
  whence cannot learn is
  `unknown` rather than a missing label: an unnamed workspace is `3·unknown`
  (cmux auto-titles it after one of its tabs, which would read as a wrong
  workspace name), and a PR pushed from a shell no agent owns is
  `1·unresolved` with route `5·shell`. PRs opened by CI bots (a GitHub Actions
  version bump, say) never pass through whence on a host, so they carry no
  labels. `whence --check-labels OWNER/REPO` lists open PRs whose labels are
  missing or inconsistent.
### No footer on a public repository

The footer carries the working directory, the host, the session id and the
terminal ids. whence reads the repository's visibility before every stamp and
leaves the footer off a public repository, or one whose visibility it cannot
read, removing any footer an earlier stamp left there. Labels still go up, and
the full provenance stays in the local branch ledger
(`~/.config/whence/branch-ledger.json`). A private repository keeps its
footer. To publish it on public repositories too, set
`"public_footer": true` in the config.

### Keeping names you can\'t publish off a public PR

cmux derives a tab\'s title from the agent\'s prompt, so a title like *"port the
AcmeSynth reverb"* would otherwise land verbatim as a label — and in the footer — on a
public PR. Two facts make this need handling in whence: cmux offers **no way to
rename a tab** (there is a `workspace.rename` RPC but no surface equivalent), and a
label, once created, lingers in the repo\'s label picker even after it\'s pulled
off a PR.

Outside a repository GitHub reports as private (a public repository, or one whose
visibility cannot be read), the workspace and tab labels are published as
`unknown` regardless of the denylist; the agent, machine, launcher and terminal
labels are unaffected. Set `"public_session_labels": true` to publish the titles
on public repositories too.

Set a **denylist** in the config — case-insensitive substrings:

```json
"denylist": ["acmesynth", "widgetworks", "unreleased-codename"],
"redact_placeholder": "(redacted)"
```

Any tab or workspace title containing one of these is scrubbed **before** it can
become a label or appear in the footer. It fails closed (a title that merely
embeds a denied token is redacted), and it only ever touches the free-form *name*
fields — the session id, resume command, and jump/relaunch surface UUIDs are opaque
handles, never names, so a redacted PR is still fully navigable. A denied tab keeps
its name-free cmux ref (`surface:16`) as its label where one is available; a denied
workspace drops to the placeholder.

Redaction stops whence from *creating* a denied label. To remove ones that already
leaked (created before you added the term, or by another tool), run:

```bash
whence --gc-labels owner/repo     # deletes every repo label that trips the denylist
```

It\'s explicit and per-repo on purpose — deleting a label removes it from every PR
at once, so it never runs on a timer.

**On renames after a PR is opened:** the label is **frozen at stamp time** — it
records what the tab was called when it opened the PR, and does not chase later
renames (a label that mutates as you work is noise, not signal). A re-stamp
*replaces* the old label rather than stacking a second one, but nothing triggers it
automatically; run `whence --resync` from that tab to refresh its open PRs to the
current name. The denylist is the one thing that always wins, at every stamp.

- **A visible "🔎 Provenance" footer** in the PR body with the **session id**,
  the exact **resume command** (`claude --resume …` / `codex resume …`; when the
  session lives in a non-default config home, such as a subrouter proxy's
  `CLAUDE_CONFIG_DIR`, the line is prefixed with it —
  `CLAUDE_CONFIG_DIR="$HOME/…" claude --resume …` — and the home is stamped as
  `config_home`, so the session resumes from any shell), the
  restorable **`claude.ai/code` URL**, and a **jump-to-tab** command
  (`cmux focus-pane --pane … --workspace …`). It can also link one or more committed **goal or
  planning documents**, so the implementation remains traceable to its intent.
  Launchers can also stamp a stable **workstream**, **launcher**, **route**, and
  **router**. Agent identity stays separate from transport, so `codex` through
  `subrouter` on `m3` is not confused with a different kind of agent.
  The same footer marker carries its visible recovery facts as JSON, so tools
  such as Shipyard can read them without scraping prose.

![What whence adds: color-coded queue labels and a provenance footer that links back to the session](docs/hero.png)

## Why it exists

Multi-agent, multi-machine development is fast but disorienting. You kick off
work in one tab, switch to another, come back an hour later to a queue of PRs and
no memory of which was which. The one thing you always want is **"take me back to
the session that did this."** That requires four facts, captured at push time,
attached to the PR:

| Fact | Where it comes from |
|------|---------------------|
| Which agent | `WHENCE_AGENT`, then cmux `CMUX_AGENT_LAUNCH_KIND` (or provider fallback) |
| Which machine | a one-token `~/.config/whence/host-label` you set per machine |
| Which tab | `cmux rpc surface.list` → the tab's human name |
| How to resume it | `cmux surface resume get` → the exact relaunch command, for **any** agent |
| Which durable workstream | `WHENCE_WORKSTREAM_ID` from the launcher/work ledger |
| How it was launched/routed | `WHENCE_LAUNCHER`, `WHENCE_ROUTE`, and `WHENCE_ROUTER` |

The clever bit: cmux already stores the exact restore command per tab, so Codex
and Claude are handled by the *same* code path — no agent-specific guessing.

## Setup & scope — install once, opt in per repo

`whence` is a single script, not a background service. **Nothing runs until you
run it** (or wire a hook). Setup is **once per machine**:

```bash
git clone https://github.com/danielraffel/whence     # put `whence` on your PATH
whence --setup --host m3                               # name this machine + install the every-PR hook
# also needs: python3, a GitHub CLI (gh or ghapp), and cmux for the tab/session fields
```

`whence --setup` is the guided one-shot: it names the machine, writes the config
(auto-selecting `gh` or `ghapp` based on what's installed), installs the
every-future-PR hook, and prints exactly **which PR commands it will catch** on
this machine. Prefer to do it in pieces? `whence --init` (config),
`echo m3 > ~/.config/whence/host-label` (name), `whence --install-hook` (hook)
are the same steps by hand.

After that it works in **every repo you run it in** — there is no per-repo
install. GitHub labels are per-repo, so the first time it stamps in a given repo
it auto-creates the `agent` / `machine` / `tab` labels there; you never make
labels by hand.

If setup selected `ghapp` but that App is not installed on a private repository,
Whence performs a read-only repository preflight and uses the ambient `gh`
identity for that repository only after `gh` proves access to the same canonical
`owner/name`. The switch is limited to GitHub's explicit missing-repository or
integration-access errors; network and general authentication failures remain
failures. Setting `WHENCE_GH` is an explicit override and disables this fallback.

**Will it stamp all my repos, or just one?** Entirely up to how you wire the
auto-stamp — and you can scope it either way:

| You want… | Do this |
|-----------|---------|
| Stamp by hand, any repo | run `whence --apply` when you want |
| Auto-stamp **every** repo | a global shell alias or Claude Code hook (`~/.claude/settings.json`) running `whence --auto` |
| Auto-stamp **one** repo | a project hook in that repo's `.claude/settings.json` |
| Turn it off in **one repo**, instantly | drop an empty `.whence-off` file in that repo's root (`touch .whence-off`) — gitignore it to keep it private, or commit it to disable for everyone |
| Global hook, but **skip** some repos | `"repos": {"mode":"deny","list":["owner/secret"]}` in config |
| Global hook, but **only** certain repos | `"repos": {"mode":"allow","list":["owner/a","owner/b"]}` |

So there are two independent off-switches for repos: a **`.whence-off` file in the
repo** (local, instant, no config) and the **`repos` list in your global config**
(central). Either one turns it off.

`whence --auto` is the hook-safe mode: it applies quietly and **exits without
touching anything** if the repo is excluded or the branch has no PR yet — so one
global hook is safe to leave on everywhere and gate per-repo from config.

## Use

```bash
# preview what would be stamped (no changes):
whence --pr 1234

# stamp it:
whence --pr 1234 --apply

# or let it find the PR for the current branch:
whence --apply
```

Re-running is idempotent — it replaces its own labels/footer, never piling up.

### Auto-stamp on every PR

There are two triggers; they're idempotent, so use either or both.

**Reliable — your agent's own hook.** An agent hook fires *in the agent's
process*, so it always runs regardless of how the agent shells out. It's the
dependable choice for "every PR this agent opens gets stamped." One command wires
it:

```bash
whence --install-agent-hook          # Claude + Codex, both global
whence --install-agent-hook claude   # just Claude
whence --install-agent-hook codex    # just Codex
```

Claude Code reads user settings from `$CLAUDE_CONFIG_DIR` when it is set, so a
session launched with its own config dir (an account or proxy router, for example)
never sees `~/.claude/settings.json`. The Claude hook is therefore also wired into
the current `CLAUDE_CONFIG_DIR` and into every existing directory matched by the
colon-separated globs in `WHENCE_CLAUDE_CONFIG_DIRS`
(`WHENCE_CLAUDE_CONFIG_DIRS='~/.router/claude-proxy/*' whence --install-agent-hook claude`).

It writes a small `pr-hook.sh` and registers a `PostToolUse` hook that runs
`whence --hook` — which reads the tool call and stamps only when the command
actually opened a PR (`gh`/`ghapp pr create`, `shipyard pr`, `pulp pr`). Both are
**global, once per machine**: Claude via `~/.claude/settings.json`, Codex via
`~/.codex/hooks.json` (or `$CODEX_HOME/hooks.json`) — no per-repo install. Codex gates hooks behind trust, so
it asks you to trust the whence hook once on its next run. (cmux also wires
Claude's hooks automatically.) See
[`examples/claude-code-hook.md`](examples/claude-code-hook.md) for the manual form.
The parser follows real command wrappers too: `timeout`/`setsid`/`nohup`/`exec`, command
variables such as `$GHAPP`, and nested `bash|zsh|sh -c '…'` payloads. A detached
`nohup bash -lc 'cd /worktree && shipyard pr'` therefore still records the exact
worktree before the background command can open its PR.

**Self-heal for sessions with their own config dir.** Once you have run
`--install-agent-hook` (so `~/.config/whence/pr-hook.sh` exists), whence also
checks, each time the shell wrapper or the agent hook runs it, whether the agent
session it is running inside reads a config dir that lacks the hook: Claude's
`$CLAUDE_CONFIG_DIR` (else `~/.claude`) when `CLAUDECODE=1`, Codex's
`$CODEX_HOME` (else `~/.codex`) when `CODEX_THREAD_ID` is set. If it does, whence
adds the same entry `--install-agent-hook` would and prints one line to the
command's stderr. The rules:

- **Only where you opted in.** No `pr-hook.sh`, no action. A repo with
  `.whence-off` or outside your `repos` scope is skipped.
- **Only a recognized dir.** The dir must be yours, not a symlink, under `$HOME`
  (or matched by `WHENCE_CLAUDE_CONFIG_DIRS`), and already hold that agent's files
  (`settings.json`/`.claude.json`/`projects`, or Codex's `config.toml`). A
  symlinked `settings.json` is never replaced.
- **Never destructive.** The write is atomic (temp file + rename, permissions
  kept, every other key preserved). A malformed file is left untouched and
  reported once. If the agent saves the file while whence is writing, whence drops
  its write and tries again on a later run.
- **Opt-outs are respected.** `WHENCE_AUTOINSTALL=0` in the environment, or
  `"agent_hook_autoinstall": false` in the config, turns it off. A file with
  `"disableAllHooks": true` is left alone. If you remove the hook from a file
  whence has seen wired, whence treats that as your choice and leaves it out
  until you run `--install-agent-hook` again.
- **Cheap.** The verdict is cached in `~/.config/whence/self-heal.json`, keyed on
  the file's inode, size and mtime. When nothing changed it costs a few `stat`s and
  one small read: no process, no network, no write. Installs and refusals are logged
  to `~/.config/whence/self-heal.jsonl`.
- **Counts on the next session, not this one.** whence does not rely on the running
  agent reloading its settings (Claude Code may only apply hook changes at its
  next session start); the current PR is stamped by the wrapper that noticed the
  gap. Codex asks you to trust the hook once.

`whence --self-heal <dir>` runs the same check and prints what it did as JSON.

**Best-effort, zero per-agent config — the shell hook.**

```bash
whence --install-hook          # once per machine
```

This wraps the *command that opens the PR* with a small **shell function**
(written to `~/.config/whence/hook.sh`, sourced from `~/.zshenv`) that stamps the
branch's PR right after. It covers **every common way a PR gets opened** —
`gh pr create`, `ghapp pr create`, `shipyard pr`, `pulp pr` (whichever you have)
— with no per-agent config and no Shipyard dependency. A function beats `PATH`
(so a `.zshrc` PATH reorder can't shadow it). The hook resolves each real
executable lazily when its same-named function is invoked, then calls that
absolute path (late `.zshrc` PATH entries work; no zsh recursion or double-stamp).

For the long-running orchestrators (`shipyard pr` and `pulp pr`), the wrapper
also captures the repo, branch, exact HEAD, and live provenance **before** the
real command starts, then launches the bounded targeted retry in parallel. The
PR can therefore be stamped as soon as GitHub exposes it while the orchestrator
is still building or waiting to merge. The post-command path does not run a
whole-ledger sweep: the exact retry already owns this branch, and a synchronous
global scan could block or outlive the agent. The command's exit status is
unchanged.

Launchers are covered too. `timeout 900 shipyard pr`, `nohup env X=1 shipyard pr`
and the like exec the real binary, which a function alone would never see, so the
hook also wraps `timeout`, `gtimeout`, `nohup` and `env`: each looks past its own
options, assignments and durations to the command it runs and captures (or stamps)
it exactly as if it had been typed bare. Any other command, such as
`timeout 5 grep shipyard pr`, passes straight through.

Its limit, honestly: it only fires in shells that load your init file, so it
catches PRs you open in a normal terminal and in agents whose command shell
sources `~/.zshenv` — but an agent that runs commands in a bare shell
(`bash -c`, no rc) won't trigger it. That's why the agent hook above is the
reliable path; the shell hook is a convenient net for everything else. Over-firing
is harmless (whence no-ops when the branch has no PR). Uninstall with
`whence --uninstall-hook`.

> **zsh note:** `whence` is a zsh builtin (like `which`), so at an interactive
> zsh prompt run **`command whence …`** (or the full path) to reach this tool.
> The hooks already do this internally; it only matters when you type it by hand.

Why a command shim and not "an agent hook": each agent's hook system is a
*different* config, and most of cmux's agents have no PR-time hook at all. The PR
command is the one layer they all share. The shim runs in the agent's own shell,
so the session/tab it captures is real; it never blocks or changes the PR
command's result; and because stamping is idempotent, it's safe even if a second
mechanism (below) also fires.

```bash
whence --print-hook            # see exactly what it would install, write nothing
```

The functions live in `~/.config/whence/hook.sh`, sourced by a clearly-marked
block in `~/.zshenv` (and `~/.bashrc` if present). `whence --uninstall-hook`
removes both.

**Keep a tab's PRs current.** whence captures the tab title at PR-open. If you
rename a tab later and want its already-open PRs updated, run `whence --resync`
from that tab — it finds this tab's open PRs (by the surface id already in their
footers — no tracking, no daemon) and re-stamps them with the current name.

**Other ways** (optional; they coexist with the shim — stamping is idempotent):

- **Claude Code / Codex hook** — if you'd rather trigger from the agent. See
  [`examples/claude-code-hook.md`](examples/claude-code-hook.md).
- **Merge orchestrators** (e.g. Shipyard) — stamp centrally at the PR-open step.
  See [`examples/shipyard.md`](examples/shipyard.md).
- **As an agent skill** — [`skill/SKILL.md`](skill/SKILL.md) tells an agent to
  stamp its PR right after opening it.

### Catching every PR — read the output, then sweep

**Never infer the repo or branch from the current directory.** An agent's hook
runs in the *session's* project root, which is not the worktree the command ran
in — so a PR shipped from a worktree resolves the wrong branch and is silently
dropped. Nothing warns you; the label just never appears.

Instead, whence reads the command's own **output**, which names the outcome no
matter what shelled out to what:

| the command printed | whence learns |
|---|---|
| `https://github.com/o/r/pull/123` (`gh pr create`, an orchestrator) | the repo **and** the PR — stamp it now |
| `To github.com:o/r.git` + `fix/x -> fix/x` (`git push`) | the repo **and** the branch — no PR yet, so remember it |

This is why it works for `gh`, `shipyard`, `pulp`, a bare `git push`, or a script
of your own: none of them can push code without saying where it went.

1. **Capture.** A push records `owner/repo#branch → {agent, host, workspace, tab,
   session}` into `~/.config/whence/branch-ledger.json`. The env is live at that
   moment, so the tab is captured correctly.

   When the command produced no output to read — a **backgrounded** `shipyard pr`
   hands the agent a task handle and opens the PR minutes later — whence falls back
   to the `cd` in the command text, which is the only thing left that names the
   worktree. It reads `cd X && …`, a `cd` on its own line, `cd "$WT"` against a
   variable the same command set, and `git -C X`. The fallback is command-local:
   it uses the cwd in force at the actual PR/push invocation, not a later `cd`
   used for cleanup or diagnostics. Quoted/search/print mentions of `shipyard pr`,
   `pulp pr`, or `git push` are data and do not create ledger entries.
   If an agent hook retains `CMUX_SURFACE_ID` but loses `CMUX_WORKSPACE_ID`, whence
   asks cmux which workspace owns that surface and restores the workspace label
   only when that workspace has an explicit custom name.
2. **Targeted retry.** If a PR-producing command returns before it can print a PR
   URL, whence starts a detached retry for that exact repo/branch. It polls for up
   to two minutes and stamps as soon as GitHub exposes the PR, without blocking
   the agent hook or scanning unrelated ledger entries. This closes the common
   20–60 second Shipyard creation gap instead of leaving the PR unlabeled until
   the global timer fires. The shell wrapper starts this retry before a
   long-running `shipyard pr`/`pulp pr`; PostToolUse remains a second path for
   commands that return promptly or run in shells without the wrapper.
   A capture is keyed to the exact commit it saw, and orchestrators commit on
   top of it before opening the PR (Shipyard adds `chore: bump versions`). The
   retry and the sweep therefore also accept a PR opened after the capture whose
   head provably *descends* from the captured commit, checked locally against the
   repository the capture ran in. An exact match still wins; a reused branch name
   whose history does not contain the captured commit never matches.

   The captured commit may also be *rewritten* before the PR opens: `shipyard pr
   --skip-skill-update` amends it to add a trailer, and an agent may amend or
   rebase onto a newer base. When neither rule above matches, whence accepts a PR
   opened within 24 hours after a recorded head was first captured when its head
   descends from that head, or carries it rewritten — a commit the PR adds (not
   one on a remote default branch) with the same `git patch-id --stable` and the
   same author name, email and date. A record keeps every head its claimant
   captured: a re-capture by the same native session moves the head and extends
   that history, and a provenance lock protects the identity fields, never the
   head. A capture from another session starts a fresh history, and a branch two
   sessions have claimed is refused by this rule rather than guessed.
3. **Sweep.** `whence --sweep` stamps any PR whose head branch is in the ledger
   but isn't stamped yet, using the *ledger's* provenance (the tab that made the
   branch) — never the sweeping machine's. It covers **merged and closed** PRs,
   not just open ones: an orchestrator that merges on green closes the PR within
   minutes, and those are exactly the PRs you later want to trace back.

The sweep runs on a **timer** (`whence --install-sweep`, every 10 min), not only
when an agent happens to fire the hook again — otherwise the last PR of a session
would wait forever for a next command that never comes. Once an entry is stamped
it is marked done, so a steady-state sweep costs no API calls. `whence --setup`
installs the timer for you; run it by hand any time with `whence --sweep`.
Each pass has a hard item/time budget and resumes after a durable fair cursor on
the next tick. A large or slow ledger therefore converges without one sweep
blocking an agent or monopolizing the timer.

**Finding a miss.** `whence --unstamped owner/repo [--limit N]` lists recent PRs
that carry no stamp, and for each one whether this machine's ledger holds a
capture (the sweep will stamp it) or none (no route on this machine saw it open).
It exits 1 when anything is unstamped. Ledgers are per machine, so run it on each.
To repair a PR nothing captured, run `whence --pr N --apply` from the checkout,
in the tab and session that opened it.

### Keeping several machines in sync

If you drive whence from more than one machine, you want a change made on *any*
one of them to reach the others — without caring which machine you edited on. The
repo is the source of truth; two mechanisms keep every machine current:

- **Automatic (self-update).** On its next sweep tick (every 10 minutes), each
  machine fast-forwards its own clone to the repo (throttled to once/day) and
  reinstalls the hook if anything moved. The agent hook never pulls, so it stays
  fast. A pull that fails retries on the next tick, and a stale `.git` lock left
  by a killed pull is removed when no git process is using the clone. Failures
  and removed locks are logged to `~/.config/whence/self-update.log`. A machine
  that was offline catches up on its own. Force it now with `whence --self-update`.
- **Instant (deploy fan-out).** Right after you push a change, `whence --deploy`
  pushes your local commits, then SSHes each host in `~/.config/whence/hosts`
  (one hostname per line) to pull + reinstall immediately. Unreachable hosts are
  skipped — they'll self-update on their next sweep. Shell-wrapper generation is
  deterministic: a reduced non-interactive SSH `PATH` cannot drop wrappers for
  tools that are available in the later interactive shell.

The host list is **personal** — it lives only in `~/.config/whence/hosts`, never
in the repo, because your fleet is yours. Most whence users run one machine and
never touch any of this; it's here for the multi-machine case.

#### Syncing your *config* across machines (denylist, colors, toggles)

The code syncs via the repo above, but `~/.config/whence/config.json` is
per-machine — so a denylist term you add on one machine wouldn't reach the others.
Point whence at a **private** git repo to fix that (keep it private: your denylist
names the very things you don't want public):

```bash
whence --init-config-repo git@github.com:you/whence-config.git
```

That clones the repo to `~/.config/whence/config-repo` and seeds it from this
machine. From then on:

- **Outbound** — `whence --push-config` writes your config to the repo and pushes.
  `whence --install-config-watch` arms a launchd watcher so an *edit auto-pushes
  the moment you save* — nothing to remember.
- **Inbound** — every machine pulls the repo on its **sweep tick** (the 10-minute
  timer it already runs). This is the offline catch-up: a machine that was asleep
  when you edited converges within ten minutes of waking. Force it now with
  `whence --pull-config`.

Only the **shareable** fields travel — the machine-local `gh` (which GitHub CLI
this box uses) is never overwritten, and identity lives in the separate
`host-label` file. It's loop-safe: a push commits only when the config actually
changed, and a pull writes only when it differs, so an edit propagates once and
settles. The repo doubles as a versioned **backup** of your config.

#### Set up a new machine (full recipe)

`whence --setup` covers a **solo** machine. To join a fleet that shares one config
+ backup, it's four commands, in order:

```bash
git clone https://github.com/danielraffel/whence               # put `whence` on PATH
whence --setup --host <name>                                   # config + PR hook + agent hooks + sweep timer
whence --init-config-repo git@github.com:you/whence-config.git # clone the shared config, pull the denylist
whence --install-config-watch                                  # auto-push config edits from this machine
```

The first two lines are all a standalone machine needs. The last two opt it into
the shared, backed-up config: after them, this machine **pulls** fleet config on
its sweep tick and **pushes** any edit you make here. Nothing else to wire — the
`gh`/`ghapp` CLI, `python3`, and `cmux` are the only prerequisites.

## Configure anything — one file, every knob

Everything is on by default; turn off whatever you want. Run **`whence --init`**
to drop a fully-populated config at `~/.config/whence/config.json`, then flip
values. **`whence --show`** prints the file's location and your effective
settings any time (so you never have to wonder where it lives).

```json
{
  "fields": {
    "agent": true, "host": true, "workspace": true, "tab": true,
    "workstream": true, "launcher": true, "terminal": true,
    "terminal_address": true, "terminal_instance": true,
    "route": true, "router": true,
    "session": true, "resume": true, "url": true,
    "jump": true, "relaunch": true, "stamped": true
  },
  "labels": true,
  "footer": true,
  "colors": { "agent": "1f6feb", "host": "1a7f37", "workspace": "bf8700", "tab": "8250df", "route": "d4a72c" },
  "repos": { "mode": "all", "list": [] },
  "provenance": {
    "default": { "launcher": "cmux", "route": "direct" },
    "repositories": {
      "Generous-Corp/forge": { "route": "subrouter", "router": "m3" }
    }
  },
  "gh": "gh",
  "label_maxlen": 24
}
```

Long tab/workspace names are clipped to `label_maxlen` chars (default 24) with a
`…` on the **queue label** only — the **footer always keeps the full name**. Set
it shorter or longer to taste.

| To drop… | Set |
|----------|-----|
| the **machine name** | `"fields": { "host": false }` |
| the **agent name** | `"fields": { "agent": false }` |
| the tab / session / url / any field | `"fields": { "url": false }`, … |
| the **whole PR-description footer** (keep labels) | `"footer": false` |
| the **labels** (keep footer) | `"labels": false` |

A field set false disappears from **both** the labels and the footer. Prefer a
one-off? `--hide host,agent`, `--no-footer`, `--no-labels`, or
`WHENCE_HIDE=url,session` do the same without editing the file.

Attach durable goal documents with a repeatable flag when stamping manually:

```bash
whence --pr 1234 --goal https://github.com/acme/planning/blob/main/goal.md --apply
```

For `shipyard pr`, `pulp pr`, or another command captured by the automatic hook,
set `WHENCE_GOALS` to one URL per line. The value is captured with the branch and
survives the targeted retry/ledger sweep:

```bash
WHENCE_GOALS=https://github.com/acme/planning/blob/main/goal.md shipyard pr
```

Only absolute HTTP(S) URLs are published. Prefer a committed default-branch URL
over a local path or mutable draft.

Session launchers should provide routing provenance explicitly:

```bash
WHENCE_WORKSTREAM_ID=agent-workstream-continuity-20260813 \
WHENCE_LAUNCHER=cmux-continue-session \
WHENCE_TERMINAL_RUNTIME=cmux \
WHENCE_ROUTE=subrouter \
WHENCE_ROUTER=m3 \
codex
```

For HerdR or another launcher that knows the native session and exact recovery
commands, pass the existing facts explicitly instead of asking Whence to guess:

```bash
WHENCE_AGENT=qwen \
WHENCE_TERMINAL_RUNTIME=herdr \
WHENCE_TERMINAL_ADDRESS=pane:42 \
WHENCE_TERMINAL_INSTANCE=herdr-run-8f7c \
WHENCE_TERMINAL_TAB='Fix queue' \
WHENCE_SESSION_ID=qwen-session-42 \
WHENCE_RESUME_COMMAND='qwen resume qwen-session-42' \
WHENCE_RELAUNCH_COMMAND='herdr attach pane:42' \
WHENCE_ROUTE=subrouter \
shipyard pr
```

`WHENCE_TERMINAL_WORKSPACE` is optional; HerdR normally needs only a tab/pane. Orca
uses `WHENCE_TERMINAL_RUNTIME=orca` for the same portable client distinction; current
Orca builds set that marker automatically for local PTYs.
Whence omits it when it duplicates the tab. `terminal_address` is a reusable
location such as `pane:42`; it is not identity. `terminal_instance` is optional
and must come only from an adapter that can prove a non-reusable incarnation.
Whence rejects pane/surface refs in that field and never promotes a cmux surface
UUID to instance identity. Workspace and tab are mutable display locations. A
later observation may refresh a nonempty name only for the same proven runtime
and instance and the same native session. A later synchronous `shipyard pr` or
`pulp pr` pre-exec capture may replace stale same-HEAD provenance only when it
has a concrete agent, named tab, native session, terminal runtime, and terminal
address. Delayed hooks and sweeps cannot perform that replacement. Name or
address similarity never correlates sessions. The marker
is recovery evidence, not delivery authority: Whence does not authorize a
Shipyard route rebind or ownership transfer.

The automatic `shipyard`/`pulp` wrapper also snapshots an explicit durable
handoff before the command starts, so a daemon may open the PR after the shell,
SSH connection, or agent has exited without losing its workstream:

```bash
shipyard pr --workstream-id agent-workstream-continuity-20260813
```

Launcher and route values resolve in this order: command/session `WHENCE_*`, an
exact case-sensitive repository entry under `provenance.repositories`, then
`provenance.default`. The synced config is useful for stable fleet facts such as
`cmux` + `direct`; a Subrouter or repair launcher should override them in its
own environment. A repository workstream override is supported for a genuinely
repo-wide durable workstream, but ordinary task work should use the explicit
launcher variable or `--workstream-id` rather than a mutable repo default.

The synchronous pre-exec ledger owns the snapshot. Detached retries and delayed
workers read it instead of depending on their minimal environment, and a later
hook for the same exact HEAD cannot degrade known context to unresolved. The
`provenance` config block is part of the existing private config-repo sync, so
M1/M3/M5 converge automatically and an offline host catches up on its next
sweep tick. Retry and global-sweep stamping require the captured `headRefOid`,
and a monotonic record revision plus process-locked publication fence ensures
they reload the latest same-HEAD context before mutating GitHub. Atomic ledger
updates prevent a delayed sweep from replacing or completing a newer launcher
snapshot. A failed config pull is inert; a successful pull is reloaded before
that tick stamps anything. Exact repository overrides make different routing
policy possible without per-worktree files.

These values are public metadata, so Whence accepts only compact identifiers.
URLs, paths, email/account names, query strings, and credentials fail closed.
Explicit resume/relaunch commands accept only short argv-shaped commands; shell
syntax, paths, endpoints, assignments, and credential-like flags fail closed.
`WHENCE_ORIGIN_KIND=automation`, `external`, or `unresolved` gives non-agent PRs
an explicit provenance label instead of leaving them blank.

When no launcher states them, whence derives launcher and route from how the
session was actually started, in every path (shell wrapper, agent hook, sweep
capture alike): a `subrouter` process among its ancestors (`sr` resolves to it),
Codex's `model_provider="subrouter"` argv, or `SUBROUTER_CODEX_LAUNCHER` means
route `subrouter`; cmux's recorded launch argv means launcher `cmux`. A launcher
that scrubs the environment (`subrouter codex` drops every `CMUX_*` variable) no
longer loses the tab: the cmux surface, workspace and launch argv are read from
the nearest ancestor process that holds them, all from that one process. With
no evidence the value names only what is known -- `codex-cli` (the agent CLI's
own configured route) or `shell` -- never a guessed `direct`, and such a fallback
is replaced when a later capture proves more. A malformed explicit value still
records `unresolved`; whence does not guess an account.

**Colors:** any GitHub label hex, per category. **Machine label:**
`WHENCE_HOST_LABEL` env beats the `host-label` file. **`gh` binary:** set
`"gh": "ghapp"` in config (or `WHENCE_GH=ghapp`) to authenticate as a GitHub
App instead of the shared personal token.

## Any agent, any machine

The agent label is whatever cmux reports (`CMUX_AGENT_LAUNCH_KIND`), so it works
for every agent cmux launches — **claude, codex, grok, opencode, pi, omp, amp,
cursor, gemini, kiro, antigravity, rovodev, hermes-agent, copilot, codebuddy,
factory, qoder** — with no per-agent setup. The **resume** line is pretty-printed
for agents whose CLI syntax is known (claude, codex; easy to add more), and the
**relaunch** line (`cmux surface resume get`) is cmux's own restore command, which
is correct for *any* agent. Machine names are free-form — whatever token you drop
in `host-label`.

**No cmux?** You still get the `agent` + `machine` labels. A launcher can add the
generic native session and recovery fields above; cmux otherwise discovers the
tab and universal relaunch command automatically.

### Label order — agent, host, workspace, tab, route, client

whence adds labels in agent→host→workspace→tab→route→client order when the client is known, but **GitHub decides how the
chips display**, and — confirmed by reading the rendered DOM — it uses *two
different* sort orders depending on where you look:

| Surface | GitHub sorts by | How to control it |
|---|---|---|
| PR **list / queue** (what you scan) | label **name**, alphabetically | `order_labels` (below) |
| PR **detail** page / REST API | label **creation id** | `--reorder-labels` |

Neither honors the order whence adds them in, so ordering takes a deliberate step.

**For the queue — `order_labels` (recommended).** Set `"order_labels": true` in
config and whence prefixes each chip `1·`/`2·`/`3·`/`4·`/`5·` by role, so the
alphabetical sort renders agent → host → workspace → tab → route on every PR. Only the chip
carries the prefix; the provenance footer shows the clean value. Off by default.
On every stamp Whence removes every other value in each numbered class before
adding the desired values, so duplicate/stale route or identity chips converge.

**For the detail page / API — `whence --reorder-labels owner/repo`.** GitHub sorts
those surfaces by label creation id, so this deletes and recreates each whence
label (classified by its color, so unrelated repo labels are untouched) in role
order — agents first (lowest ids), tabs last — then re-applies them to the open
PRs. Deleting a label also removes it from *closed* PRs; the footer is never
touched. New tab labels get the newest ids and sort last on their own, so re-run it
only if a new agent/host/workspace/route value appears.

The **footer table** always renders identity, workstream, and route fields in a
stable order regardless —
that layout is ours to control, not GitHub's.

## Debugging — an audit log of every label change

whence stamps silently, so if a label ever looks wrong there's normally nothing to
inspect but the current footer (which shows the *end* state, never the change that
produced it). Turn on a lightweight, default-off audit log to capture the
transitions:

```bash
whence --audit on     # flip audit_log in config (syncs to the fleet); off by default
whence --log          # show the last 20 changes
whence --log 100      # ...or the last N
whence --audit off    # when you're done validating
```

Every real label **change** appends one JSONL line to `~/.config/whence/audit.jsonl`
with the timestamp, the PR, the **source** (`hook` = live stamp, `retry` = delayed
PR appeared, `sweep:new`, `sweep:heal` = self-heal, `manual`), the `agent@host` that made it, and the
**before → after** labels. A no-op re-stamp writes nothing. `whence --log` renders it:

```
2026-07-15 16:37:37 UTC  #6142 danielraffel/pulp  [hook]  codex@m5
    [unknown, m5, w1, plugin hosting]  ->  [codex, m5, w1, plugin hosting]
```

It's a debug switch — flip it on to validate behavior for a while, then off. The log
is per-machine (each machine records its own writes), and because the `audit_log`
flag lives in the synced config, turning it on or off reaches the whole fleet.

## What it doesn't do

There's no clickable `cmux://` deep-link — cmux only registers its URL scheme
for auth — so "jump to tab" is a copy-paste `cmux focus-pane --pane <pane id> --workspace <workspace id>` command.
If cmux ships a workspace-open URL, this will use it.

## License

MIT © Daniel Raffel
