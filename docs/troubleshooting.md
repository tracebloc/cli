# Troubleshooting

## `tracebloc: command not found` after install

The installer downloads a single binary and drops it in a `bin` directory. If
that directory isn't on your shell's `PATH`, the `tracebloc` command won't be
found even though the binary is installed.

### Why it happens

`install.sh` installs to `/usr/local/bin` when that's writable. The usual
unprivileged one-liner (`curl … | sh`) **can't** write there, so it falls back
to **`$HOME/.local/bin`** — which isn't on `PATH` in many setups.

The installer adds `$HOME/.local/bin` to the rc file your shell actually reads
(`~/.bashrc`, `~/.zshrc`, `~/.bash_profile` on macOS, `~/.config/fish/config.fish`,
or `~/.profile`), but a shell that's **already running** won't see the change —
you need a new shell, or to re-load the rc file.

On Linux desktops there's an extra trap: the stock `~/.profile` only adds
`~/.local/bin` to `PATH` **at login**, and only if the directory already existed
at login time. The installer creates it mid-session, and a new terminal window
is an interactive *non-login* shell that reads `~/.bashrc` (not `~/.profile`) —
so "open a new terminal" alone never triggers the `~/.profile` logic. That's why
the installer writes to `~/.bashrc` directly.

### Fix it

**1. Confirm it's only a PATH problem** — run the binary by its full path:

```sh
~/.local/bin/tracebloc version   # or: /usr/local/bin/tracebloc version
```

If that prints a version, the install is fine and this is purely `PATH`.

**2. Pick up the PATH entry the installer added** — open a **new** terminal, or
re-load your rc file in the current one:

```sh
. ~/.bashrc        # bash on Linux
. ~/.zshrc         # zsh (macOS default)
. ~/.bash_profile  # bash on macOS
```

Then:

```sh
tracebloc version
```

**3. If it's still not found**, check which shell you're in and that the entry
landed in the matching rc file:

```sh
echo "$SHELL"
grep -n '.local/bin' ~/.bashrc ~/.zshrc ~/.bash_profile ~/.profile 2>/dev/null
```

If the line is in the wrong file (e.g. `~/.bashrc` while you actually run zsh, or
`~/.bashrc` on macOS where Terminal opens a login shell that reads
`~/.bash_profile`), add it to the right one:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc   # adjust file to your shell
. ~/.zshrc
```

### Cleanest alternative: install where PATH already points

`/usr/local/bin` is on `PATH` for both login and non-login shells out of the box
on Linux and macOS. Installing there sidesteps the whole rc/login-shell question:

```sh
# Move the binary you already have:
sudo mv ~/.local/bin/tracebloc /usr/local/bin/

# …or re-run the installer with write access to /usr/local/bin:
curl -fsSL https://github.com/tracebloc/cli/releases/latest/download/install.sh | sudo sh
```

### Windows (PowerShell)

`install.ps1` installs to `%LOCALAPPDATA%\Programs\tracebloc` and adds it to your
**user** `PATH` automatically. The current PowerShell session won't refresh —
**open a new PowerShell window**, then:

```powershell
tracebloc version
```

If it's still missing, confirm the entry and check nothing at Process/Machine
scope overrides it:

```powershell
[Environment]::GetEnvironmentVariable('Path','User') -split ';' | Select-String tracebloc
```

If `tracebloc version` prints an older version than the one you just installed,
an older `tracebloc.exe` comes first on `PATH`: Windows searches the **machine**
`PATH` before your user `PATH`, and an older machine-wide setup put one in
`C:\Program Files\tracebloc\bin`. The installer removes it when it can, and
otherwise names it at the end of its output. Find which file runs, then remove
the older one from an administrator PowerShell (**Run as administrator**):

```powershell
Get-Command tracebloc -All | Select-Object Source
Remove-Item -LiteralPath 'C:\Program Files\tracebloc\bin\tracebloc.exe'
Remove-Item -LiteralPath 'C:\Program Files\tracebloc\bin\tb.cmd', 'C:\Program Files\tracebloc\bin\tb.exe' -ErrorAction SilentlyContinue
```

## Server / SSH sessions

Each SSH login is a *login* shell, so it reads `~/.profile` (or `~/.bash_profile`
/ `~/.bash_login` if one exists — bash reads only the **first** that's present).
If you have a `~/.bash_profile` that doesn't source `~/.profile` or `~/.bashrc`,
the PATH entry may be skipped. Either add the `export PATH=…` line to the file
your login shell actually reads, or use the `/usr/local/bin` approach above.

## Exit codes

Every command exits `0` on success. Non-zero codes are a scripting contract —
they're stable, and each command's `--help` documents the subset it can
produce (`tracebloc data ingest --help` has the fullest list). This is the
cross-command view; the names in the last column are the constants in
`internal/cli/exitcodes.go`, so grepping a name finds every site that
produces that code.

| Code | Meaning | Produced by | Constant |
|------|---------|-------------|----------|
| `0` | Success — includes `--dry-run` completing, any prompt you declined or cancelled with Ctrl-C (nothing was started, and the CLI prints a `Cancelled — …` line saying so), and `doctor` passing with warnings only | all commands | `exitOK` |
| `1` | Generic failure with no more specific bucket (also any error without an explicit code) | `login`, `client …`, `delete`, `open`, mistyped commands | `exitFailure` |
| `2` | Your input didn't validate: schema validation failed (spec synthesized from flags, or your YAML), an unsupported/unknown `--task`, a task-scoped flag applied to the wrong task, an invalid dataset name, a resource size that doesn't fit the machine, or a day for `outbound` that isn't YYYY-MM-DD | `data ingest`, `data validate`, `data delete`, `resources set`, `outbound` | `exitBadInput` |
| `2` | One or more checks failed — for `client status --seal`: the environment is unsealed (a conformance check failed), or unknown (the chart ships no conformance checks, so the seal couldn't be verified) | `doctor`, `client status --seal` | `exitChecksFailed` |
| `3` | Local environment problem: kubeconfig couldn't be loaded, the dataset path is missing or unreadable, the local layout is wrong, the dataset's own files fail the local checks (an empty file, a single class where the task needs two, a repeated column name, or a missing label column), a YAML file didn't parse, a prompt was needed but the run is non-interactive (`--no-input` / `--output-json` / no TTY), or `delete` / `doctor` / `upgrade` found this machine on the older setup, which they don't remove, check or update (the message names `tracebloc delete --older-setup`, which moves the machine off it, and nothing was changed) | `data ingest`, `data validate`, `data list`, `data delete`, `delete`, `doctor`, `upgrade`, `resources`, `resources set`, `client status --seal`, `open`, `outbound` | `exitLocalEnv` |
| `4` | Cluster reachable but no tracebloc client found in the namespace — or its shared storage / dataset list is missing, so the target can't be confirmed | `data ingest`, `data list`, `data delete`, `cluster info`, `resources`, `resources set`, `client status --seal`, `open`, `outbound` | `exitNoWorkspace` |
| `4` | The secure environment has no outbound gate yet, so it keeps no outbound record: it was installed before the gate. `tracebloc upgrade` updates it | `outbound` | `exitNoOutboundGate` |
| `4` | The secure environment's data ingestor is too old for the task: it says it can't run the layout the CLI generates (for example object detection without a labels CSV, which needs ingestor v0.8.17 or newer). Checked before any data is copied. The ingestor updates with the secure environment's hourly auto-upgrade (or an administrator upgrading the client); `tracebloc upgrade` updates only the CLI. With `--image-digest`, pin a newer ingestor image or drop the flag. A keypoint dataset with one class needs v0.13.53 or newer: upgrade the secure environment, or use at least two classes | `data ingest` | `exitIngestorTooOld` |
| `4` | The labels of the secure environment's data ingestor couldn't be read from the image registry, so the CLI can't tell whether it supports the task. Nothing was copied. Try again, and check this machine's connection to the image registry. With `--image-digest`, drop the flag to use the ingestor your secure environment runs. A keypoint dataset with one class also stops here when the ingestor's version can't be told (it runs by a moving tag, or from a private registry): upgrade the secure environment to a pinned ingestor v0.13.53 or newer, or use at least two classes | `data ingest` | `exitIngestorUnreadable` |
| `5` | Auth: the ingestor SA token couldn't be obtained, or jobs-manager rejected it (401/403); for `open`, tracebloc refused this machine's client credential | `data ingest`, `cluster info`, `open` | `exitAuth` |
| `5` | No dataset by that name on this client (nothing to delete) | `data delete` | `exitNoSuchDataset` |
| `6` | Destination table already exists — re-run with `--overwrite` to replace it, or pick a different `--name` | `data ingest` | `exitTableExists` |
| `7` | Pre-flight succeeded but staging the files failed (Pod creation, image pull, exec stream, or remote tar error) | `data ingest` | `exitStagingFailed` |
| `7` | Removing an existing table + its files failed partway (see the error for the recovery command) | `data delete`, `data ingest --overwrite` | `exitTeardownFailed` |
| `7` | The cluster couldn't be queried for its datasets | `data list` | `exitQueryFailed` |
| `7` | The outbound record couldn't be read: the outbound gate's record port didn't answer (its pod isn't running, or your kubeconfig may not port-forward to pods in the namespace), or the record holds a line this CLI can't read (update the CLI with `tracebloc upgrade`) | `outbound` | `exitRecordUnreadable` |
| `8` | jobs-manager rejected the submitted run (a non-auth 4xx/5xx), or the port-forward to it couldn't be set up | `data ingest` | `exitSubmitFailed` |
| `9` | The ingestion Job exited non-zero, completed with row-level failures the summary panel reports, or the cluster refused to say how it did | `data ingest` | `exitIngestFailed` |
| `10` | The offboard ran to the end but left something behind — the server-side revoke didn't complete, or a teardown step (Helm release, local cluster, local data, the macOS autostart agent, the macOS container node or Apple's container runtime, the Windows logon task or WSL distro, the CLI itself) is still there. The closing summary names which; finish those steps by hand | `delete` | `exitOffboardIncomplete` |
| `11` | The CLI stopped following an ingest on its own: the run hadn't started within 5 minutes, was still running after an hour (longer for a large dataset), or your secure environment stopped saying how it goes. It carries on in your secure environment; `tracebloc data list` shows it as Waiting, Running or Failed. `--detach`, or Ctrl-C while the CLI follows the run, exits `0` | `data ingest` | `exitAutoDetached` |
| `130` | You hit Ctrl-C while something was already running — the login wait, `client status --wait`, the seal check, or an installer re-run (128+SIGINT). Ctrl-C at a *question* is `0` instead: nothing had started | `login`, `client status --wait`, `client status --seal`, `upgrade`, `prepare-host` | `exitInterrupted` |

## Usage reporting

The CLI records how its commands end so we can see failures like the ones on
this page without waiting for someone to report them. It keeps two kinds of
record: one for each command, and a second one for each guided
`tracebloc data ingest`. `--help` and `--version` record nothing. The tables
below name every field a record can have, as it is sent. There is no free-text
field, and a field with no value is left out.

### On every record

The values are those of the CLI's own two kinds of record. The
[installer's record](#the-installers-record) has the same fields, filled in by
the installer.

| Field | Example | What it is |
|---|---|---|
| `event.name` | `cli.command.failed` | what the record is about: one of the names in the two sections below |
| `service.name` | `cli` | always `cli` |
| `tracebloc.component` | `cli` | always `cli` |
| `service.version` | `0.10.9` | the release you're running |
| `service.instance.id` | `9f2c41d07ab35e68` | a random id, made fresh for each record |
| `deployment.environment` | `prod` | which tracebloc platform the CLI talks to |
| `os.type` | `darwin` | the operating system, compiled into the binary |
| `host.arch` | `arm64` | the processor architecture, compiled into the binary |

### One record for each command

Its name is `cli.command.succeeded`, `cli.command.failed` or
`cli.command.cancelled` (you pressed Ctrl-C while something was running).

| Field | Example | What it is |
|---|---|---|
| `tracebloc.cli.command` | `data ingest` | the command you ran, looked up in the CLI's own command list. A value that isn't one of those commands is reported as `unregistered` |
| `tracebloc.cli.exit_code` | `4` | the exit code, from the table above |
| `tracebloc.cli.duration_ms` | `1520` | how long the command took, in milliseconds |
| `error.type` | `no_secure_environment` | only when the command failed: the kind of failure, derived from the exit code and nothing else |
| `tracebloc.cli.error_kind` | `not_signed_in` | only on some failures: `not_signed_in`, `bad_env` (your saved login is for a platform this CLI doesn't know), `api_error` (tracebloc answered with an error or couldn't be reached) or `other` |

### A second record for each guided ingest

When `tracebloc data ingest` guides you through its questions, the CLI also
records where people get stuck. The name is `cli.ingest_run.succeeded`,
`cli.ingest_run.failed` or `cli.ingest_run.cancelled`.

| Field | Example | What it is |
|---|---|---|
| `tracebloc.ingest.finding_ids` | `columns.too-long,other` | which of the CLI's checks found something in your files, by the check's own name and never by what it found. Only the names the CLI's checks are built with are sent as they are, such as `columns.too-long` or `floor.label_present`. Any other name is sent as `other`, as are the last names when the list grows too long |
| `tracebloc.ingest.questions` | `5` | how many questions the CLI asked you, not what you answered |
| `tracebloc.ingest.checks` | `2` | how many times the CLI checked your files |
| `tracebloc.ingest.fix_loops` | `1` | how many times the CLI read your files again after the first time, for example after a fix |
| `tracebloc.ingest.changes` | `0` | how many times you chose to change something at the summary |
| `tracebloc.ingest.ended_at` | `summary` | the step the run ended on: `path`, `detect`, `ask`, `leave`, `check`, `connect`, `summary`, `pair`, `run` or `next` |
| `error.type` | `check` | only when the run failed: the step that failed, or `flow` when it failed between two steps |

### The installer's record

The installer writes a record of its own for each install run, and the CLI
sends it for the installer, unchanged. Its name is `install.run.succeeded`,
`install.run.failed` or `install.run.cancelled`. It has the fields every record
has, with `installer` as `service.name` and `install` as `tracebloc.component`,
and these:

| Field | Example | What it is |
|---|---|---|
| `tracebloc.install.phase` | `cluster` | the phase the install ended in: `bootstrap`, `preflight`, `prerequisites`, `cluster`, `register`, `helm`, `connect` or `unknown` |
| `tracebloc.install.exit_code` | `1` | the installer's exit code |
| `tracebloc.install.duration_ms` | `184000` | how long the install took, in milliseconds |
| `tracebloc.install.phase_<phase>_ms` | `62000` | how long each phase took, in milliseconds: one field for each phase that ran |
| `tracebloc.install.client_state` | `connected` | how your secure environment came up: `connected`, `starting`, `bad_creds`, `image_pull`, `image_pull_ca` or `crash` |
| `tracebloc.install.cli_on_path` | `1` | whether a new terminal finds `tracebloc`: `1` for yes, `0` for no |
| `error.type` | `cluster_create_failed` | only when the install failed: the kind of failure, from a fixed list |
| `tracebloc.install.source` | `cluster.sh` | only when the install failed: the installer's own script it stopped in, without its folder |
| `tracebloc.install.source_line` | `412` | only when the install failed: the line in that script |

### What is never in a record

Your arguments, any file or directory path, any dataset or file contents, any
dataset, file or column name, your username, your hostname, your kubeconfig,
your tokens. Nothing in a record links it to another record or to you. The CLI
sends the records with your sign-in, as it does its other requests to tracebloc.

### Sent only if you said yes

These records leave your machine only when your tracebloc account answered yes
to the usage-reporting question. With no, or no answer yet, nothing is sent, and
the records waiting on your machine are deleted. The CLI reads your answer from
your account at most once an hour, so a changed answer applies within the hour.
`tracebloc auth status --plain` prints it as `usage_reporting=yes`, `no` or
`unanswered`.

Turn it off on this machine, whatever your answer, with either of:

```bash
export TRACEBLOC_SKIP_TELEMETRY=1
export DO_NOT_TRACK=1
```

The older spelling still works:

```bash
export TRACEBLOC_NO_TELEMETRY=1
```

If you already have that one set, nothing changes for you: the tracebloc
spellings are read as a set rather than one falling back to the other, so an
opt-out you have already made cannot lapse because of the rename.

## Update-check nudge

After each command, the CLI checks — at most once a day — whether a newer
release exists and, only then, prints one dim line pointing at `tracebloc
upgrade`. It's silent on a dev build, off a terminal, or in CI, and it never
touches the installed binary itself.

Turn it off with:

```bash
export TRACEBLOC_SKIP_UPDATE_CHECK=1
```

The older `TRACEBLOC_NO_UPDATE_CHECK` is no longer read: set the name above instead.

## Still stuck?

Open an issue at [github.com/tracebloc/cli/issues](https://github.com/tracebloc/cli/issues)
with your OS, shell (`echo "$SHELL"`), and the output of `ls -l ~/.local/bin/tracebloc`.
