# Configuration specification

This document describes how frd builds the effective configuration from
several sources. Rules are numbered `CFG-xx`. Tests and the formal model refer
to these numbers.

Status: design. Items marked **open** are not decided yet.

## Goals

1. Safe by default: an empty configuration produces a strict sandbox.
2. A repository cannot weaken the sandbox it is opened in.
3. Only the user, for one specific project or one specific run, can loosen it.
4. Every effective value has a known source.
5. Any error while loading configuration aborts the run.

## Settings

**CFG-01.** Every enum is ordered from the loosest to the strictest value. The
merge rules compare values by this order. In code, variants are declared in
this order and derive `PartialOrd` and `Ord`.

| Key    | Values (loose → strict)           | Default    |
|--------|-----------------------------------|------------|
| `work` | `dir` → `tmp`                     | `dir`      |
| `view` | `all-rw` → `all-ro` → `list`      | `all-rw`   |
| `net`  | `full` → `allow` → `none`         | `allow`    |
| `git`  | `rw` → `ro` → `snapshot` → `none` | `snapshot` |
| `scan` | `off` → `warn` → `hide` → `abort` | `warn`     |

**open:** final default values.

### `work`

- `dir`: the agent works in the project directory.
- `tmp`: the agent works in a directory with a random name on tmpfs. The
  project is not mounted; `view` is ignored and only `ro`/`rw` paths are
  visible.

### `view`

- `all-rw`: the whole project is mounted read-write.
- `all-ro`: the whole project is mounted read-only.
- `list`: the project is not mounted; only paths from `ro` and `rw` are.

### `net`

- `full`: the sandbox shares the host network.
- `allow`: own network namespace; all traffic goes through the frd proxy over
  a unix socket; only `CONNECT` to port 443 of allowed hosts; no DNS inside.
  Allowed hosts are `host` plus the API hosts of the agent profile.
- `none`: own network namespace with loopback only. Cloud agents cannot reach
  their API. Local addresses in `host` (for example `localhost:11434`) are
  forwarded inside for local models.

### `git`

- `rw`: the real `.git`, writable; `hooks/`, `config`, `info/`, `modules/` and
  `worktrees/` are masked or replaced with placeholders.
- `ro`: the real `.git`, read-only.
- `snapshot`: a temporary repository with one commit built from the filtered
  `HEAD` tree. See [sandbox.md](sandbox.md#git-snapshot).
- `none`: no `.git` inside.

### `scan`

- `off`: no content scan.
- `warn`: print findings and ask whether to continue. Without a TTY this is a
  refusal.
- `hide`: hide files with findings.
- `abort`: refuse to start on any finding.

## Lists

| Key      | Meaning |
|----------|---------|
| `ro`     | Extra paths mounted read-only |
| `rw`     | Extra paths mounted read-write |
| `hide`   | Paths or patterns hidden inside the sandbox, added to the secret registry |
| `unhide` | Exceptions from the secret registry |
| `host`   | Allow-list for `net = allow`; local forwards for `net = none` |
| `env`    | Exact names of host environment variables passed inside |

**CFG-02.** A list key replaces the value accumulated from lower layers. The
`[add]` section appends instead. After merging, `[add]` is folded in and
removed.

```toml
ro = ["~/notes"]

[add]
hide = ["*.vault"]
```

**open:** rename `host` (`allow`, `net_allow`).

## Layers

**CFG-03.** Layers are applied in this order, from the lowest to the highest:

| # | Layer      | Location                                                  | Kind |
|---|------------|-----------------------------------------------------------|------|
| 1 | Defaults   | built in                                                  | trusted |
| 2 | Profile    | built in, or `~/.config/frd/profiles/<name>.toml`         | as the layer that picked it |
| 3 | Global     | `~/.config/frd/config.toml`                               | tighten-only |
| 4 | Ancestors  | project configs of parent directories, up to the git root | tighten-only |
| 5 | Repository | `.frd.toml` in the project root                           | untrusted, or trusted after `frd trust` |
| 6 | Project    | `~/.config/frd/projects/<name>-<sha256>.toml`             | trusted |
| 7 | CLI        | command-line flags                                        | trusted |

## Loading

**CFG-04.** The configuration directory is taken from the passwd entry of the
current user (`getpwuid`). `XDG_CONFIG_HOME` and other environment variables
are ignored.

**CFG-05.** A config file is rejected if it is a symlink, is owned by another
user, or is writable by group or others.

**CFG-06.** Parsing is strict. Unknown keys, unknown values and wrong types are
errors. Any loading error aborts the run.

**CFG-07.** The project config file name contains the SHA-256 of the canonical
project path. The file contains a `path` key, which must equal that path.

**CFG-08.** Ancestor project configs are searched only up to the git root of
the project.

## Profiles

A profile is a named set of keys in the config file format.

| Profile    | work  | view     | net     | git        | scan    |
|------------|-------|----------|---------|------------|---------|
| `open`     | `dir` | `all-rw` | `full`  | `snapshot` | `warn`  |
| `standard` | `dir` | `list`   | `full`  | `snapshot` | `warn`  |
| `strict`   | `tmp` | `list`   | `full`  | `none`     | `hide`  |
| `paranoid` | `tmp` | `list`   | `allow` | `none`     | `abort` |

**CFG-09.** The profile name comes from the highest layer that sets `profile`,
or from `--profile`. The profile is inserted as layer 2. A file in
`~/.config/frd/profiles/` overrides a built-in profile with the same name.

**CFG-10.** If the profile was picked by a tighten-only or untrusted layer, its
values apply only where they tighten the accumulated result.

**CFG-11.** A profile cannot contain `profile`, `path` or `agent`.

## Merge rules

**CFG-12.** Each layer is compared with the result accumulated so far, not with
the layer directly below it.

**CFG-13.** In a tighten-only layer a scalar is applied only if it is at least
as strict as the accumulated value. Otherwise it is ignored.

### Who may do what

| Layer               | Scalars      | Add to `ro`/`rw`/`host`/`env` | `hide` | `unhide` |
|---------------------|--------------|-------------------------------|--------|----------|
| Defaults            | set          | yes                           | yes    | —        |
| Profile, trusted    | set          | yes                           | yes    | no       |
| Profile, untrusted  | tighten only | no                            | yes    | no       |
| Global, Ancestors   | tighten only | no                            | yes    | no       |
| Repository          | tighten only | no                            | yes    | no       |
| Repository, trusted | tighten only | inside the project root       | yes    | no       |
| Project, CLI        | set          | yes                           | yes    | yes      |

**CFG-14.** Only the layers marked "yes" in the table can add entries to `ro`,
`rw`, `host` and `env`.

**CFG-15.** A trusted repository can add `ro` and `rw` paths only if they
resolve inside the project root, and `host` and `env` entries.

**CFG-16.** Removing entries from a list is allowed from any layer.

**CFG-17.** `hide` accumulates. No layer can drop entries hidden by a lower
layer.

**CFG-18.** Only Project and CLI layers can use `unhide`.

**CFG-19.** `unhide` never removes a protected path.

**CFG-20.** `scan` takes the strictest value of all layers.

**CFG-21.** Every ignored or overridden value produces a warning that names the
layer it came from.

## Repository trust

**CFG-22.** `frd trust` records the pair (canonical project path, SHA-256 of
the `.frd.toml` bytes). Any change to the file drops trust. A symlinked
`.frd.toml` is rejected.

**CFG-23.** `.frd.toml` cannot set `agent`, cannot use `unhide` and cannot
loosen any scalar, trusted or not.

## CLI

**CFG-24.** Flags that loosen the configuration require a TTY on stdin. frd
reads no `FRD_*` environment variables.

## Built-in protections

**CFG-25.** `~/.config/frd`, the agent profile files and every loaded config
file are always hidden inside the sandbox.

**CFG-26.** The environment is cleared. Only `HOME`, `PATH`, `TERM`, `LANG`,
`USER`, variables required by the agent profile and names from `env` are
passed. Dangerous names (`LD_PRELOAD`, `BASH_ENV`, `NODE_OPTIONS`,
`GIT_CONFIG_*`) and token-like names (`*_TOKEN`, `AWS_*`) need confirmation.
Values that look like secrets are rejected.

## Agent profiles

**CFG-27.** Agent profiles are not part of the layered merge. They describe
what an agent binary needs: the binary, files and directories that need write
access, API hosts, required environment variable names.

**CFG-28.** Built-in agent profiles (`claude`, `codex`) can be overridden by
`~/.config/frd/agents/<name>.toml`. The agent is picked by the CLI (`frd
claude`) or by `agent` in a trusted layer.

**CFG-29.** The agent profile is applied when the policy is built from the
merged configuration. Protected paths are hidden on top of it.

## Invariants

| ID | Invariant | Rules | Checked by |
|----|-----------|-------|------------|
| I1 | A tighten-only or untrusted layer never loosens a scalar | CFG-10, CFG-13, CFG-23 | Alloy, proptest |
| I2 | A path hidden by any layer stays hidden unless Project or CLI unhides it | CFG-17, CFG-18 | Alloy, proptest |
| I3 | Protected paths are always hidden | CFG-19, CFG-25 | Alloy, proptest |
| I4 | A repository adds paths only when trusted, and only inside the project root | CFG-14, CFG-15 | Alloy, proptest |
| I5 | Without a TTY the CLI cannot loosen the configuration | CFG-24 | Rust tests |
| I6 | Any loading error aborts the run | CFG-05, CFG-06 | Rust tests |

## Example

```toml
# ~/.config/frd/config.toml
profile = "standard"
[add]
hide = ["*.vault"]
```

```toml
# .frd.toml
net = "full"
git = "none"
```

```toml
# ~/.config/frd/projects/frd-3f2a....toml
path = "/home/user/src/frd"
net = "allow"
rw = ["~/.cargo/registry"]
host = ["crates.io", "static.crates.io"]
```

Result:

- `view = "list"` from the profile;
- `git = "none"` from the repository, which tightens;
- `net = "allow"` from the project config;
- `*.vault` hidden;
- `~/.cargo/registry` writable;
- crates.io reachable through the proxy.

The repository's `net = "full"` is ignored with a warning (CFG-13).
