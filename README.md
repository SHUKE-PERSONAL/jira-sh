# jira-sh

A minimal bash CLI for Jira Cloud. One command: `jr`.

## Setup

```bash
# 1. Clone
git clone https://github.com/shukebeta/jira-sh ~/Projects/jira-sh

# 2. Install (symlinks ~/.local/bin/jr; on Windows also ~/.local/bin/jr.ps1)
bash ~/Projects/jira-sh/install.sh

# 3. Set env vars in ~/.bashrc
export JIRA_BASE=https://yourcompany.atlassian.net
export JIRA_EMAIL=your@email.com
export JIRA_TOKEN=your-api-token
# Optional: pipe-separated project keys for resolving bare ticket numbers (default: MT|DOS)
export JIRA_PROJECT_PREFIXES="MT|DOS"

# 4. Reload
source ~/.bashrc
```

### Windows: running `jr` from PowerShell

`jr` is a bash script, so PowerShell can't run it directly. On Windows
`install.sh` also installs **`jr.ps1`** beside `~/.local/bin/jr` — a thin wrapper that
runs the bash `jr` under Git Bash and forwards arguments, stdin, output and the
exit code. PowerShell resolves a bare `jr` to it, so `jr view PROJ-123` works
from a PowerShell prompt and from anything that shells out to PowerShell (e.g.
GitHub Copilot's terminal). It needs [Git for
Windows](https://git-scm.com/download/win) for `bash.exe`.

Two things have to be set at the **Windows** level, because a PowerShell session
never reads `~/.bashrc`:

```powershell
# 1. ~/.local/bin on the Windows PATH — new PowerShell sessions pick it up. install.sh
#    prints this exact line with the right path if it isn't there yet.
[Environment]::SetEnvironmentVariable('Path',
  [Environment]::GetEnvironmentVariable('Path','User') + ";$env:USERPROFILE\.local\bin", 'User')

# 2. the JIRA_* vars as Windows *user* env vars. bash inherits them; a
#    non-interactive bash does not source ~/.bashrc, so exports there never
#    reach the jr the wrapper runs.
[Environment]::SetEnvironmentVariable('JIRA_BASE',  'https://yourcompany.atlassian.net', 'User')
[Environment]::SetEnvironmentVariable('JIRA_EMAIL', 'your@email.com', 'User')
[Environment]::SetEnvironmentVariable('JIRA_TOKEN', 'your-api-token', 'User')
[Environment]::SetEnvironmentVariable('JIRA_PROJECT_PREFIXES', 'MT|DOS', 'User')
```

If PowerShell answers *"running scripts is disabled on this system"*, allow
local scripts once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

Two rough edges of running a `.ps1` rather than a native `.exe`, both on Windows
PowerShell 5.1 only: a redirected `jr ... 2>&1` shows jr's stderr as a
PowerShell error record (the message is intact, the exit code is correct), and
stopping the output pipeline early (`jr ls | Select-Object -First 3`) leaves
`$LASTEXITCODE` unset even though the call succeeded. PowerShell 7 has neither.

Markdown bodies: prefer `--body-file` so bash reads the file itself. Windows
PowerShell 5.1's `Get-Content` decodes files as ANSI, which mangles non-ASCII on
the way into the pipe.

```powershell
jr comment PROJ-123 --body-file report.md            # exact bytes, any PS version
Get-Content -Raw -Encoding UTF8 report.md | jr comment PROJ-123
```

## Usage

```bash
jr ls                                  # your open tickets
jr search "project = MT AND sprint in openSprints()"
jr move PROJ-123 "In Review"
jr comment PROJ-123 "Deployed to staging"
jr comment PROJ-123 --body-file report.md      # markdown → native ADF
cat report.md | jr comment PROJ-123            # ...or from stdin
jr comment PROJ-123 "@[Rod Hardcastle] could you take another look?"   # mention
jr view PROJ-123
jr attachment PROJ-123 2739501 --output sample.xml   # download one attachment
jr help
```

A bare `.`, `@`, or an omitted `TICKET` derives the ticket from the current
branch name (e.g. on `feature/mt-63504` you can just run `jr view`). A bare
number (`jr view 63504`) is resolved against `JIRA_PROJECT_PREFIXES`.

`--json` is a global flag: on `search`/`ls` it emits a JSON array, on `view` a
single object (with an `attachments` array), on `create` the `{key,url}` of the
new ticket — pipe it to `jq`
(`jr ls --json | jq -r '.[].key'`). Human-rendered output is the default.

## Commands

| Command | What it does |
| --- | --- |
| `search "<JQL>" [--limit N]` | Run a JQL query; lists key/status/summary per hit. `--json` for a parseable array. |
| `ls [filters] [--limit N]` | List tickets. No args = your open tickets. Filters: `--status`, `--project`, `--epic`, `--assignee NAME\|me\|none`, `--team` (needs `[create.team].field`). `--json` supported. |
| `fields [--project K] [--type "T"]` | List createable fields for a project + issue type (required first) with field ids and, for selects, option id/label pairs. No existing ticket needed. `--json` supported. |
| `start [TICKET]` | Start work: reach In Progress in one hop, or via Ready when Jira blocks the direct jump. Claims the ticket; handles the CapEx gate. |
| `move <TICKET> <STATUS>` | Transition a ticket (moving to In Progress claims it for you; errors if owned by someone else). |
| `comment <TICKET> [TEXT]` | Add a comment. Markdown (headings, code, lists, bold, inline code) renders as native ADF. Body from `TEXT`, `--body-file <path>`, or stdin. `@[<name>]` / `@<email>` mentions a user — see [Mentions](#mentions). Local images `![alt](path.png)` upload as attachments and show inline — see [Images](#images). |
| `view [TICKET]` | Show a ticket's fields and full rendered description, plus its attachments (id, filename, type, size, download URL). `--json` carries them in an `attachments` array. |
| `attachment <TICKET> <ID\|FILENAME> --output <PATH>` | Download one attachment (read-only — no upload/delete). Selector is the attachment id or its unique filename; see [Attachments](#attachments). |
| `resolve [--force] [TICKET]` | Move to review, then fill the review template comment from the current branch's PR. |
| `approve [--force] [--no-sql] [--no-jenkins] [TICKET]` | Finish review, then fill the Code Review Checklist (see below). |
| `merge [--pr <URL\|N>] [TICKET]` | Merge the approved PR, then move Merge → Test in Main (the workflow posts its own "Merged" comment). The PR is `--pr` if given, else the current branch's when its key is `TICKET`, else the single open/merged PR in the cwd repo whose title starts with (or head branch carries) `TICKET` — none or several is an error that lists the candidates. `--pr <URL>` works outside a git repo; with no `TICKET`, the ticket is the PR's own key (title, else head branch). |
| `create --title "..." [...]` | Create a ticket from `~/.jr.toml` defaults, with per-invocation overrides (see [Creating tickets](#creating-tickets)). |
| `edit [TICKET] [--title ...] [--body ...]` | Update the title and/or body of a ticket you reported (`--force` edits any ticket). |
| `set-field <TICKET> <FIELD> <VALUE\|--list-options>` | Set a custom field via the Edit screen; `--list-options` lists a select field's allowed values. |
| `transitions <TICKET>` | List available transitions. |
| `assign [TICKET] [NAME]` | Assign to a user (fuzzy name/email match); NAME omitted = assign to yourself; TICKET omitted = current branch. |
| `assign -u\|--unassign [TICKET]` | Clear the assignee. |
| `users <TICKET> [query]` | List assignable users. |

## Attachments

`jr view` lists each attachment with its id, filename, MIME type, size and
download URL; `jr view --json` carries the same list in an `attachments` array.
Download one with:

```bash
jr attachment PROJ-123 2739501 --output sample.xml      # by id (never ambiguous)
jr attachment PROJ-123 sample.xml --output sample.xml   # by filename (must be unique)
```

The selector is the attachment id or its filename — exact match first, then a
unique case-insensitive match; an ambiguous selector is rejected. The download
goes through `/rest/api/3/attachment/content/{id}` with a binary-safe helper
that sends no `Accept: application/json` header (that header gets HTTP 406 from
the endpoint) and writes bytes straight to the output file, so they never pass
through stdout — which is also what keeps `jr.ps1` from corrupting them.
Missing selectors, ambiguous filenames, HTTP errors, and transfers that break
mid-download all fail with a non-zero exit and leave no partial output file.
Upload and delete are out of scope; manage those in the Jira UI.

## Images

`jr comment` embeds local images written with standard Markdown image syntax:

```bash
jr comment PROJ-123 --body-file report.md    # report.md contains ![kibana](./shot.png)
```

Each local image is uploaded as an attachment to the ticket and rendered inline
in the comment at the image's real pixel dimensions (PNG, JPEG, GIF, WebP and
BMP). Relative paths resolve against the `--body-file` directory, falling back
to the current directory (current directory for TEXT/stdin). A missing or
unreadable local image fails before anything is uploaded or posted, naming the
path. Remote images (`![x](https://…)`) are left unchanged and never uploaded.
Images inside inline code or fenced code blocks are ignored, and the rest of
the Markdown — headings, tables, code blocks and text around the image —
renders exactly as before.

## Mentions

`jr comment` turns a mention token into a real ADF `mention` node, so Jira
notifies that person — a plain `@Rod` in the text notifies nobody:

```bash
jr comment PROJ-123 "@[Rod Hardcastle] comments addressed in PR #4669, could you take another look?"
jr comment PROJ-123 "@[rod.hardcastle@xe.com] the same person, by email"
jr comment PROJ-123 "@rod.hardcastle@xe.com a bare email needs no brackets"
jr comment PROJ-123 --body-file note.md          # same syntax in a file or on stdin
```

`@[<query>]` matches the display name or email as a case-insensitive substring,
the same way `jr assign` does, via `GET /user/search` — the person being
mentioned need not be assignable to the ticket — and the match must be unique.
`@<email>` is shorthand for `@[<email>]`. Every other `@` (`@word`,
`@org/team`) stays literal, and so does any `@` inside inline code or a fenced
block — wrap an email address in inline code (`foo@example.com`) when it is
not meant as a mention.

A mention that matches nobody, matches several users, or whose lookup fails
makes `jr comment` exit non-zero and post nothing, so a typo never lands as
plain text:

```
jr: no user matching mention '@[Rod Hardcastle]'
jr: mention '@[Hardcastle]' matches multiple users:
  Rod Hardcastle <rod.hardcastle@xe.com>
  Daniel Hardcastle <dan@xe.com>
```

`jr comments` renders such a mention as `@Rod Hardcastle`.

## Review workflow

`jr resolve` and `jr approve` fill the Jira templates the team's automation posts
on each transition, so you don't hand-edit ADF tables. `jr merge` merges the PR
and moves the ticket; the workflow's own "Merged" comment needs no filling.

```
jr resolve   → Review            (fill the Resolved comment from the PR)
jr approve   → Test in Branch    (fill the Code Review Checklist)
jr merge     → Test in Main      (merge the PR; no comment from jr)
```

Each is idempotent: if the ticket is already in the target status the move is
skipped (and for resolve / approve the comment is still filled). A checklist
already authored by someone else is left untouched; an already-filled comment is
not overwritten unless you pass `--force`.

### `jr resolve`

Moves a ticket → Review, then fills the auto-generated **Resolved** comment from
the current branch's PR: a short bulleted change summary, the PR link, and the
team's review **Checklist**. The first checklist item — *DDT script run using
DFXDDT & in correct folder* — is answered **Yes** automatically when the PR adds
a new file under `DFXSQL/DDT/UpdateScripts/`; otherwise it's left open.

### `jr approve`

Moves Review → Test in Branch, then fills the auto-generated **Code Review
Checklist** comment: ticks the **Done** column, keeps the first three rows plus
the last, blanks **Comments**, and reduces the **Action** line to *Ready for
test*. Not every ticket touches SQL and not every project runs Jenkins, so those
rows can be dropped:

```bash
jr approve              # keep both rows (default)
jr approve --no-sql     # drop the SQL Standards row
jr approve --no-jenkins # drop the Jenkins pipelines row
jr approve -sj          # short forms bundle: -s (no-sql) -j (no-jenkins) -f (force)
jr approve -sjf MT-63504 # skip both rows and overwrite a filled checklist
```

## Creating tickets

`jr create` builds the payload from `~/.jr.toml` (`[create]`, `[create.team]`,
`[create.sprint]`, `[create.extra_fields]`) and lets any invocation override
those defaults:

```bash
jr create --title "Fix widget" --type Bug \
  -F customfield_12533='{"id":"16498"}' \   # Bug Severity QA (raw JSON)
  --component DFX --sprint active
jr create --title "..." --dry-run           # print the JSON payload, create nothing
```

**No config file?** `jr create` also runs without `~/.jr.toml` — supply the
essentials by flag. Project comes from `--project`, else the branch prefix, else
the first `JIRA_PROJECT_PREFIXES` entry; issue type from `--type`; required
custom fields from `-F` (use [`jr fields`](#commands) to discover their ids).
Without a config file the ticket is left unassigned unless you set an assignee.

```bash
# option labels resolve to their ids via createmeta — no need to look up 15985
jr create --project MT --type "Tech Debt" --title "..." -F customfield_13009="Tech 4 Tech"
```

Override flags (all optional; defaults come from config):

| Flag | Effect |
| --- | --- |
| `--project <key>` | Target project key. Falls back to `[create].project`, then the branch prefix, then the first `JIRA_PROJECT_PREFIXES` entry. |
| `-F, --field customfield_X=<value\|json\|label>` | Set any field (repeatable). `{…}`/`[…]` → raw JSON, a bare number → number, a **select option label** → resolved to `{"id": …}` via createmeta (see [`jr fields`](#commands)), anything else → `{"value": …}`. |
| `--component <name\|id>` | Add a component (repeatable); numeric → `{"id":…}`, else `{"name":…}`. |
| `--team <name\|id>` | Override the `[create.team]` default; numeric → `{"id":…}`, else `{"value":…}`. |
| `--assignee self\|none\|<name>` | `self` → you, `none` → unassigned, a name/email → fuzzy-resolved. Overrides `[create].assignee`. |
| `--sprint <id\|active\|none>` | Target a specific sprint id, force the board's active sprint, or attach none. (`--no-sprint` is the same as `none`.) |
| `--refine` | Raise a backlog item: implies `--no-sprint` and (unless `--assignee` is given) `--assignee none`. |
| `--priority`, `--points`, `--type`, `--epic` | Override the matching `[create]` default. |

**Per-issue-type profiles** let a type declare its own defaults and required
fields so `--type Bug` picks the right values without any flags. This is also
how you bind a type-specific select (e.g. Task Category) to the type, so a Tech
Debt ticket doesn't inherit the wrong global category:

```toml
[create.type.Bug]
priority     = "High"
extra_fields = { customfield_12533 = { id = "16499" } }  # Bug Severity QA default

[create.type."Tech Debt"]                                # quote names with spaces
extra_fields = { customfield_13009 = { id = "15985" } }  # Task Category = Tech 4 Tech
```

The `[create.type.<Type>]` key must match the issue-type name (quote it if it
contains spaces). Its `extra_fields` merge over the global `[create.extra_fields]`;
its scalar keys (`priority`, `story_points`, `epic`, `labels`) override the
corresponding `[create]` value.

**Precedence** (highest wins):

```
CLI flag  >  [create.type.<Type>]  >  [create.extra_fields] / [create]
```

## Transition validators

Some workflow transitions enforce required fields. `jr move` handles two
automatically:

**Time Spent** — if Jira rejects the transition with a "time spent" error, jr
prompts for a duration (e.g. `30m`, `1h`). Press Enter to submit `0.1m`.

**CapEx** — if Jira rejects a transition (commonly `→ Ready`) because a CapEx
field is missing, jr prompts `CapEx? [y/N]` and sends the field with the
retried transition. Requires `[move.capex]` in `~/.jr.toml`:

```toml
[move.capex]
field     = "customfield_XXXXX"   # Jira custom field ID for CapEx
yes_value = "Yes"                 # option label when CapEx (default: Yes)
no_value  = "No"                  # option label when not CapEx (default: No)
```

## Requirements

- bash
- curl
- python3

Core commands (`move`, `comment`, `view`, `approve`, `transitions`, `assign`,
`users`) use the Python standard library only.

The `jr resolve` and `jr merge` commands additionally need:

- [`gh`](https://cli.github.com/) — the GitHub CLI, authenticated for the repo's
  owner. If you use a multi-account `gh` wrapper that routes by repo owner, make
  sure the right account is selected (e.g. `GH_PROFILE=work`), or `gh pr view`
  will 404 on private org repos.

The `jr resolve` command also needs:

- [`mistune`](https://pypi.org/project/mistune/) — renders the PR description
  (Markdown) into Jira's ADF format. Install with `pip install mistune`. If it's
  missing, `jr resolve` exits with a hint rather than posting raw Markdown.
