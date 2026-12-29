# Creght CLI

The Creght CLI is a local bridge for Creght site code. It handles auth,
project creation and discovery, file pull/push with three-way merge and
conflict resolution, remote preview, publishing, site version snapshots and
rollback, platform data operations, and asset uploads.

The CLI does not render sites locally. Rendering, CMS, assets, realtime preview,
and publication are handled by the Creght backend and web app.

## Basics

Install and verify:

```bash
npm install -g creght-cli   # or: bun add -g creght-cli
creght version
```

Install it yourself when it is missing, and upgrade it with
`npm i -g creght-cli@latest` when a command fails against a newer backend.
Only `creght login` needs the user: it binds the machine to their Creght
account, so an agent cannot complete it.

Use the production endpoint by default. Omit `--web` unless the user explicitly
provides another Creght environment.

```text
API: https://creght.cn
Web: https://creght.cn
```

The CLI talks to one saved default API host, and keeps one token per host:

```bash
creght config get                              # print the saved default
creght config set api_host=https://creght.cn   # move the default; value must be an absolute URL
CREGHT_API_HOST=http://localhost:8433 creght project list   # override for this command only
```

`CREGHT_API_HOST` applies to the command it prefixes and nothing else,
including `creght login`, which saves a token for that host without repointing
the default. Use `creght config set` when the user wants every later command on
another environment, and the variable for a one-off. Because tokens are kept per
API host, switching between hosts already logged in to needs no new login.
`api_host` is the only settable key.

`creght -h` and `creght <command> -h` are the authoritative, always-current
command reference: exact flags, arguments, output formats, and examples. This
document only covers the workflow model and platform conventions the CLI help
cannot explain; when in doubt about a command's usage, run its `-h` instead of
relying on examples here.

## Discovering a Site From a Rendered URL

When the user provides a rendered page URL, such as
`https://www.creght.cn/docs/ai/ai-edit-content-guide`, discover the Creght site
before using CLI commands. Fetch the URL's origin with
`/.well-known/creght.json`:

```bash
curl -fsSL https://www.creght.cn/.well-known/creght.json
```

A successful response is JSON like:

```json
{
  "schema_version": 1,
  "type": "site",
  "site_id": "site-1",
  "project_id": "project-1",
  "provider": {
    "name": "Creght",
    "url": "https://creght.cn"
  },
  "canonical_host": "example.com"
}
```

Use the returned IDs as the CLI site identifier:

```bash
creght pull --site_id=<project_id>/<site_id> --dir=./mysite
creght content create --site_id=<project_id>/<site_id> --collection=<key> --data=./content.json
```

Discovery details:

- `site_id` comes from the site resolved from the request host.
- `project_id` comes from that site's project.
- `canonical_host` is the cleaned request host.
- Unknown domains return `404`; treat that as "not a Creght site" or ask for an
  editor URL / explicit IDs.
- Successful responses use `Content-Type: application/json; charset=utf-8` and
  may be cached for 300 seconds.

## Core Workflow

```bash
creght config get                      # which API host commands talk to
creght config set api_host=<url>       # move the default to another environment
creght login
creght logout
creght project list
creght project create --name="My Project"
creght tpl list                        # browse project templates; see "Site Templates"
creght tpl use <id> --name="My Project"   # create a project from a template
creght refs search --industry=<industry> --save=./refs   # visual references; see "UI References"
creght pull --site_id=<project_id>/<site_id> --dir=./mysite   # first pull
creght diff
creght push
creght resolve --list
creght url --site_id=<project_id>/<site_id>   # preview / live / editor addresses
creght publish --site_id=<project_id>/<site_id>   # production only; run only when asked
creght version create --note=<note>   # snapshot source; does not touch production
creght version list                   # versions, newest first; * marks the live one
creght version publish <version_no>   # production only; run only when asked
creght version cat <no> <path>        # a file as it was at that version
creght version diff <no> [<no>]       # compare two versions, or one against live
creght version rollback <no>          # put the live files back to that version
creght runtime     # what the site's runtime provides: packages (with ssr) and limits
```

Only the first pull needs `--site_id` (and usually `--dir`). After that,
`.creght/state.json` records the site reference; from the workspace root or
any child directory, `pull`, `diff`, `push`, `cat`, `resolve`, and the `version`
subcommands discover it by walking upward, so ongoing usage passes neither
`--site_id` nor `--dir`. Pass them explicitly only when targeting a different
workspace or site.

Single-file `<path>` arguments resolve from the current directory, git-style:
`Index.tsx` run from inside `pages/` means `/pages/Index.tsx`. Paths starting
with `/` are always workspace-root paths. When the discovered workspace root
differs from the current directory, commands print `workspace: <root>` first —
if that path looks unexpected, stop and check before pushing.

Paths matched by a workspace-root `.creghtignore` are excluded from `pull`,
`diff`, and `push` — see "Ignoring Local-Only Files".

`project list` lists available projects and sites. `project create` creates a
new project and prints the created project ID.

Project creation can copy from an existing project or template when the backend
allows it:

```bash
creght project create --name="My Project" --from_id=<project_id>
creght project create --name="My Project" --tpl_id=<template_id>
```

For discovering templates and the recommend-confirm-create flow, see
"Site Templates" below — `creght tpl use` is the same create-from-template but
also prints the new sites ready to pull.

`pull` downloads a local workspace whose paths mirror remote site paths
exactly:

```text
mysite/
  pages/          e.g. pages/Index.tsx <-> remote /pages/Index.tsx
  components/
  talizen.config.ts
  backend/func/  project Func files such as booking.ts
```

`page/` and `component/` are also supported. Keep existing roots; use plural
names for new workspaces.

Func key `booking` maps to `backend/func/booking.ts`; Func key
`profile/settings` maps to `backend/func/profile/settings.ts`.

`push` safely uploads local changes and exits.

`pull` merges remote files into the local workspace and records a local base
snapshot (`.creght/state.json` plus base file contents under `.creght/base/`).
It updates local files that have not been changed locally, keeps local-only
edits, and three-way merges files that changed on both sides: non-overlapping
edits merge automatically (reported as `merged`, the result stays local until
the next push), overlapping edits write git-style conflict markers
(`<<<<<<< local` / `=======` / `>>>>>>> remote`) into the file and `pull`
exits non-zero. `diff` and `push` compare three versions: the last base state,
current local files, and current remote files. This is the normal
collaboration workflow:

```bash
creght pull --site_id=<project_id>/<site_id> --dir=./mysite   # first pull only
cd ./mysite
# edit site files, e.g. pages/ and backend/func/
creght diff
creght pull      # merge any remote edits; resolve markers if reported
creght push
```

Default safety rules:

- Remote files/functions that were added or changed elsewhere are kept. If the
  local copy did not change from the base, `push` does not overwrite the remote
  update.
- Local deletions are skipped by default, so a stale local workspace does not
  delete remote files such as `messages/*.json`. Use `--delete` only when the
  deletion is intentional.
- If the same file/function changed locally and remotely, `diff`/`push` report
  a conflict. Run `creght pull` to three-way merge it (or `push
  --skip-conflicts` to push everything else and leave it for a later pull).
  Conflicts can be inspected and resolved per file — `cat`, `diff`, `pull`,
  and `push` accept a single `<path>`, and `diff --json` prints a
  machine-readable plan whose conflict entries carry `reason`,
  `auto_mergeable`, and `base_to_local_diff` / `base_to_remote_diff`; see each
  command's `-h`.
- When `pull` leaves conflict markers in a file, `push` refuses to upload it.
  Run `creght resolve --list` to find marker files and `creght resolve <path>
  --ours|--theirs` (or edit the markers by hand) before pushing.
- Use `--force` only for intentional overwrite behavior. Before overwriting,
  the CLI backs up the losing side (local files on `pull`, diverged remote
  copies on `push --force`) under `.creght/backup/<timestamp>-*/`.

`push` is still a local-to-remote upload flow; it does not merge Web editor
changes into local files. If remote changes should become local files, run
`pull`; use `pull --force` only when overwriting local edits is intentional.

Use `preview` when verification depends on platform rendering: `push`, then
reload the preview URL, which already serves the pushed code — see "Preview And
Publish". Do not start a generic local renderer unless the project explicitly
provides one.

Operational gotchas:

- If `pull` fails with an API-route error (for example
  `GET /api/p/project/<id>/func_list: route not found`), the installed CLI is
  likely stale relative to the backend. Run `npm i -g creght-cli@latest` and
  retry before debugging anything else.
- `push` requires a pulled workspace: without a discoverable
  `.creght/state.json` it refuses to treat an arbitrary directory as a
  workspace (this guards against uploading an unrelated repo). Run the first
  `pull` before pushing; afterwards `push` works from the root or any child
  directory.

## Site Templates

The platform ships whole-project templates: a complete starter project with
pages, components, and CMS content. When the user wants a new site and asks
which template fits ("哪个模板适合做开源软件的官网"), recommend from the real
list — never invent template names or ids:

```bash
creght tpl list                       # id, name, description, categories, preview URL
creght tpl list --category_id=<id>    # filter; ids from creght tpl categories
creght tpl list --recommend           # the platform's featured templates
creght tpl categories                 # two-level category tree
creght tpl get <id>                   # one template: its sites, CMS collections, preview URL
```

Every `tpl` command accepts `--json`. Judge fit by name, description, and
category, and hand the user each candidate's `preview:` URL so they can open
the rendered template. Fetching a preview URL is also how to inspect a
template's actual look and content beyond its description.

Creating a project from a template copies the template's sites and CMS content
into a fresh project the user owns; it never touches existing projects. Still,
create only the template the user has confirmed — picking one on their behalf
strands a wrong-template project they cannot delete via the CLI:

```bash
creght tpl use <id> --name="<project name>"
```

## UI References

A curated library of well-designed real sites, EDMs, A+ modules and KVs, tagged
by industry, site type and page type. Search it before writing the theme or the
first page of a new site, a new homepage or a visual redesign, unless the user
already gave reference images or sites to imitate. No login needed:

```bash
creght refs vocab                     # valid --industry / --site_type / --page_type values
creght refs search --industry="家居 / 家具 / 生活方式" --site_type=商城 --save=./refs
creght refs search --industry="家居 / 家具 / 生活方式" --page_type="EDM 邮件" --limit=4 --save=./refs
```

- Values must match `creght refs vocab` exactly. Give `--page_type` only when
  designing one specific page or asset; omit it to get whole-site references.
- `--save` downloads each image (1200px wide) as `<dir>/<id>.jpg` so you can
  open it. Keep that directory outside the site workspace, or `push` uploads it.
- Results are shuffled and spread across styles. Open the 2-3 closest to the
  user's own words and take palette, layout rhythm, hero treatment and type
  mood from them; never copy their text, logos or photos.
- `dropped:` in the output means nothing matched exactly and those conditions
  were relaxed; weigh such results accordingly.

`tpl use` prints the new project's sites as `project_id/site_id` plus the
`creght pull` command to run next — continue with the core workflow: pull,
adapt pages and content to the user's requirements, push, and hand back the
preview URL. An `unknown command "tpl"` error means an old CLI; upgrade with
`npm i -g creght-cli@latest`.

## Ignoring Local-Only Files

Every file in the workspace is a site file. `push` uploads whatever it walks, so
notes, specs, screenshots, scratch scripts, research output, and downloaded
reference material dropped inside the workspace become part of the site. Keep
such files outside the workspace, or list them in `.creghtignore`.

A `.creghtignore` at the **workspace root** (nested ones are not read) excludes
paths from `pull`, `diff`, and `push`:

```gitignore
# local-only working files
notes/
SPEC.md
*.local.ts
/scratch/

# keep one file inside an otherwise ignored directory
generated/*
!generated/keep.ts
```

Syntax follows gitignore conventions: blank lines, `#` comments, `!` negation,
leading `/` for root-anchored patterns, trailing `/` for directories, and `*`,
`?`, `**` wildcards. A pattern with no `/` matches at any depth; a matched
directory also excludes everything under it. The last matching rule wins, so `!`
can re-include a file under an ignored directory.

Semantics:

- Ignored local files are never uploaded. Ignored remote files are never written
  locally and never recorded in `.creght/state.json`.
- Ignored remote files stay untouched, including under `push --delete` and
  `push --force`; `pull --force` will not overwrite an ignored local file.
- `.creghtignore` itself is always local and is never synced.
- Ignoring `/AGENTS.md` stops `pull` from generating it.
- Dot-prefixed paths (`.creght/`, `.git/`, `.env`) plus `node_modules/`,
  `bower_components/`, `vendor/`, `dist/`, `build/`, and `coverage/` are already
  skipped and need no rule.
- Ignoring a path only stops syncing it. A remote copy that already exists stays
  on the site; to remove it, delete it remotely first (`push --delete` while the
  path is still unignored, or delete it in the editor), then add the rule.

Write `.creghtignore` before the first push when local-only files already exist,
and check `creght diff` — its create list must contain site files only.

## Preview And Publish

A site has two domains, updated by different triggers:

| Domain | Updates on | Audience |
| --- | --- | --- |
| Preview | every `push` and every editor edit, immediately | you, while working |
| Production (incl. custom domains) | `publish` or `version publish` only | the public |

**`push` is enough to see the change.** The preview domain serves the pushed
code the moment `push` exits — no build queue, no propagation delay, no publish
step in between. Reload the preview URL and the new version is there (the first
load after a push can take a few seconds to compile, then it is instant). So a
preview that still shows the old output is a bug in the code or an unpushed
file, never lag — re-open it with `?dev` and read `references/error-handling.md`
instead of waiting or re-pushing.

`creght url` prints every address the site answers on — the preview host, each
published domain with the version it serves, and the editor — and opens
nothing, so it is safe to run at any point. Pass `--open` to also open the
preview in a browser (only when the user asked for a browser), or `--json` to
parse the addresses. `creght preview` is an alias of it. Inside a pulled
workspace `--site_id` is optional.

**Do not run `creght publish` or `creght version publish` unless the user
explicitly asks to go live.** Push-and-verify is the default loop; publishing is
a separate decision that changes what the public sees. Finishing a task, passing
verification, or "the site looks done" are not requests to publish. When work is
complete but unpublished, report the preview URL and say production is
unchanged.

When the user does ask, `publish` requires an explicit site ID:

```bash
creght publish --site_id=<project_id>/<site_id>
creght publish --site_id=<project_id>/<site_id> --note=<note>
```

`publish` snapshots the current remote source into a new version and makes it
live in one step, then reports which version that is:

```text
Published <project_id>/<site_id>
version 14 (id 458) is live on example.creght.cn
```

Run `creght publish --help` if you need to confirm current publish flags.

## Reading history and rolling back

The live files carry no history of their own, so these are the only way to see
what the site used to look like. `version list` gives numbers and notes; these
give content.

```bash
creght version cat 190 page/Price.tsx    # print a past file to stdout
creght version diff 190                  # what changed since v190
creght version diff 190 195              # between two versions
```

### Taking one file back

`version rollback` restores the whole site. For a single file, read it out of the
version and push it like any other edit — four steps, from inside a pulled
workspace:

```bash
creght version cat 190 page/Price.tsx > page/Price.tsx
creght diff          # confirm only that file changed
creght push
creght version diff 190   # optional: check what still differs
```

The redirect writes the local file; nothing reaches the site until `push`. Run it
from a workspace (`creght pull` first) — `version cat` alone only prints.

`version rollback` restores the whole site source to a version: files whose
content changed are reverted, files added since are deleted, files deleted since
are restored. It is the counterpart to `version publish` — publishing rolls
**production** back but leaves the editable files at the newest state, while
rollback does the opposite. Use both to undo a bad edit completely.

```bash
creght version rollback 190 --dry_run   # always look first
creght version rollback 190
```

Rollback lands on the preview domain immediately, like `push`, and **does not
touch production**. It is not destructive to history: the rollback is an ordinary
write on top of the current state, so every version in between still exists.
Record the result with `version create`, and ship it with `version publish`.

Platform-generated files (`/types/cms.d.ts`, `/types/form.d.ts`) are skipped by
all three: the server synthesizes them for the live listing only, so they belong
to no version.

## Site Versions

A site version is an immutable snapshot of the site's source files — the
platform equivalent of a git commit. Snapshots cover source only: CMS content
and platform state under `/platform/**` (CMS/form/table/auth definitions) are
live, so publishing an older version does not roll those back.

Inside a pulled workspace `--site_id` is optional; the version subcommands
discover `.creght/state.json` like `pull`/`push` do.

Snapshot the current source without going live:

```bash
creght version create --note="Add pricing page"
```

A version records the **remote** files, so unpushed local edits would be missing
from it. `create` therefore compares the workspace against the site first and
refuses while anything is unpushed, listing what to push. Run `creght push`
first; `--allow-dirty` snapshots the remote site as it is. The platform rejects
a snapshot identical to the newest version, so repeated `create` calls never
pile up duplicates.

List versions, newest first:

```bash
creght version list            # * marks the version production serves
creght version list --json     # raw state: versions, pinned domains, pending file changes
```

`VERSION` is the per-site number; `ID` is the platform-wide version id. The
footer names the hostnames serving the live version, any domain pinned to a
different version, and whether the site has changed since the newest version.

Roll production forward or back to an existing version — **only when asked**:

```bash
creght version publish 12
creght version publish 12 --note="Roll back nav change"
creght version publish id:456   # select by version id, for versions older than the list window
```

This changes only what production serves. Publishing the version already live is
a no-op that refreshes its caches.

It does **not** restore source anywhere: the editable site workspace and local
files are untouched, and `creght pull` afterwards still fetches the current
editable workspace, not the published version's files. So after rolling
production back to an older version, the workspace still holds the newer source
and the next `publish` would ship it again. The CLI has no command to restore an
old version's source — to actually revert the code, edit locally and push.

Bare `creght version` still prints the installed CLI version.

## Platform Data And Backend

For CMS, content, forms, project JSON tables, Func backend code, and generated
types, prefer CLI commands in general-purpose agent environments. Do not assume
Creght-system-only tools such as `create_collection`, `create_form`,
`create_table`, `create_func`, or internal patch helpers exist.

Common entry points:

```bash
creght cms collections --site_id=<project_id>/<site_id>
creght content list --site_id=<project_id>/<site_id> --collection=<key>
creght content get --site_id=<project_id>/<site_id> --collection=<key> --id=<content_id> --out=./content.json
creght content create --site_id=<project_id>/<site_id> --collection=<key> --data=./content.json
creght content update --site_id=<project_id>/<site_id> --collection=<key> --id=<content_id> --data=./content.json [--sort=<n>]
creght form list --site_id=<project_id>/<site_id>
creght table list --site_id=<project_id>/<site_id>
creght table record get --site_id=<project_id>/<site_id> --table=<key> --id=<record_id> --out=./record.json
creght table record create --site_id=<project_id>/<site_id> --table=<key> --data=./record.json
creght func run --site_id=<project_id>/<site_id> --key=<key.method> --input=./input.json
creght func logs --site_id=<project_id>/<site_id> [--key=<func>] [--only_error] [--console]
```

Use file-based JSON input for schemas, content, and form payloads when a command
accepts it. After creating or changing collections/forms, pull or refresh
generated files such as `/types/cms.d.ts` and `/types/form.d.ts` before writing
code that imports those types.

Detail commands print JSON to stdout by default. Use `--out=./file.json` when
the agent should save a CMS item or table record detail to disk before editing
or comparing it.

For backend features:

- Use `creght table` to manage project JSON tables used by Func `ctx.db.*`.
- Use `creght table record` for seed data or user-requested operational data.
- Use `backend/func/**/*.ts` files to create, update, rename, and delete Func
  code. `creght push` diffs these files and applies Func CRUD through the
  backend.
- Func keys are extensionless paths such as `booking` or `profile/settings`,
  derived from file paths under `backend/func/`.
- Invoke methods with `key.method`, for example `booking.create`.
- Use `creght func run` only to self-test a Func method with sample input.
- Use `creght func logs` to see real runs (live site and editor preview):
  status, duration, error, and with `--console` what the code logged. Start
  here when a user reports a backend error; `--before=<time>` pages back.
- The CLI intentionally does not expose `creght func list/get/create/update/delete`.
  Func CRUD must go through `backend/func` files plus `creght push`.
- Use `talizen/auth` for auth UI. React components should use `useAuth()` for
  login/register/logout/current-user state; do not implement passwords,
  sessions, or OAuth callbacks in Func.

Read `references/auth.md` before building auth flows. Read
`references/func.md` before using `creght table`, editing `backend/func`, or
calling `talizen/func`.

`creght content create/update --data` requires a specific payload format and
`content update` treats "no field changed" as a non-zero error — see
`creght content -h` for the format and semantics before building payloads.

To reorder CMS entries, set `sort` (bigger shows first) with
`creght content update --sort=<n>` or inside the `--data` file — never by
deleting and recreating entries, which changes ids irreversibly. `content update`
is a partial update, so `--data` is optional: `--slug`/`--sort` alone rename or
reorder without re-submitting the body (`create` still requires `--data`). The
flag wins over the file only when passed; passing neither omits `sort` so
`create` appends last and `update` keeps the current value. A zero sort is
asymmetric — only `update --sort=0` stores a real 0, `create --sort=0` appends
last, and `table record` cannot store 0 at all. See `references/cms.md` for the
ordering model.

Rich-text body fields (such as an article `body`) must be **HTML, not
Markdown** — they render via `dangerouslySetInnerHTML`. Writing Markdown into
them produces broken, literal-text output. See `references/cms.md` for the
exact HTML conventions, and match an existing entry's `body` when unsure.

## Custom Domains

`creght domain` binds custom domains to a site, as Settings → Domains does.
Inside a pulled workspace `--site_id` is optional.

```bash
creght domain list                      # system domain + custom domains: primary, DNS, HTTPS expiry
creght domain add www.example.com       # bind; prints the CNAME record to add
creght domain status www.example.com    # re-checks DNS now; record, diagnosis, certificate, next step
creght domain ssl www.example.com       # request / renew the Let's Encrypt certificate
creght domain primary www.example.com   # others (and the system domain) redirect to it; --unset to undo
creght domain remove old.example.com --yes
```

Binding takes three steps: `add`, then the user adds a CNAME record at their
DNS provider pointing the domain at the site's system domain (`add` and
`status` print the exact record), then DNS verification and a certificate.
`add` does all three at once when DNS already points at the site; otherwise
run `status` once the record has spread (minutes, sometimes longer), then
`ssl` if `status` says so.

- A root domain (`example.com`) cannot hold a CNAME at most DNS providers: use
  the provider's ALIAS / ANAME / CNAME flattening, or bind `www.`.
- Custom domains serve the **published** version, so they show nothing new
  until `creght publish`.
- `list` shows "plan has no custom domains" when the project's plan does not
  include them: the domain then shows a notice instead of the site; the fix is
  a plan upgrade in the editor, not DNS.
- A manual `ssl` is refused while the certificate has more than ~20 days left
  (the platform renews automatically) and allowed once per 2 minutes.
- Mainland China server nodes need ICP filing before the domain resolves; see
  `references/console-operations.md`.
- `remove` takes the site off the domain immediately; it asks for
  confirmation, and needs `--yes` when not run in a terminal. Confirm with the
  user before removing a domain that serves a live site.

## Environment Variables

`creght env` manages the environment variables Func reads as
`process.env.NAME`. They belong to the **project** (every site in it shares
them); inside a pulled workspace `--site_id` is optional.

```bash
creght env list                          # secrets show ******; variables show their value
creght env set OPENAI_API_KEY            # prompts for the value, input hidden
creght env set OPENAI_API_KEY < key.txt  # or piped: printf %s "$KEY" | creght env set OPENAI_API_KEY
creght env set SITE_NAME --type=variable --body="My site"
creght env set -f .env                   # every NAME=VALUE line of a dotenv file
creght env unset OLD_KEY
```

- Two types: `secret` (default for new names; the value is write-only and
  can never be read back) and `variable` (readable, shown by `list`).
- The value is never accepted as `NAME=VALUE`, so it stays out of shell
  history. It comes from `--body`, stdin, or a hidden prompt.
- Setting an existing name changes only its value (plus `--type` / `--desc`
  when given); type and description are kept otherwise.
- Secrets come from the user. Do not invent values or paste a key the user
  sent into a command line; ask them to run `creght env set NAME` themselves,
  then confirm with `creght env list`.

## Redirects, Analytics, Site Users And Names

```bash
creght redirect list
creght redirect add /old-page /new-page            # 301 by default; --type=302
creght redirect add /blog/* /news/*
creght redirect remove /old-page
creght stats                       # last 7 days: PV/UV/IP per day, top pages, referrers, countries
creght stats --from=2026-11-01 --to=2026-11-30
creght stats visits | events | project
creght auth users list [--search=<text>]
creght auth users get <user_id|email>
creght auth users unlock <user>
creght auth users reset-password <user> [--password-stdin]
creght project rename "New name"
creght site rename "New name"
```

- Redirects apply to the live site right away, with no push or publish, and
  are not part of version snapshots. `<from>` starts with `/`; one trailing
  `/*` wildcard is allowed. Add 301s when renaming pages or moving domains so
  old links and search rankings follow.
- `stats` counts the published site only (preview visits are not counted).
  The plan limits how far back data goes and the backend silently cuts the
  window, so a 30-day request may show only recent days.
- `auth users` are the site's own signed-in users (from `talizen/auth`), not
  project members. They are real people's data: show only what the task needs.
  `reset-password` without a password generates one and prints it once; never
  reset or unlock without the user asking.
- Rename changes the display name in the editor and lists, not the URL or
  domains.

## Asset Upload

Use `creght upload` (see its `-h`) when site code needs an existing local file
to become a Creght-hosted asset (downloaded stock images, generated favicons,
mockups). For assets created inside a Func at runtime, use
`ctx.assets.upload({ filename, mimeType, base64 })` from the Func instead;
persist the returned CDN URL in JSON tables, never base64 payloads.

For files that must not be public, add `--private`: it prints a file id instead
of a URL. See `references/private-files.md`.

### Temporary files

Uploads stay in storage, and count towards the plan, until someone deletes them.
When a file is needed once (a generated export to download, an input handed to
an AI service, an intermediate render), give it a lifetime at upload:

| Where | How |
| --- | --- |
| CLI | `creght upload ... --delete-after=10m` (`30s`, `5m`, `24h`, `7d`), also with `--private` |
| Func | `deleteAfter: 600` (seconds) in `ctx.assets.upload` and `ctx.files.upload`; next to `upload: true` in `ctx.ai.openai.image` and `ctx.tts.azure.speak` |
| Browser | `uploadAsset(file, { deleteAfter: 600 })` from `talizen/assets` |
| MCP | `delete_after: 600` in `asset_upload`, `asset_pre_upload`, `private_file_pre_upload` |

- 30 seconds to 30 days, counted from the end of the upload. It is set once, at
  upload; to keep a file after all, upload it again without a lifetime.
- The file is deleted for good about half a minute after the time is up. A
  public URL that was opened before may keep working from CDN or browser cache,
  so this frees storage but is no way to hide content. For that use `--private`:
  its links stop working on time.
- Never use it for anything a page, CMS entry or table record keeps pointing to:
  the link breaks. When a record stores such a URL, store its expiry too.
- Copying a site does not copy temporary files.
- An error saying the deployment does not support it means nothing was uploaded.
  Tell the user; do not retry without the option unless they agree to keep the file.
