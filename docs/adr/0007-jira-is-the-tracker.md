# ADR 0007: Jira is the tracker, records live on the server and CI gates main

## Contents

- [1. Status](#status)
- [2. Context](#context)
- [3. Decision](#decision)
  - [3.1 The tracker](#tracker)
  - [3.2 Existing tickets, keys and records](#migration)
  - [3.3 The commands](#commands)
  - [3.4 Records about a change](#records)
  - [3.5 CI](#ci)
  - [3.6 Reviewers and credentials](#reviewers)
  - [3.7 What this supersedes](#supersedes)
- [4. Alternatives considered](#alternatives)
  - [4.1 The tracker](#alternatives-tracker)
  - [4.2 Where records live](#alternatives-records)
  - [4.3 CI and review](#alternatives-ci)
  - [4.4 The commands and the migration](#alternatives-commands)
- [5. Consequences](#consequences)
  - [5.1 What follows](#follows)
  - [5.2 Open questions](#open-questions)

<a id="status"></a>

## 1. Status

Accepted. Supersedes parts of [ADR 0001](0001-file-ticket-store.md), [ADR 0002](0002-vscode-front-end.md), [ADR 0004](0004-one-plan-window.md) and [ADR 0006](0006-the-ticket-store-is-skulds-tracker.md) ([§3.7](#supersedes)).

<a id="context"></a>

## 2. Context

skuld's tracker has been a git repo of Markdown files that skuld defines, checks, commits and shows. It still lacks an automatic push, a check before each push, progress over months and any way for CI to read it, and each of those is more of skuld to build. None of the hosted trackers compared ([§4.1](#alternatives-tracker)) keeps issues as plain Markdown and YAML in a git repo with no database. That requirement is dropped, which puts them in reach.

The records about a change are local. The review's scope notes, Claude's review record and the provenance manifest are read from the worktree's `.tmp/`, so no other machine, CI or hosted reviewer can read them, and removing a worktree loses them. skuld has no CI and `main` has no branch protection, so a failing or unproven branch can be merged. skuld is a public repo.

<a id="decision"></a>

## 3. Decision

<a id="tracker"></a>

### 3.1 The tracker

Jira is skuld's tracker, and the file ticket store is replaced. The home Mac uses a personal Jira Cloud Free site, separate from the work site, with one company-managed space (Atlassian's name for a project). The work Mac keeps its work site. Each Mac's config says which site it uses ([architecture §3](../architecture.md#storage)). Releases are milestones.

A trial on the free site precedes the cutover: releases with dates that reorder, a progress report, and an API token that creates an issue and moves it. The trial uses a key other than `SK` and a scratch repo.

The personal site holds no work content. Nothing sent to it or to a public repo's PR, the cutover included, holds work content or a local path, and its sender checks it before sending.

<a id="migration"></a>

### 3.2 Existing tickets, keys and records

- Every ticket moves, open and closed, and keeps its number, written unpadded: `SK-0112` becomes `SK-112`. A closed ticket arrives closed.
- Each milestone becomes a release, and each `blocked_by` entry a Blocks link.
- Each body is converted to Jira's format, and each `## Log` line becomes a comment.
- A ticket's After merge list stays a section of the issue's description. The `host` field is dropped.
- The imported copy holds no work content and no local path: each reference to the work site, its project keys and its repos is replaced with a neutral one, and the copy is checked before anything is sent.
- The issues repo is frozen after the cutover. It keeps its history, the store's review files included, and stays readable.
- Work in progress carries over: a review under way finishes, a PR with recorded rounds keeps its findings and dispositions in its next round, and an open PR gets its scope notes and manifest on its next `pr` run. Anything carried onto a public PR is held to the rule in [§3.1](#tracker).

<a id="commands"></a>

### 3.3 The commands

- Done never transitions a Jira issue. While a Done box is unticked, Done refuses and changes nothing ([architecture §7.3](../architecture.md#finish)).
- Next up for the personal project is release order, then blockers first, then Jira's rank. The work Mac keeps its own query ([architecture §7.6](../architecture.md#ready-file)).

<a id="records"></a>

### 3.4 Records about a change

`.tmp/` holds drafts only, in every repo. In a personal repo, whose issues are on the personal site, the only copy of a record about a change that is used or relied on is on a server, the PR or Jira ([architecture §3.1](../architecture.md#records)).

- The provenance manifest is a PR comment, a Markdown table carrying the hash of the commit it proves, split into numbered follow-on comments when it is too large for one.
- Review scope notes are a section of the PR description.
- Review findings and dispositions are on the PR. Claude's review writes its whole record there, as Copilot's does, placing each finding where GitHub accepts it.
- In a personal repo, review requests, and the report whose arrival turns an issue green, are in Jira.
- In a personal repo, claims on who is working or reviewing an issue are on the Jira issue. A claim names its Mac and process and is released when the work finishes. The earliest of two wins. A dead claim from the same Mac is replaced, and one from another Mac is released only by a command the human confirms. Short process locks stay local.
- Nothing about a PR is committed to the codebase.
- In a personal repo, a report Jira can't be asked about leaves the issue's colour as it was and shows as unknown.

The PR records and the CI gate apply to personal repos only.

<a id="ci"></a>

### 3.5 CI

CI reads only the PR, never Jira, and its checks use no secret. It accepts a provenance comment only from a collaborator of the repo. The test check and the provenance check are both required to merge into `main`, and bind administrators too ([architecture §7.5](../architecture.md#ci)). Contributors who have only a fork are out of scope.

- PR code runs only in `pull_request` jobs with a read-only token, never in a job another trigger starts.
- The gate trusts a PR's changes to the workflow and the checker, and the owner reads them before merging.
- The test check runs the repo's `.plan-suite` commands. End-to-end suites are outside the gate.
- The run waits a set time for a complete comment for its head. `pr` re-runs it after correcting a comment with no new commit.
- On a change with Python or JavaScript, `pr` treats a comment that is missing, partial, unreadable, stale or unlike an unsent draft as something to send: it restores a missing draft from the last complete comment a collaborator wrote, checks it and posts, or says to redraft.
- A change with no Python or JavaScript passes the provenance check, with or without a comment.

<a id="reviewers"></a>

### 3.6 Reviewers and credentials

In a personal repo, Copilot code review reads the PR's Jira issue through Atlassian's MCP server with the owner's own read-scoped API token. [Atlassian API tokens aren't bound to one site](https://developer.atlassian.com/cloud/rovo-mcp/guides/configuring-authentication-via-api-token/#limitations), so the token's account is a member of the personal site only. The repository's MCP configuration [also serves Copilot cloud agent](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers#introduction), which can read with the token too. Code review also reads [the pull request's title and body](https://docs.github.com/en/copilot/responsible-use/code-review), which is where the scope notes go. Its comments are public on a public repo.

A reviewing or reply-drafting agent of skuld's is passed only the PR text written by the owner, a collaborator or a reviewer `pr` asked. Each credential's home and scope are in [architecture §3.2](../architecture.md#credentials).

<a id="supersedes"></a>

### 3.7 What this supersedes

Of [ADR 0001](0001-file-ticket-store.md#decision):

- Superseded: issues outside Jira's work site being files in a ticket store, with its layout, `store.yml`, watcher, front matter and padded numbers; Done closing a ticket; and review files living in the store.
- Stands: Done never changes a Jira issue's status, Jira stays the work tracker, one issue's work stays in one repo, and no development repo holds tracker files.

Of [ADR 0006](0006-the-ticket-store-is-skulds-tracker.md#decision):

- Superseded: the store as skuld's tracker (§3.1), ADR 0001's store rules as adopted, a web page for every ticket among them (§3.2), the store's layout with its `host:` field (§3.3), writes and sync (§3.4), the server's ticket and review pages and its reading of the store (§3.5), and writing and reading `host:` (§3.6). Issue pages are Jira's, and a personal repo's review pages the PR's.
- Open: whether a local server remains, with its dashboard (§3.5), its links (§3.6) and DuckDB (§3.7). The server is parked until Jira's boards and reports have been used, and this ADR decides nothing about its future.

Of [ADR 0002](0002-vscode-front-end.md#decision) and [ADR 0004](0004-one-plan-window.md#decision):

- Superseded: the ticket store as a folder of the workspace, `plan.ticket`, and a store ticket in an editor tab. An issue opens as its Jira page.
- Stands: everything else they decide, with a first workspace folder that Done never removes.

<a id="alternatives"></a>

## 4. Alternatives considered

The owner chose each decision from the alternatives laid out.

<a id="alternatives-tracker"></a>

### 4.1 The tracker

The owner selected Jira from a comparison matrix of the alternatives, and checks of Jira's features validated the choice. skuld already talks to it, through `lib/jira.py`, and it gives `SK-123` keys, PR links by key, ranked and ordered releases, and blocker links. The Free plan allows [up to 10 users](https://support.atlassian.com/jira-cloud-administration/docs/explore-jira-cloud-plans/).

- **Keeping the file store.** It is the one option with plain files in git, and that requirement is dropped. What it still lacks ([§2](#context)) would have to be built.
- **Linear.** skuld has no adapter for it, which decides it. Its Free plan has a [limit of 250 issues](https://linear.app/pricing) and its milestones [can't be shared across projects](https://linear.app/docs/project-milestones).
- **Azure DevOps.** GitHub work links by [`AB#<id>`](https://learn.microsoft.com/en-us/azure/devops/boards/github/link-to-from-github#use-ab-to-link-from-github-to-azure-boards-work-items), not by skuld's keys, milestones go through Epics, and skuld has no adapter for it.
- **GitHub Issues.** Its milestones track work [in a repository](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones), and skuld has no adapter for it.
- **GitLab.** [Blocked items](https://docs.gitlab.com/user/work_items/linked_items/#blocked-items) need a paid tier.
- **Plane.** Its [GitHub integration and milestones](https://plane.so/pricing) are paid.
- **A team-managed space.** Reordering releases, which is milestone order, is [documented for company-managed spaces](https://support.atlassian.com/jira-cloud-administration/docs/manage-versions/#Reschedule-a-version).

<a id="alternatives-records"></a>

### 4.2 Where records live

- **`.tmp/` in the worktree.** Only that Mac can read it, and the copy that counts has to be on a server.
- **Files committed on the PR branch.** They would reach `main` with the squash merge and add to every diff. The only precedent found for files like these is release notes, and review data usually lives in git refs or an outside service.
- **The private issues repo, read by CI with a deploy key.** The key reads the whole repo, so anyone with write access to skuld could read every ticket, and the job holding the key has to be kept apart from the job running the PR's code. Runs triggered from a forked repository [get no secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions#using-secrets-in-a-workflow).
- **Publishing the issues repo.** Its files and history hold work references and local paths.
- **A second public repo, or a hosted database or dataset, for records.** Each is one more store to keep, push to or hold a token for. The PR needs none.
- **The manifest in a review's body.** A review's body is the reviewer's record. The manifest is the author's and changes with a fix, so it is a regular comment the author's rounds update.
- **Requests and reports split between the PR and Jira, or all on the PR.** All on the PR would make `pr` open a draft PR before the first report. CI and Copilot don't need either, so Jira holds both.
- **Requests and reports staying local.** Another machine couldn't pick them up.
- **Claims on the PR.** An issue is claimed before any PR exists.
- **Every lock on the server.** Each command would need the network to take a lock, and a crash would leave claims to clear by hand. A process lock protects only local files and worktrees.

<a id="alternatives-ci"></a>

### 4.3 CI and review

- **CI that only reports.** `pr --no-provenance` could then merge unproven code.
- **CI reading Jira or the issues repo.** With the manifest on the PR, CI needs no key.
- **Claude's review running in CI.** It needs a Claude credential in the repo's secrets.
- **Letting the admin bypass the gate.** The owner could then merge the failing or unproven change the gate is there to stop.
- **A verdict from the base branch's workflow and checker.** The gate states its limit instead, and the owner reads changes to those files.
- **An empty commit to re-run the check.** `pr` re-runs the run, so a corrected comment needs no commit.
- **End-to-end suites in the gate.** They need a runner set up for VS Code and herdr.
- **Keeping the manifest draft until Done.** The other Mac would not have it; the PR's comment is the copy that counts.
- **The data-only rule alone for PR comments.** A stranger's text would still reach an agent that holds the owner's credentials.
- **Barring Copilot cloud agent from repos with the token.** The token's account bounds what any Copilot feature can read.
- **Checking only the import for work content.** Carried review rounds would reach a public PR unchecked.
- **A service account's token for Copilot.** It is a separate identity, revocable without touching the owner's access, and Jira shows its calls as its own. The owner's own token is one thing less to set up.
- **The PR records and the gate in work repos**, switched on or switchable. Work repos get a later decision, once the arrangement works in personal ones.

<a id="alternatives-commands"></a>

### 4.4 The commands and the migration

- **Done warning about unticked boxes, or not reading them.** Either lets an unfinished issue be finished. Done refuses, as it does for a file ticket.
- **Next up by Jira rank alone, or by a query per Mac.** Either drops the release and blocker order. The work Mac, which has its own query, keeps it.
- **Clearing a colour when Jira can't be read.** An outage would clear finished work.
- **Claims that expire by time.** A claim from the same Mac is judged by its process, and one from another Mac by the human.
- **Removing the local server, or having it call Jira.** Both wait until Jira's boards and reports have been used.
- **`host` as a Jira custom field.** Nothing needs it until work on two Macs does.
- **The After merge list on the PR.** The owner kept the list in the issue's description.
- **Moving only open tickets.** Closed history would be readable only in the old repo.
- **New numbers in Jira.** Every old reference would need a lookup. A kept number means an old reference names the same number; finding work made under a padded key is open ([§5.2](#open-questions)).
- **Leaving out the tickets that name work, or moving them as written.** The first leaves their numbers unused; the second puts work references on the personal site.

<a id="consequences"></a>

## 5. Consequences

<a id="follows"></a>

### 5.1 What follows

- The file store's adapter, commands, checker, watcher and key padding are deleted, and the tickets that only served them are closed.
- The tickets move in one import, after the trial passes.
- In a company-managed space the [velocity chart needs the Scrum space template](https://support.atlassian.com/jira-software-cloud/docs/view-and-understand-the-velocity-chart/), and the [burnup chart applies only to Scrum boards](https://support.atlassian.com/jira-software-cloud/docs/view-and-understand-the-burnup-chart/).
- Atlassian [may deactivate an inactive free site](https://support.atlassian.com/jira-cloud-administration/docs/what-is-the-free-jira-cloud-plan/#Inactive-Free-apps-will-be-deactivated) and gives no number of days there, so the personal site is opened in a browser at least monthly.
- Copilot's read needs the repository's MCP configuration, with the token in a secret [prefixed `COPILOT_MCP_`](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers), and API-token access [enabled by the Atlassian organization's admin](https://developer.atlassian.com/cloud/rovo-mcp/guides/configuring-authentication-via-api-token/). Copilot code review leaves out MCP tools that aren't marked read-only.
- Atlassian API tokens [expire](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/#Create-an-API-token), so each is replaced at least yearly.
- GitHub [re-runs a run for up to 30 days](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs); after that a corrected comment needs a new commit.
- A Copilot comment can quote what it reads, which is why the personal site holds no work content.
- Records that were on one Mac now need Jira or GitHub to be reachable.
- The architecture no longer describes the local server. Issue pages are Jira's, and a personal repo's review pages the PR's.

<a id="open-questions"></a>

### 5.2 Open questions

Nothing above settles these. Each is OPEN.

Tracker and migration:

- Whether Jira's link type, status and issue type names are matched by setting up the site, or configured.
- Whether the trial's space is separate from the final one and removed afterwards.
- How Jira is made to assign chosen numbers; how types and `wontfix` map; whether `ordinal` becomes rank; what happens to `opened`, `closed`, `guide`, `pr` and `points`; and what happens to store edits made between the migration and the freeze.
- How a branch, worktree or PR made under a padded key (`SK-0112`) is found under its Jira key (`SK-112`).
- How the issues repo is frozen.

Commands and the plan window:

- What the plan window's first folder is.
- The local server's future, with its dashboard, links and DuckDB queries.
- Whether Next up is limited to assigned issues.
- How `new_issue` gets the helper skills it needs, which the home Mac lacks.

Records:

- How a repo is known to be personal, and whether one switch covers all the PR records.
- Where a work repo's review records live, and whether requests, reports and claims apply to the work site.
- Which step sends the report to Jira, and whether requests and reports are comments or fields.
- How the status engine learns that a report arrived and how often it may ask, and how it learns of a review's findings with no GitHub call on a tick.
- How long a CI run waits for the provenance comment.
- How a repo declares the runner its tests need.
- How the checks that nothing sent holds work content or a local path are made.
- The command that releases another Mac's claim.
- What the scope notes' section is called, and which wins when the draft and an edit on GitHub differ.
- Where the explanations of review findings live, and how the view that shows them learns of changes.
