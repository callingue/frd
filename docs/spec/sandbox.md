# Sandbox specification

This document describes how frd turns the effective configuration into a
running sandbox on Linux. Rules are numbered `SBX-xx`.

Status: design. macOS is planned later.

## Pipeline

```
config layers → merge → Config → Policy → backend (bwrap) → helper (seccomp) → agent
```

- `Config`: effective settings with sources, see [configuration.md](configuration.md).
- `Policy`: the backend-independent description of the sandbox: working
  directory, ordered mounts, environment, command.
- Backend: turns `Policy` into bubblewrap arguments and runs it.

**SBX-01.** frd is fail-closed: if any step fails, the agent is not started.

## Process tree

**SBX-02.** The whole agent process is started inside the sandbox, not only
its shell tool. Every child process inherits the restrictions.

**SBX-03.** Launch has two stages. bubblewrap creates namespaces and mounts,
then runs a small frd helper that installs the seccomp filter and executes the
agent.

## Namespaces

**SBX-04.** bubblewrap runs with:

- `--unshare-all` (user, mount, PID, IPC, UTS, cgroup, network);
- `--share-net` only when `net = full`;
- `--disable-userns`;
- `--die-with-parent`;
- `--clearenv`;
- `--new-session` is not used, because seccomp blocks `TIOCSTI` instead.

## Mounts

**SBX-05.** `/` and `$HOME` are never mounted whole.

**SBX-06.** Mounts are applied in this order:

1. system paths read-only (`/usr`, `/etc` subset, `/bin`, `/lib*`), `/dev`, `/proc`, `/tmp` as tmpfs;
2. agent profile paths;
3. the project according to `work` and `view`;
4. `ro` and `rw` paths;
5. `.git` according to `git`;
6. masks for `hide`, the secret registry and protected paths.

**SBX-07.** Masks are mounted last. A file is masked with `/dev/null`, a
directory with an empty read-only tmpfs.

**SBX-08.** Mount sources are opened with `openat2(RESOLVE_NO_SYMLINKS)` and
mounted by file descriptor.

**SBX-09.** A mount destination cannot be a protected path or a parent of one.

**SBX-10.** After start, frd checks `/proc/self/mountinfo` of the sandbox and
aborts if a required mask is missing.

**SBX-11.** For protected paths that do not exist yet (`.git/hooks`,
`.git/info`, `.git/modules`, `.githooks`), frd mounts placeholders, so the agent
cannot create them.

### `work = tmp`

**SBX-12.** frd creates a directory with a random name under a private tmpfs
and uses it as the working directory. It is removed after the session.

## seccomp

**SBX-13.** The filter blocks:

- `ptrace`, `process_vm_readv`, `process_vm_writev`;
- `unshare`, `setns`, `clone` and `clone3` with namespace flags;
- `io_uring_setup`, `io_uring_enter`, `io_uring_register`;
- `ioctl` with `TIOCSTI` and `TIOCLINUX`;
- `bpf`, `perf_event_open`, `userfaultfd`, `kexec_*`, `init_module`,
  `finit_module`, `mount`, `umount2`, `pivot_root`, `keyctl`, `add_key`;
- the x32 ABI;
- socket families other than `AF_UNIX`, `AF_INET`, `AF_INET6`.

**SBX-14.** Blocked calls return `EPERM`, except for the x32 ABI, which kills
the process.

Landlock is planned as an additional layer on kernels that support it.

## Network

**SBX-15.** `net = full`: host network namespace.

**SBX-16.** `net = allow`:

- separate network namespace with loopback only;
- `HTTPS_PROXY` points to a local endpoint forwarded to the frd proxy over a unix socket;
- the proxy requires a session token;
- only `CONNECT` to port 443 of allowed hosts is accepted;
- the proxy resolves names itself and rejects private, loopback, link-local and
  metadata addresses (SSRF filter);
- there is no DNS resolver inside.

**SBX-17.** `net = none`: separate network namespace with loopback only. Local
addresses from `host` are forwarded through unix sockets.

## Environment

**SBX-18.** The environment is built from scratch, see CFG-26.

## Git snapshot

**SBX-19.** For `git = snapshot`, before start, frd:

1. reads the `HEAD` tree of the real repository;
2. removes paths matched by the secret registry, `hide` and scan findings;
3. creates a new repository in the session directory;
4. copies only the needed objects (no `alternates`);
5. creates one commit without parents, with a neutral author and message
   `frd snapshot of <branch>`, on a branch with the same name;
6. writes no remotes, host config or hooks;
7. writes filtered paths to `info/exclude`;
8. builds the index for the working tree;
9. mounts the repository at `<project>/.git`.

**SBX-20.** After the session, commits made in the snapshot are discarded by
default. With `--export-commits`, frd writes them as patches
(`format-patch`) for the user to apply with `git am`.

**SBX-21.** Implementation reads and writes git objects with `gix`, without
calling the `git` binary.

**open:** submodules (skip or snapshot recursively); LFS files stay pointers.

## After the session

**SBX-22.** frd reports changed files that are known to run automatically on
the host (`.envrc`, `.nvim.lua`, `.exrc`, `.vscode/`, `Makefile`, package
scripts, `.githooks/`).
