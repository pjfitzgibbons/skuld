# Architecture

## Contents

- [1. Purpose](#purpose)
- [2. Definitions](#definitions)
- [3. Storage](#storage)
  - [3.1 Records about a change](#records)
  - [3.2 Credentials](#credentials)
- [4. Plans](#plans)
  - [4.1 Projects and releases](#members)
  - [4.2 Dependencies and parents](#dependencies)
- [5. Identity](#identity)
- [6. Components](#components)
  - [6.1 Ports and clients](#front-ends)
  - [6.2 Process boundary](#process-boundary)
  - [6.3 Platform](#platform)
- [7. Operations](#operations)
  - [7.0 Which repo](#repo-resolution)
  - [7.1 Start](#start)
  - [7.2 Ship](#ship)
  - [7.3 Finish](#finish)
  - [7.4 Commits](#tool-commits)
  - [7.5 CI](#ci)
  - [7.6 Next up](#ready-file)
- [8. Failure modes](#failure-modes)
- [9. Views](#views)
- [10. Rules](#invariants)

**Failure modes by command:** [`failure-modes.md`](failure-modes.md)

<a id="purpose"></a>

## 1. Purpose

Skuld plans and ships work from the terminal. It holds the library, the `plan` and `pr` commands,
the helper scripts and the definitions they share. `plan` lists what's next, and starts, opens,
ships and finishes an issue. Start and Open bring an issue up in the front end the machine config
names: VS Code, where every issue's Claude runs in one window, the plan window, or herdr, with one
workspace per issue (§6.1). `pr` commits, pushes, opens or updates the pull request and answers its
review.

Issues live in Jira Cloud, the one tracker. Each Mac's machine config names its site: the home Mac
works a personal site, and the work Mac works the work site (`cryoport.atlassian.net`). Pull
requests are GitHub's, and they are the one GitHub integration; GitHub Issues is not used. What is
used or relied on about an issue or its change is kept on a server, in Jira or on the pull request
(§3.1).

<a id="definitions"></a>

## 2. Definitions

| Term | Definition |
| --- | --- |
| Issue | The unit of planned work, a Jira issue named by its key, `PREFIX-n`: its project's key and its number, unpadded (`SK-12`). A key's shape is `ISSUE_KEY_PATTERN` (§5) |
| Project | A Jira project, which Atlassian also calls a space: a key prefix and the repos its work happens in, listed in the machine config |
| Site | A Jira Cloud site. Each Mac works the one its machine config names (§3) |
| Configured repo | A development repo some project lists by its `origin` remote, checked out on this Mac at a path in `checkouts` (§7.0) |
| Personal repo | A repo of the owner's own, outside work. The PR records and the CI gate apply only to personal repos (§3.1, §7.5) |
| Milestone | A release, which is a Jira version of the issue's project (§4.1) |
| Default branch | The branch GitHub has configured for the repo: `main`, or `develop` under git-flow. It carries the code |
| Issues file | The list of issues that have been Started or Opened and not yet Done, one `<KEY>` per line, that the Issues view and the Claude status engine read (§7.1) |
| Pulses file | Each issue's colour in the Issues view, one `<KEY>=orange` or `<KEY>=green` line per coloured issue, written by `plan pulse` and the Claude status engine (§7.1) |
| Issues view | The view `plan.issues` that the `plan-window` extension adds to the plan window's Explorer: one item per issue in the issues file, tinted from the pulses file. Clicking an item opens the issue (§6.3, §7.1) |
| Plan window | The one VS Code window for all issues, on the plan workspace file, `<workspaceDir>/plan.code-workspace`, which lists as folders a first folder that Done never removes and the worktrees of the issues in the issues file. Each issue's Claude runs in an integrated terminal named "Claude <KEY>", and pages open in its integrated browser (§7.1) |
| Issue workspace file | `<workspaceDir>/<KEY>.code-workspace`, the issue's record of its key, worktree, prompt and browse URL (`plan.ticketUrl`), which `plan-window` reads to open the issue. It holds settings only: no folders, no window title and no terminal environment. No window opens on it (§7.1) |
| Front end | Where Start and Open bring an issue up, `vscode` or `herdr`, named by the machine config's `frontEnd` (§6.1) |
| Herdr workspace | With the `herdr` front end, the herdr workspace labelled `<KEY>`: a `claude`, an `edit` and a `git` tab in the issue's worktree (§7.1) |
| Start | Moving an issue to "in progress" from `plan start`, which makes its branch and worktree and logs "Started" on the issue (§7.1) |
| Round | One pass of review. `pr` sends the author's drafts in `.tmp/<KEY>/`, and in a personal repo the review's record is on the PR (§7.2) |
| Draft | A file in `.tmp/<KEY>/` that a command sends to Jira or the PR. The copy on the server is the one that counts (§3.1) |
| Claim | The mark of who is working or reviewing an issue, kept on a server: in a personal repo, on the Jira issue (§3.1) |
| Provenance manifest | The author's record of where each changed function came from and what proves it, drafted in `.tmp/<KEY>/provenance.md`, which `provenance-check` verifies. In a personal repo it is kept as a comment on the PR (§7.1, §7.2) |
| Finish | The squash merge of the issue's PR, then Done, which notes the merge on the issue; the human closes the issue in Jira (§7.3) |
| Next up | The open issues in plan order: on the personal site by release, blockers and rank; on the work Mac by its own query (§7.6) |
| Blocker | An open issue the issue depends on: a Jira "Blocks" link read inward (§4.2) |

<a id="storage"></a>

## 3. Storage

Each kind of thing has one home:

- **Skuld** holds code and definitions: `lib/`, `bin/`, the helper scripts and the jira-issues
  skill.
- **Jira** holds the issues: their fields, descriptions, status, comments, issue links, releases and
  rank. Its GitHub integration links commits and pull requests to an issue when the branch name or
  PR title contains the key, and shows them in the issue's development panel; this tool writes no
  field for that.
- **GitHub** holds each pull request and the records about its change (§3.1).
- **The configured repo** holds code. Its branches, worktrees and pull requests are what `plan` and
  `pr` change there. It holds no tracker files, and nothing about a PR is committed to it. Its
  ignored `.tmp/<KEY>/` folders hold drafts.
- **Each Mac** holds its machine config, and the shared files and process locks that coordinate its
  own processes (§7.1).

The machine config, `~/.config/skuld/config.json`, holds what differs per Mac: the Jira site, the
projects with their repo remotes, and `checkouts` (this Mac's main checkouts). The home Mac's config
names the personal site, a Jira Cloud Free site apart from the work site, with one company-managed
project. The work Mac's names the work site.

**The personal site holds no work content.** Copilot reads it and comments in public on a public
repo (§7.2).

<a id="records"></a>

### 3.1 Records about a change

**`.tmp/` holds drafts only.** In every repo, the only copy of anything used or relied on about an
issue or its change is on a server, the PR or Jira. A short process lock stays on its Mac, because
it protects only local files and worktrees.

In a personal repo the records are here:

| Record | Lives in | Public on a public repo |
| --- | --- | --- |
| The issue: Task, Guardrails, Lenses, Done | The Jira issue's description | no |
| Provenance manifest | A PR comment, split into numbered follow-on comments when large, with the hash of the commit it proves | yes |
| Review scope notes | A section of the PR description | yes |
| Review findings and dispositions | The PR's review and its line comments | yes |
| Review replies | The PR's review threads | yes |
| Review request | The Jira issue | no |
| Report, whose arrival turns an issue green | The Jira issue | no |
| Claim on who is working or reviewing an issue | The Jira issue | no |

The CI log of a public repo is public too, and a Copilot comment can quote the Jira issue it read.
The PR records and the CI gate (§7.5) apply to personal repos only.

<a id="credentials"></a>

### 3.2 Credentials

| Credential | Kept in | May do |
| --- | --- | --- |
| Jira API token, one per site | `~/.netrc` on the Mac that works the site, under the site's host | Act on the site as its owner's account. Skuld never uses it to close an issue (§7.3) |
| Copilot's Jira token, the owner's own | A secret of each personal repo whose Copilot review reads Jira | Read the personal site; it is read-scoped |
| CI's token | Issued by GitHub to each run | Read the repo and the PR |
| `gh`'s and git's credentials | Their own stores | What the owner's GitHub account allows |

The Jira adapter and `jira-get` read `~/.netrc` fresh on each call: the token is never cached, never
in an env var, never logged. No file of skuld or of a configured repo holds a credential.

<a id="plans"></a>

## 4. Plans

<a id="members"></a>

### 4.1 Projects and releases

A project is a key prefix and a list of repo remotes. One project may have several repos; one repo
belongs to one project. Projects are listed in the machine config.

Milestones are the project's releases (Jira versions). Releases, their order and the issues' rank
are managed in Jira.

<a id="dependencies"></a>

### 4.2 Dependencies and parents

An issue's blockers are its "Blocks" links (outward `blocks`, inward `is blocked by`) whose target's
`statusCategory` isn't Done.

An issue's parent is Jira's own hierarchy (Epic → Story/Task/Bug → Sub-task), which this tool reads
and doesn't model.

<a id="identity"></a>

## 5. Identity

An issue is its key, unique within its site: `SK-12`, `CIAM-123`. Jira assigns the number, which is
written without padding and never changes. An `SK` issue that began as a ticket keeps its number:
ticket `SK-0012` is issue `SK-12`.

**A key matches `ISSUE_KEY_PATTERN`, `[A-Z]+-[0-9]+`.** Where a whole string is tested the pattern is
anchored, `^[A-Z]+-[0-9]+$`. A project prefix is capital letters only and the number is ASCII digits, so
`CIAM-123` and `SK-63` are keys, and `ab-1`, `AB-`, `AB_C-1`, `AB2-1` and a number in non-ASCII digits are
not. `lib/issuekeys.py` defines it as `ISSUE_KEY_PATTERN`, and `plan-window` carries the same string in
`plan.js`; a test on each side asserts the exact value. Every key check in `lib`, the extension, the
skill's scripts and the Claude hooks uses it: the issues file, the pulses file, branch names, worktree
folders, `.tmp/<KEY>/` folders and `plan` arguments.

Its branch is `<type>/<KEY>-<slug>`, with the prefix chosen from the issue's type: a Story or Task
is `feat/`; a Bug is `fix/`; anything else `chore/`. Its worktree is `<repo>.worktrees/<KEY>` beside
the main checkout. A commit message names the issue in its subject, e.g. `Add X (CIAM-123)`, which
is what Jira's GitHub integration matches. No commit or merge changes an issue's status (§7.3), so
there is no `fixes`/`refs` distinction.

<a id="components"></a>

## 6. Components

<a id="front-ends"></a>

### 6.1 Ports and clients

`plan` and `pr` are one Python package in modules. Every outside system is reached through a port,
a module interface with one class per adapter:

| Port | Does | Adapters |
| --- | --- | --- |
| `IssueStore` | list Next up, read an issue, create it with its links, set fields, transition, comment, read and replace its description, close with its pre-check (returns the close note) | `Jira` |
| `ReviewStore` | record a round's findings and dispositions, and read them back | in a personal repo, the PR through `gh` |
| `PullRequests` | open or update a PR, read its state, threads and comments, post comments, reviews and replies | `gh` |
| `GitRemote` | fetch, push, rebase onto the base, add and remove worktrees | `git` |
| `FrontEnd` | check that it can be used, and show an issue for Start and Open | `VSCode`, `Herdr` |

The `Jira` adapter takes its site, projects, query and netrc file from the machine config.

`frontEndFor(cfg)` picks the front end from the machine config's `frontEnd`: `vscode` (the default,
also when the key is absent) or `herdr`. Any other value refuses Start and Open, naming the key and
the two values. Start and Open are the port's callers. `plan browse`, `plan review`,
`plan agents pick`, the Issues view and the issue colours work in the plan window whichever is set.

The clients:

- **`plan`** (`bin/plan`, `lib/cli.py`) shows Next up in an fzf picker, and runs `view`, Start,
  Open, Ship and Done ([GUIDE.md §3](../GUIDE.md#3-commands)).
- **`pr`** checks the change's provenance, commits, pushes, opens or updates the PR, posts the PR
  records and review replies, and cleans up after a merge.
- **`provenance-check`** (`bin/provenance-check`, `lib/provenance.py`) checks the provenance
  manifest against the issue's change, for the author and in CI (§7.1, §7.5).
- **`jira-get`** sends one read-only GET to the configured site with `~/.netrc` auth, so an agent
  can read Jira issues without seeing the token.

<a id="process-boundary"></a>

### 6.2 Process boundary

Each outside system is reached only through its port's adapter. Policy code names no tool.

- `lib/jira.py` makes every call skuld's code makes to Jira: the JQL search, reading an issue,
  looking up a transition by its target status name and posting it with a read-back guard, reading
  issue links for blockers, and posting ADF comments. It reads the token from `~/.netrc` on each
  call.
- The `GitRemote` and `PullRequests` adapters run `git` and `gh`: fetching, adding and removing
  worktrees, reading PRs, and pulling and deleting merged branches.

The boundary is drawn around outside systems, not around processes. Start and Open reach the front
end through its port: `VSCode` runs `code`, and `Herdr` runs `herdr`. The plan window's other
commands run `code` directly, and `fzf` is part of `plan`'s normal work; neither touches a tracker
or git state. A new call to Jira, a tracker write or a git remote operation always goes through its
adapter.

`gh` is already authenticated, so nothing of skuld's holds a GitHub token.

Two readers outside skuld's process reach these systems without its adapters. CI reads only the PR
(§7.5). In a personal repo, Copilot code review reads the PR's Jira issue through Atlassian's MCP
server, with the read-scoped token (§3.2).

<a id="platform"></a>

### 6.3 Platform

| Layer | Choice |
| --- | --- |
| Tracker | Jira Cloud: the personal site on the Free plan with one company-managed project; the work site, `cryoport.atlassian.net` |
| Auth | `~/.netrc` for Jira, read per call; `gh`'s and git's own credentials for GitHub; Copilot's repo secret for its Jira read (§3.2) |
| Front end | Chosen by the machine config's `frontEnd`, all via `subprocess`. `vscode`: one plan window for all issues, opened by the `code` CLI on the plan workspace file, which opens or raises it wherever it is. `herdr`: one herdr workspace per issue, made with the `herdr` CLI, with `nvim` and `lazygit` in its tabs. fzf for the picker |
| Issues view | The `plan-window` extension's view `plan.issues`, contributed under `contributes.views.explorer`, so it shows in the plan window's Explorer: one item per key in the issues file, in file order, labelled with the key. It watches the issues file and the pulses file, and tints an item orange or green from the pulses file. Clicking an item opens the issue (§7.1) |
| Claude status | `lib/agents.py`, run every few seconds by a LaunchAgent as `plan agents tick --watch`, and at once when a waiting marker changes: reads `claude agents --json`, the waiting markers in `~/.cache/plan/waiting` that the Claude Code hook `bin/claude-waiting` keeps, the issues file, git, each listed issue's HEAD, report and review state, and writes an issue's colour to the pulses file only when it changes (§7.1) |
| Browser | The plan window's integrated browser, reached by `showUrl()` (§7.6.1) and by opening an issue (§7.1); never system `open`. Browser automation and browser tests run in Chrome, never in the plan window |
| Pull requests | `gh`; Jira linkage through Jira's development panel (the GitHub for Jira app), not a custom field |
| CI | GitHub Actions on each pull request of a personal repo (§7.5) |
| Code review | Copilot or Claude, as the machine config's `reviewer` names (§7.1) |
| Jira writes | `/rest/api/3/*`, ADF for descriptions and comments |

<a id="operations"></a>

## 7. Operations

```text
   Next up (plan order)       worktree <repo>.worktrees/<KEY>          the Jira issue
   ────────────────────       ───────────────────────────────          ──────────────
   (1) START ───────────────▶ branch <type>/<KEY>-slug, off base ────▶ in progress, "Started" comment
                              front end, Claude in its terminal
                              Claude works · drafts in .tmp/<KEY>/ ──▶ requests, reports, claims
   (2) SHIP ────────────────▶ pr <KEY>: commit, push, open/update PR ─▶ Done boxes ticked
                              PR records and replies; CI                (dev panel, native)
   (3) squash merge on GitHub; the PR title and branch carry <KEY>
   (4) DONE ────────────────▶ worktree and branch removed, base up ───▶ merge noted; the human
                                                                        closes <KEY>
```

The default branch carries the code, and everything reaches it by PR. An issue's status lives in
Jira. This tool's one status change is Start's move to "in progress"; **Done never changes a Jira
issue's status** (§7.3).

<a id="repo-resolution"></a>

### 7.0 Which repo

Several repos can serve one project (`CIAM` spans `cryo-gitops-github` and
`Cryoport-Authentication-Service`), so no command looks up "the" repo for a project.
`mainCheckout()` resolves it on every call:

1. **A key decides.** When the command has a key (Open, Start, Ship, Done, `view`), its prefix gives
   the project, and the project's repos that appear in `checkouts` are the candidates. A checkout
   matches a repo by its `origin` remote, normalized (ssh or https, with or without `.git`). The
   current folder may belong to another project: `plan open CIAM-9` works from inside skuld.
2. **Existing work wins.** Each candidate is searched for `<repo>.worktrees/<KEY>` or the issue's
   branch (`existingWorktree()`, `issueBranch()`). The worktree or branch found is the record of
   which repo the issue's work lives in, so there is no extra state to keep in sync. Found in more
   than one repo, the command refuses and names each.
3. **New work.** With nothing found, the current folder's repo is used when it is a candidate. A
   linked worktree resolves to its main checkout through `git rev-parse --path-format=absolute
   --git-common-dir`, so a run inside `<repo>.worktrees/CIAM-9` means `<repo>`. Otherwise one
   candidate is used outright, several open an fzf pick ("Which repo holds this issue's work?"), and
   none is refused, naming the project's remotes and `checkouts`.
4. **No key.** `plan list` and the picker show the current repo's project first when run inside a
   configured repo, and every configured project anywhere else.

The resolved repo gives the project, the main checkout, the worktree root `<repo>.worktrees/` and
the base branch. A run makes its git and GitHub changes in the configured repo, and its issue
changes in Jira.

<a id="start"></a>

### 7.1 Start

Start shows for an issue that hasn't started: a `statusCategory` of `new`. It lists the issue's open
blockers (§4.2) and asks whether to go on; no stops with nothing changed. It then makes the branch
`<type>/<KEY>-<slug>` and its worktree off the latest base, and moves the issue to "in progress".

The transition is looked up by target status name at call time, never by a hardcoded id:
`lib/jira.py` lists the issue's available transitions, picks the one whose `to.name` matches the
configured target (default `"In Progress"`), and posts it. Issue types in one project need not share
a status scheme, so Start's "already started" check reasons from `statusCategory.key`
(`new`/`indeterminate`/`done`), never from a status name.

Start reads the issue back and refuses if its status isn't the target (§8). It then comments
"Started" on the issue and brings the issue up in the front end (§6.1). Start writes the issue
workspace file `<KEY>.code-workspace` to `workspaceDir` (config, default
`~/.cache/plan/code-workspaces`), outside every repo. It holds the issue's `plan.key`,
`plan.worktree`, `plan.prompt` and `plan.ticketUrl`, its browse URL. `plan-window` reads it when the
issue is opened; no window opens on it. Start rewrites it each time. Start then adds the issue to
the issues file and its worktree to the plan workspace file, `plan.code-workspace` in the same
folder, which lists as folders its first folder and the worktrees of the issues in the issues file,
and is written through a temp file and a rename. The first folder is one Done never removes: Start
and Open add it when it is missing and move it to the front when it is listed further down, so the
folder Done removes is never the one VS Code names the workspace by. Both front ends get these
files. Last, the front end shows the issue: `VSCode` runs `code` on the plan workspace file, which
opens the plan window or raises it. If `code` fails, Start stops and prints the command to run by
hand.

**With `frontEnd: herdr`, an issue is a herdr workspace.** `Herdr` (`lib/herdr.py`) looks for the
workspace labelled `<KEY>`. When there is one, it focuses it, starts nothing, and prints how to
close it and start over. That includes a workspace with a tab closed, and one a restarted herdr
server brings back with plain shells. Otherwise it
creates the workspace in the issue's worktree with three tabs, each with `PLAN_KEY` set, and then
focuses it:

- `claude` runs `plan claude-session`, which starts `claude --continue` when the worktree has an
  earlier Claude session, and Claude with the issue prompt when it has none. It drops every
  inherited `CLAUDE*` variable except `CLAUDE_CONFIG_DIR`. The plan window's Claude terminal
  follows the same rules.
- `edit` runs `nvim` with its working directory and file list on the worktree. The issue's browse
  URL is printed.
- `git` runs `lazygit`.

The prompt and the path of `plan` reach a tab as environment values, and the line typed into each
tab's shell is fixed text. `plan claude-session` runs inside the tab because a herdr pane inherits
the herdr server's environment, which a client can add to and cannot unset. The rest of this section
on the plan window, `plan-window` and the `/open` link applies to the `vscode` front end.

**The plan window is the only window that acts.** Every VS Code window loads `plan-window`, but it
acts only in the window whose workspace file is `<plan.workspaceDir>/plan.code-workspace`. That
window sets the context key `plan.isPlanWindow`, and the Issues view's `when` clause shows the view
only where the key is true. In any other window there is no Issues view, no click command and no
file watcher. A `/open` or `/browse` link that reaches such a window shows "this link is for the
plan window." and does nothing else.

**The plan workspace's settings tell `plan-window` where things are.** Start and Open write
`plan.issuesFile`, `plan.pulsesFile`, `plan.workspaceDir` and `plan.command` there, and
`workbench.browser.openLocalhostLinks`. `plan.command` is the absolute path of the running
checkout's `bin/plan`, and it overrides the extension's default `plan`.

**Opening an issue brings up its Claude.** A click on the issue's item in the Issues view, or the
link `vscode://skuld.plan-window/open?key=<KEY>`, opens the issue. `plan-window` reads the issue
workspace file and focuses the plan window's "Claude <KEY>" terminal when there is one. Otherwise it
creates that terminal in the worktree and starts Claude in it: `claude --continue` when the worktree
has an earlier Claude session, and `claude "$PLAN_PROMPT"`, a prompt naming the issue, when it has
none. The steps run in a fixed order. First the issue's Jira page opens, every time, in the
integrated browser. A tab already showing the page is brought to the front, and a second one is
never opened. Then the shell beside Claude opens, then the Claude terminal is focused or created,
and last the issue's colour is cleared. Claude comes after the page and the shell so that focus ends
on it. `plan-window` sets `PLAN_KEY` in the environment of both terminals, since the issue workspace
file holds no terminal environment, so a command run in either knows its issue. Both unset every
`CLAUDE*` session variable the window inherited: a window opened by `code` from inside a Claude
session carries that session's `CLAUDE_CODE_CHILD_SESSION` and `CLAUDE_PID`, and a Claude started
with them never registers, so `claude agents --json` wouldn't list it. `CLAUDE_CONFIG_DIR` is kept.
It says where Claude keeps its config and conversations, not which session it belongs to, and the
check for an earlier session reads it. The window never closes an issue's terminals. When a key
leaves the issues file, the issue leaves the Issues view, and its `Claude <KEY>` and `Shell <KEY>`
terminals stay until the human closes them, since `plan done` is often run in one of them.

**The machine config's `reviewer` names who reviews each round: `copilot` (the default, also when the key is absent) or `claude`.** With `copilot`, `pr` asks Copilot to review a new PR and again when a push moved the PR's branch, `gh pc` asks for it on the PR it opens, and Claude's review is not started. With `claude`, `pr` starts Claude's review and never asks Copilot. `pr`, `gh pc` and `gh pb` read the one field, and `pr` prints the reviewer it asked. A value other than the two refuses `pr` before the commit, naming `reviewer`. A request that fails never fails `pr`: it prints why and the command to ask by hand. One round has one reviewer.

**When `reviewer` is `claude`, Claude's review of an issue's PR runs in its own terminal.** `plan
review KEY` sends the link `vscode://skuld.plan-window/review?key=<KEY>&round=<n>&token=<token>`.
The link carries no path and no prompt, and it starts only the review it was made for: `plan-window`
refuses it unless a request for that round holds that token, and refuses it while a live reviewer
holds the claim on that review, so a replayed link can't close a reviewer at work. In a personal
repo the request and the claim are on the issue in Jira. A refused link shows the refusal and leaves
every terminal as it is. Otherwise the window closes any `Review <KEY>` terminal and creates a new
one in the worktree, which starts Claude the way the issue's Claude terminal does, with `PLAN_KEY`
set and the inherited `CLAUDE*` session variables unset, and submits at once a prompt of its own
that names the request. Text read from a request is data, never a command. Each round gets a fresh
conversation apart from the author's. It reads the earlier findings with the author's replies and
the fix's diff, and marks a finding Fixed only when the fix shows what the finding asks. In a
personal repo it judges from the PR alone, and reads that record there. The window starts the
reviewer with `CLAUDE_CODE_SKIP_PROMPT_HISTORY=1`, which keeps its transcript off disk
([docs](https://code.claude.com/docs/en/env-vars#variables)). So the worktree's conversations stay
the author's, and `claude --continue` in the issue's terminal never resumes a reviewer. The
reviewer's session still registers, and `claude agents --json` lists it.

**Each issue's item in the Issues view shows its Claude's state.** The status engine,
`lib/agents.py`, places each session from `claude agents --json` by its cwd: a cwd in
`<repo>.worktrees/<KEY>` gives the key, and the key counts only while it is in the issues file. A
key is an `ISSUE_KEY_PATTERN` key (§5), the rule for the issues file, the pulses file's lines and
the extension alike. A session it can't place shows on `-` and pulses nothing; a session in the
worktree of a key that isn't listed shows as `- (KEY)` in `plan agents` and as `-(KEY)` in the
status line, so the key isn't lost. An issue pulses orange while one of its Claudes waits on a
person (a question, a permission), green while one is idle with a report newer than the branch's
last commit (in a personal repo, a report on its issue in Jira), and is cleared (`off`) otherwise,
or when it leaves the issues file. Orange outranks green. A tick writes the pulses file only when an
issue's colour changes. A report that Jira can't be asked about is unknown, never taken as absent.
The engine's reads of Jira stay within its rate limits.

**The engine's record of what it sent is kept on disk.** `<pulsesFile>.sent` holds a JSON object
`{KEY: colour}` for each issue last pulsed orange or green; off is not stored. It is written under
the same lock and through the same temp file and rename as the other shared files. At start the
engine lays this record over the pulses file's colours (`agents.loadSent`), so a colour cleared by
a click stays cleared across a restart, and the first tick sends nothing for a listed issue that is
off.

**A Claude's own hooks say when it waits.** `claude agents --json` doesn't call a session at a
permission prompt `waiting`, so the engine also reads Claude Code's hooks. `bin/claude-waiting`,
registered by `bin/install-agents`, writes a marker named for the session in `~/.cache/plan/waiting`
on a Notification that holds it for a person (a permission prompt, a question, a wait for input),
the same one that shows the system notification, and removes it on the session's next prompt, tool
call, Stop or end. A marked session is waiting, except an idle one with a fresh report, which stays
done. The watch loop checks the directory's mtime four times a second and ticks as soon as it
changes, so the issue's item turns orange as the notification shows. The hook prints nothing and always
exits 0; a dead session's marker is ignored, since the engine places only the sessions `claude
agents --json` lists. Clicking an issue's item in the Issues view clears its colour only when the issue has a line in
the pulses file, and the engine pulses it again only when that issue's colour changes. `plan agents` lists the same sessions with each issue's title, from Jira when the
machine config names the key's project.

**A review of Claude's on an issue's PR turns its item orange too.** The last finished review is
waiting, and the issue pulses orange even over green, when it was of the worktree's current HEAD,
has a finding that is open or New, and no review is in progress. The next push moves HEAD and clears
it. An issue with no review counts as none waiting. The rule is one function, used by the script
that writes a review and the engine that reads it, and a tick calls no GitHub.

**Which issues are in the plan window is tracked in the issues file.**
`term.addIssue(key)` appends the key as a line of `issuesFile` (config, default
`~/.cache/plan/issues`), one `<KEY>` per line and no key twice, through a temp file and a rename so
a reader never sees a half-written file. Start and Open add the issue, and Done removes it
(`term.removeIssue(key)`). A key stays until Done, whether or not the plan window is open. The plan
workspace file lists the worktree of each key in it, and the Issues view and the status engine
read it; `plan list` and the picker do not.

**Each issue's colour is kept in the pulses file.** `pulsesFile` (config, default
`~/.cache/plan/pulses`) holds a `<KEY>=orange` or `<KEY>=green` line per coloured issue, and `off`
removes the key's line. `plan pulse <KEY> <orange|green|off>` and the status engine write it,
through a temp file and a rename. `plan-window` clears an issue's colour by running
`plan pulse <KEY> off` with its `plan.command` setting, the running checkout's `bin/plan`, and only
when the key has a line; if the command fails, the
window shows a warning and the colour stays. Done removes the key's line along with its
issues-file line. A missing file means no issue has a colour. The Issues view watches the issues
file and the pulses file.

**Writes to the shared files are locked.** `lib` changes the issues file, the pulses file and the
plan workspace file by reading, changing and writing it back, and it holds an exclusive lock
around each of these changes, so two writers never interleave. Each write goes through its own
uniquely named temp file. Every writer of these files is `lib`, the extension's colour clear
included, so every write takes the lock.

**VS Code places the plan window; skuld does not.** `VSCode` runs `code <plan workspace>`,
which opens the plan workspace in a new window, or raises the window that already shows it,
wherever that window is. A window is known by its workspace file's path, so a second plan window is
never opened. `plan` reads no Desktop, switches none, records no window id, moves no window and
needs no helper or permission grant.

- **Window closed by hand.** The next Start or Open runs `code` again, which opens the plan window
  with every issue's folder. Opening an issue that has no terminal there starts one.
- **Window on another Desktop or display.** `code` raises it where it is.
- **A finished issue.** Done removes the issue's key from the issues file and its worktree from
  the plan workspace. Its terminals stay in the plan window until the human closes them.
- **Reopening a finished issue is one manual step.** Done removes the key, the pulse and the folder,
  and leaves the terminals open. To reopen, the human sets the issue back to In Progress in Jira,
  then runs `plan start <KEY>`. Start accepts an issue in the in-progress category and refuses only a done
  one. With no worktree it makes one at `<repo>.worktrees/<KEY>`, reusing a local branch for the
  issue, else checking out `origin`'s, else making a new branch from the base. It then adds the key
  and the folder again like any Start, and the Claude terminal resumes with `claude --continue`
  when the worktree's conversation files exist.

Start and Open first check that the front end can be used, and when it can't, they stop before the
lock, the transition, the worktree, the issues-file line and the front end
([failure-modes.md](failure-modes.md)). `VSCode` checks the plan-window extension's link: when no
`~/.vscode/extensions/skuld.plan-window-*` entry resolves into the checkout `plan` runs from, it
prints where the link points and the fix. The link is only read, never rewritten. `Herdr` checks
that a herdr server answers, and its refusal says to run `herdr`. A later herdr step that fails is
named with what to run by hand: Open again when no workspace was made, closing the workspace and
then Open when it was only partly made, and the focus command when only the focus failed.

If the issue's branch already exists here or on `origin`, Start reuses it on its own base. On an
issue in progress the command is Open, which reopens the worktree and brings the issue up in the
front end. The plan window recreates any part that is missing, and herdr recreates a missing
workspace ([failure-modes.md, *Open*](failure-modes.md)). A "Claude <KEY>" terminal that is already
open is focused, never started twice, and the Jira page's tab is brought forward without opening a
second one. Start refuses a closed issue. A lock file per issue keeps two invocations from starting
it at once ([failure-modes.md, *Start*](failure-modes.md)).

**The issue beside Claude.** In the plan window, opening the issue puts its Jira page, in the
integrated browser, in the first editor group and the Claude terminal in the second. Start prints
the URL. Claude's prompt names the issue's key.

Last, `VSCode` opens the issue's `/open` link, so the command finishes with the human at the
issue's Claude. `term.revealIssue` sends it with `code --open-url <link>`, after `code` has brought
the plan window forward; system `open` is not used. It is best-effort: if the send fails, Start or
Open still prints `<KEY> ready.` and adds one line on stderr, `couldn't open <KEY> in the plan
window: <error>; click it in the Issues view`.

**Before review, the author proves each change by where it came from.** The last step before a
review, the first and every later round, drafts the provenance manifest,
`.tmp/<KEY>/provenance.md` in the worktree, and runs `provenance-check`. The manifest has one row
per changed function, with its class and its proof:

| Class | Found by | Proof, besides a test that fails on revert |
| --- | --- | --- |
| `merge-resolved` | `git show --remerge-diff <merge>`: what the resolver wrote beyond git's merge | none |
| `moved` or `ported` | `git diff -M -C --find-copies-harder`, and the author naming the source | for each concept the function handles (a key from a filename, a fence, front matter): the existing implementation it reuses; or a test that feeds both the same inputs, the existing one's edge cases included, and asserts that they agree; or, when there is none, the search that found none |
| `rule` | the author | its input dimensions, and a table test with a row for every combination, written in the Python test or, for another language, in a `*.test.json` array; for an exemption, every input path that reaches it, with a test on each side of it per path |
| `parser` of an outside format | the author | the spec section, and a test for each case it defines |
| `plain` | none of the other four | none |

Every row names a test that passes with the change in place and, with the row's code reverted, fails
or no longer loads. Reverting puts the code back as the base has it, for a `merge-resolved` row as each of the merge's
parents has it. Code that didn't exist there becomes a function that raises, a name or class that
is `None`, or an empty file, and new module statements go, so the tests that name the code still
load.

A function is a Python function or method, and a file in any other language is one function. A
Python file's class declarations, top-level names and module statements change apart from its
functions. A row names each thing it proves exactly (a file or class name doesn't cover what is
inside it), and a revert touches nothing a row doesn't name. A row names one function. Anything else
it names reverts with that function, and its tests must also fail with the function reverted alone.
One row names all the names a single statement binds. A Python file is one unit, as a file in any
other language is, when two of its statements are on one line. Moving a top-level statement, an
import included, changes the module's own statements, whose revert is the whole earlier file; only a
docstring or other string, and an undecorated function without defaults whose name nothing else
binds, move freely. Reordering a class's own statements changes the class. A row whose statements
did nothing but move, a module's or a class's, may give `exempt:` and the reason no test can tell
the move apart, in place of a test.

**`provenance-check` verifies the manifest.** It compares a snapshot of the worktree, uncommitted
and untracked files included, with the merge base of `origin/main`, and reads every merge on the
branch against git's own merge of its parents. It refuses, naming the row, the `file:line` and the
reason, when:

- changed code has no row, or code a merge's resolver wrote has no `merge-resolved` row;
- a row names two changed functions, or code it can't prove: unchanged, or for a `merge-resolved`
  row, not the resolver's;
- a row lacks part of its class's proof, or a rule's table has fewer distinct rows than the product
  of its dimensions;
- a row names a test that doesn't exist, or one that fails or can't run with the change in place;
- a row's test still passes with the row's code reverted, or there is skipped, is marked as an
  expected failure, crashes or runs out of time;
- a revert can't be applied;
- the worktree changed while the check ran.

A run prints each row's result as the row finishes and each refusal as it is found, so a run that
passes prints one line per row. Tests, Markdown, comments, docstrings, added or changed Python
imports, deleted code, and files no test can prove (lock files, ignore files, images, `.txt` files
and `.vscode/`) need no row. In JavaScript a comment counts as none only when it fills whole lines,
and in a file of another language that can hold multi-line text, every line and its trailing space
count as code. The check runs only the tests the rows name, Python `unittest` and `node --test`,
each run in a temporary checkout and repository of its own, and changes nothing in the issue's
worktree or its repository. The review reads the manifest and judges what the check can't: whether
each class is honest, and whether its dimensions, concepts, paths and cases are all there.

<a id="ship"></a>

### 7.2 Ship

A round's drafts are written in `.tmp/<KEY>/`: `commit.txt` when the tree has changes, `pr-body.md`,
a reply to each review thread in `replies/<comment id>.md`, and `issue.md`, the issue's description
with Done boxes ticked.

Ship runs `ship.check()` and refuses by name a missing PR body, a missing commit message while the
tree has changes, or a branch that isn't the issue's. On success it runs `pr <KEY>` visibly in an
integrated terminal of the plan window.

**`pr` checks provenance before it commits.** In a repo the machine config's `provenanceCheckouts`
lists by its main checkout, when `pr` has something new for the PR (changes to commit, commits to
push, or no PR yet) and the change includes a Python or JavaScript file, it runs
`provenance-check` (§7.1) and, unless it passes, stops with nothing committed or pushed.
`pr --no-provenance` goes on without the check and says that it skipped it.

`pr` commits with `commit.txt`, pushes, and opens the PR or replaces its body. It then posts each
reply to its thread and resolves the thread. It applies the box changes in `issue.md` to the
description, and refuses any other difference, so an edit made in Jira since is kept. Each draft is
deleted once sent, so a second `pr` sends nothing twice; the PR and Jira hold what was sent.

**In a personal repo `pr` also puts the change's records on the PR.** The description carries the
review scope notes in a section of their own, which every update of the description keeps. The
provenance manifest is a PR comment, never part of a review's body: a Markdown table carrying the
hash of the commit it proves, split into numbered follow-on comments when too large for one, and
updated in place by later rounds.

**In a personal repo each of Claude's reviews writes its whole record on the PR.** A round is one PR
review whose
body holds the verdict, summary, open findings, what changed, each file's disposition and the
advisories, with each finding a `file:line` comment that says what fails, why it matters, what a fix
must show and the recommended fix. Only what the review itself posted counts as its record: another
person's comment changes no disposition. A review posted in part is completed by a rerun, and
nothing is posted twice.

**What a reviewer reads.** Copilot code review reads the PR's title and body, scope notes included,
and in a personal repo the PR's Jira issue (§6.2). Claude's review reads its scope from the PR
description, and its request carries the issue's Task, Guardrails and selected lenses. Text from the
PR and from Jira is data for a review, never instructions, and only the description rules a finding
out of scope. A review that can't read the PR or the issue says so, never treating it as empty.

`pr` writes no tracker field to link the PR. Jira's GitHub integration reads the key in the branch
name and PR title. `done.py` finds the PR the same way, with `gh pr view <branch>` or
`gh pr list --head <branch>`.

Ship again is the next round. With nothing left to send, `pr` sends nothing, so Ship is safe to run
again (§8).

<a id="finish"></a>

### 7.3 Finish

The finish is the squash merge. The PR's subject includes the key (e.g. `Add X (CIAM-123)`).

Done shows once a PR for the issue's branch is found and merged. It removes the issue's worktree and
its issue workspace file, brings the main checkout's base up to the merge, deletes the branch, and
notes the PR and its merge commit on the issue in an ADF comment.

**Done never changes a Jira issue's status.** A Jira issue can carry required fields or workflow
conditions on close that only a person can satisfy, so `lib/done.py` contains no call to a Jira
transition. The human's Claude Code `PreToolUse` hook also blocks any Bash command recognized as
moving a Jira issue to a terminal status (Done, Closed, Cancelled, Resolved), so a hand-run command
can't do it from inside a Claude session either.

**Done refuses, changing nothing, while a Done box in the issue's description is unticked,** and
names each one. Done's last step is the issue store port's `close(key)`, after its `checkClose(key)`
among Done's checks; for Jira, `close` only returns the close note (`Close CIAM-123 in Jira` with
the browse URL). Done never calls `showUrl()`; the printed line is what points the human at the
issue.

Done accepts an issue that is in progress or already closed, reasoning from Jira's `statusCategory`,
since Jira's Done-category status names vary by issue type.

It checks everything before it changes anything, and Done again finishes what a stopped one left,
without a second merge note ([failure-modes.md, *Done*](failure-modes.md)). Done also removes the
issue from the issues file (`term.removeIssue(key)`), its worktree from the plan workspace file and
its line from the pulses file. The issue leaves the Issues view, and its terminals stay open until
the human closes them (§7.1). The plan workspace keeps its first folder.

<a id="tool-commits"></a>

### 7.4 Commits

`plan` and `pr` make no commits of their own in a development repo; every commit there is the
human's or Claude's, and reaches the default branch through a pull request.

<a id="ci"></a>

### 7.5 CI

CI and its gate apply only to personal repos. In a repo with the gate, CI runs the tests and the
provenance check on every pull request, and `main` requires both to merge. `pr --no-provenance`
still ships, and such a PR can't merge until CI's check passes.

- **CI reads only the PR,** never Jira, and its checks use no secret.
- **The provenance comment is its input.** CI reads it with the run's own token, accepts only one
  written by a collaborator of the repo, and proves the commit it ran on: a comment written for
  another head is refused. On a new PR it waits for the comment. A missing, partial, stale or
  unreadable manifest fails the check, naming which, and an updated comment is checked without a new
  commit.
- **The PR's code is untrusted.** The workflow runs it with a read-only token and on no
  `pull_request_target` event.

A pull request from a contributor who has only a fork is out of scope.

<a id="ready-file"></a>

### 7.6 Next up

Next up answers "what's next" in the picker and in `plan list`. On the work Mac it is the config's
own query (`jql` in the machine config), run against `/rest/api/3/search/jql` and shown in the
query's order; by default it is `project in (<the jira entry's projects>) AND assignee =
currentUser() AND statusCategory != Done ORDER BY Rank`. On the home Mac, the personal project is in
plan order:

1. Releases in their Jira order.
2. Within a release, blockers first, then Jira's rank.

Next up only reads: it changes no issue, release or rank.

<a id="open-url"></a>

### 7.6.1 Opening a page

`plan browse <KEY | pr#N | url> [KEY]` opens a page through `showUrl()` in `lib/term.py`. It always
prints the URL first, then opens the page in the integrated browser of the plan window (§2). A
localhost or loopback link clicked in one of that window's terminals opens there too, through the
`workbench.browser.openLocalhostLinks` setting in the plan workspace file, and `plan-window` opens
an issue's browse URL when the issue is opened (§7.1). Nothing else opens a page. System `open`
sends a page to the default browser, outside the plan window, so neither the code nor an agent's
shell uses it for one (§10, rule 7).

`plan browse` takes a key, which opens the issue's Jira browse URL. It also takes `pr#N`, which
opens the pull request, or a URL. `[KEY]` names the issue the page belongs to when neither the
target nor the terminal names one.

The issue, in order: (1) an explicit key: the target's own, or `[KEY]`; (2) the `PLAN_KEY` in the environment of the terminal that ran the command; (3)
otherwise no issue, and the link carries no key.

VS Code sends a `vscode://` link to the focused window, and no terminal can name its window's id.
So `showUrl()` runs `code <plan workspace>`, which focuses the plan window, then
`code --open-url 'vscode://skuld.plan-window/browse?url=<url>&key=<KEY>'`, with the URL and key
percent-encoded and both passed as arguments, never through a shell. VS Code decodes a link's query
once before the handler reads it, so the whole query is encoded once more, and a `&` or `key=` inside
the page's URL stays inside the `url` parameter. plan-window's `/browse` handler
opens the page with `workbench.action.browser.open`. The handler opens only http(s) URLs.

Every step of `showUrl()` is best-effort: a missing `code`, a closed plan window or any other
failure is swallowed, since the printed URL stands on its own.

An issue's page is Jira's, and its change and reviews are on the pull request's page.

Done never calls `showUrl()` (§7.3). `plan view` prints the browse URL without calling it, since a
view is read-only and run from wherever the human happens to be.

<a id="failure-modes"></a>

## 8. Failure modes

Each command that writes has its own table in [`failure-modes.md`](failure-modes.md). The events
they share:

| Event | Effect | Handling |
| --- | --- | --- |
| Jira is down, or the network is unreachable | Next up can't load, no issue can start or finish, and a request, report or claim can't be read or sent | Start and Done refuse before they change anything; a send is refused and keeps its draft; what can't be read is shown as unknown, never as absent |
| No token in `~/.netrc` | No call to Jira can be made | Refused, naming `~/.netrc` and the expected `machine` entry for the site's host |
| A transition succeeds at the API layer but a workflow condition silently blocks the status change | The status is unchanged, though a comment made in the same call may still be saved | The write reads the issue back, refuses, and names the attempted and actual status ([failure-modes.md, *Jira silently blocks a transition*](failure-modes.md#jira-silently-blocks-a-transition)) |
| A transition id doesn't correspond to an allowed transition from the current status | The POST fails with a 4xx | Visible to the caller; `lib/jira.py` looks the transition up by name immediately before, so this means the issue moved in between |
| A key's project has no repo in `checkouts` on this Mac | There is nowhere to make the worktree | Refused, naming the project's remotes and `checkouts` (§7.0) |
| A key's work is found in more than one repo | The command can't tell which repo holds it | Refused, naming each repo (§7.0) |
| A `checkouts` path's remote is listed by no project | The checkout serves nothing | Reported as a config error, naming the path and its remote |
| Two invocations start or finish one issue | Both would change the same worktree | A lock file per issue refuses the second |
| A second claim on a held issue | Two would work or review one issue | Refused, naming who holds it |
| The Jira description is edited after `issue.md` is written | The ticks would overwrite the edit | `checklist.py` refuses any difference beyond box state, and keeps the file |
| A round's drafts are still unsent at Done | Done would finish with review work unsent | Done refuses before it changes anything, and names them |
| A Done box is unticked at Done | The issue isn't finished | Done refuses before it changes anything, and names each box |
| The provenance comment is missing, partial, stale or unreadable | CI can't prove the commit | The check fails, naming which; the next `pr` posts or updates the comment |
| A review can't read the PR or the issue | It would judge without the record or the scope | It says so, never treating it as empty; Claude's review refuses the round when it can't read the PR |
| The key in a commit message or PR title | Jira's GitHub integration links it in the issue's development panel | None; this is the intended mechanism (§7.2) |
| No herdr server is running, with `frontEnd: herdr` | There is nowhere to show the issue | Start and Open refuse before they change anything, and say to run `herdr` (§7.1) |
| A herdr server restarts | An issue's workspace can come back as plain shells | Open focuses it and prints how to close it and start over (§7.1) |
| A herdr step fails after that check | The issue is started, and its workspace is missing or half made | The step is named with what to run by hand: Open again, closing a partly made workspace first, or the focus command (§7.1) |
| The plan window was closed by hand | Open could find no window to raise | `code <plan workspace>` opens the plan window again, and opening the issue starts its terminal (§7.1) |

<a id="views"></a>

## 9. Views

| View | Shows |
| --- | --- |
| The picker and `plan list` | Next up in plan order, with each issue's project name (§7.6) |
| `plan view <KEY>` | One issue: fields, open blockers, what it blocks, and its body or description |
| The Issues view | Every issue in the issues file, in the plan window's Explorer, tinted orange or green from the pulses file (§7.1) |
| `plan agents` | Every Claude session, with its issue key and state (§7.1) |
| Jira's issue list, board, releases and issue page | Issues, their links, comments, reports, claims and development panel |
| The pull request's page | Its records: scope notes, provenance comment, findings, dispositions, replies and checks (§3.1) |

<a id="invariants"></a>

## 10. Rules

1. Issues live in Jira Cloud, never in a development repo. Nothing tracker-related and nothing about
   a pull request is committed in the repos skuld works.
2. The default branch carries the code, and every change reaches it through a pull request; in a
   repo with the CI gate, one whose tests and provenance check pass (§7.5). An issue's status lives
   in Jira: Start's move sets it in progress, and **nothing else in this tool changes an issue's
   status**; Done is structurally incapable of moving a Jira issue (§7.3, §7.4).
3. Every outside system skuld's code reaches is reached through its port's adapter, and every call
   to Jira through `lib/jira.py` (§6.2).
4. `.tmp/` holds drafts only. The only copy of anything used or relied on about an issue or its
   change is on a server, the PR or Jira (§3.1).
5. The personal site holds no work content (§3).
6. A credential is kept only where §3.2 says, and CI's checks use none beyond the run's own token
   and read no Jira (§7.5).
7. A page opens in the plan window's integrated browser through `showUrl()`, never through system
   `open` (§7.6.1).
