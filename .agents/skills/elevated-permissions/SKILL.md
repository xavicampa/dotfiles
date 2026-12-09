---
name: elevated-permissions
description: Execute commands requiring elevated (root) permissions. Triggered when commands fail with access denied, permission denied, EACCES, or similar errors — OR when sudo is required or mentioned — OR when the task involves system administration, hardware inspection (lspci, lshw, dmidecode), package management, service control, disk/mount operations, firewall rules, or any operation that may need root. Always load this skill before running any command that might require elevated permissions. On macOS there is no pkexec — use a pty-wrapped `sudo` (Touch ID dialog on the desktop) from the tool shell, or `osascript … with administrator privileges` as the password-only fallback.
---

# Elevated permissions (pkexec)

Default to `pkexec`, not `sudo`, on Linux/NixOS. **`pkexec` works from the tool shell** — the dialog appears on the user's desktop, not in the terminal. Assume it works; claim otherwise only with a `pkexec` error you actually observed.

## Scope

This skill decides **how** to elevate. It does not decide **what** to run or **when**:

- Installing a missing tool/runtime → **dev-env** (never install into the machine).
- Changing NixOS/home-manager config → **nix-config**.
- Upgrading channels/system/home-manager → **nix-upgrade** (build → diff → confirm → `switch --store-path`). Do not improvise a `nixos-rebuild switch` from this file.
- EACCES because the binary itself is missing → **dev-env**, not root.

## Safety — always ask first

**Before executing ANY command with `pkexec` (or `sudo` on macOS), you MUST ask the user for explicit approval.**

- State what the command does and what it changes on the system.
- Wait for an explicit "go ahead" or equivalent. Never assume permission, even for read-only commands.
- Batch the approval: present the whole command list once, get one confirmation, then run it (see "One invocation" below).
- If the user declines, or the polkit dialog is dismissed/times out: **stop and report**. Do not retry, do not try a different elevation path.

> "I need to restart nginx — `pkexec env PATH="…" systemctl restart nginx` (one polkit dialog will appear on your desktop). This will briefly interrupt active connections. Shall I proceed?"

## Execution context — the tool has no TTY

The agent's shell is **not a terminal** (no stdin/stdout TTY). This changes everything:

- Elevation goes through **polkit**: `pkexec` asks the desktop's registered polkit agent to show a password dialog **on the user's desktop**, and the tool call **blocks** until the user answers it. Tell the user to expect a dialog, and bound the wait, e.g. `timeout 180 pkexec …` (or pass a `timeout` to the bash tool).
- `pkexec`'s own fallback agent prompts on `/dev/tty`, which does not exist here — if no agent is reachable the call fails with `Not authorized` / `Failed to get authentication`. That error is a **result**, obtained by running `pkexec`, never by inspecting processes first.
- `sudo` is **not** a fallback for a fresh prompt: with no TTY it cannot read a password. It is only usable when a timestamp is already cached from the user's own terminal — test with `sudo -n <cmd>` and fall back to asking the user if it fails.
- On macOS the tool shell also has no TTY, but a **pty wrapper** (`expect`) lets `sudo` show the **Touch ID dialog** on the user's desktop — the macOS pkexec equivalent (verified 2026-12-09; see the macOS section). Without a pty, `osascript -e 'do shell script … with administrator privileges'` shows the **admin password dialog** (password-only since Sonoma — no Touch ID in that dialog).

## No preflight — attempt, then diagnose

**In a desktop session, run the command with `pkexec`. Do not try to prove in advance that elevation is possible.** There is no reliable way to detect a polkit agent, and a wrong "no" costs the whole task:

- `pgrep -i polkit` shows **only `polkitd`** on homepc — the authentication agent is built into the desktop shell (DMS / Dux Shell: processes `.dms-wrapped`, `quickshell`; GNOME/KDE/other stacks embed theirs in the shell, portal or compositor too). "No agent process found" is a **false negative, not a blocker**. Never conclude anything from this probe.
- `sudo -n` failing ("a password is required"), or the user's history of typing `sudo …` in their own terminal, says **nothing** about polkit. Different mechanism — not evidence.
- Never write "I cannot elevate from here" / "pkexec has no prompt to show you" unless you can quote the **actual error from a `pkexec` call you ran**. Otherwise: make the call, mention the dialog, and let the user answer it.

The legitimate blockers are only: the user declined, the dialog was dismissed/timed out, or `pkexec` returned an auth error. In that last case the usual cause is that this shell is not inside an active local seat session — check *after* the failure:

```bash
cat /proc/self/cgroup                                  # needs /…/session.slice/… ; SSH/system service/container won't have it
loginctl show-session <id> -p Active -p Type -p Remote # from the session number above
```

Confirmed headless/remote → hand the exact command to the user to run in their own terminal. Do not retry via another elevation path.

## One invocation per task

polkit does not reliably cache `org.freedesktop.policykit.exec` — expect a **fresh dialog per invocation**. Batch a task's privileged commands into a single call so the user approves once and the steps stay atomic:

```bash
pkexec env PATH="/run/current-system/sw/bin:/run/current-system/bin:/run/wrappers/bin:/usr/sbin:/usr/bin:/sbin:/bin" \
  /bin/sh -c "systemctl enable --now fstrim.timer && systemctl start fstrim.service && systemctl status fstrim.service --no-pager"
```

The `env PATH=…` prefix is mandatory on NixOS, not optional — see the next section. Never `pkexec bash` / `pkexec -i …`: an interactive root shell cannot work without a TTY.

## NixOS — PATH and environment under pkexec

- **`pkexec` resolves the command against a restricted secure PATH** (`/usr/bin:/bin:/usr/sbin:/sbin` + polkit's own bin). On NixOS `/bin` contains only `sh` and `/usr/bin` only `env` — `systemctl`, `mount`, `ip`, `nixos-rebuild` live in `/run/current-system/sw/bin` and `/run/wrappers/bin`, which are **not** in that PATH. So plain `pkexec systemctl …` fails to find the command; use the `pkexec env PATH=… <cmd>` form for essentially every system command, not just for nix.
- `pkexec` also resets the environment: `PATH`, `HOME`, and user variables (`NIX_PATH`, `XDG_STATE_HOME`, …) do not pass through. If the elevated command needs them, pass them via `env` **inside** the invocation:
  ```bash
  pkexec env PATH="/run/current-system/sw/bin:/run/current-system/bin:/run/wrappers/bin:/usr/sbin:/usr/bin:/sbin:/bin" \
    NIX_PATH="$NIX_PATH" nixos-rebuild build
  ```
  (`env` resolves because NixOS symlinks `/usr/bin/env` into the system profile.)
- Pass the current shell's `NIX_PATH` **verbatim** — don't reconstruct or omit it. `nixos-rebuild` re-evaluates the config, so it needs the `nixos-config` and `nixpkgs` entries; a missing/empty `NIX_PATH` fails with `error: file 'nixpkgs/nixos' was not found in the Nix search path`.
- `HOME` becomes `/root`. Leave it unless the command writes to `$HOME` (nix build/cache dirs) — then add `HOME="$HOME"` to the same `env` block.
- **Never export or modify `PATH` in the outer shell before invoking `pkexec`.** On NixOS only the wrapper at `/run/wrappers/bin/pkexec` is setuid; other resolved locations (e.g. `/run/current-system/sw/bin/pkexec`) are not setuid and fail with "pkexec must be setuid root". Invoke `pkexec` with the default PATH and pass `PATH` via `env PATH=...` inside.

## Common patterns

On NixOS every one of these needs the `env PATH=…` prefix — write it out **verbatim** each time (the literal list from the section above; don't rely on a shell variable surviving into the pkexec call):

```bash
# Systemd services
pkexec env PATH="/run/current-system/sw/bin:/run/current-system/bin:/run/wrappers/bin:/usr/sbin:/usr/bin:/sbin:/bin" \
  systemctl restart nginx

# Network / firewall
pkexec env PATH="/run/current-system/sw/bin:/run/current-system/bin:/run/wrappers/bin:/usr/sbin:/usr/bin:/sbin:/bin" \
  nft list ruleset

# Disk / mount
pkexec env PATH="/run/current-system/sw/bin:/run/current-system/bin:/run/wrappers/bin:/usr/sbin:/usr/bin:/sbin:/bin" \
  mount /dev/sdb1 /mnt/data
```

Tools that aren't in the system profile at all (e.g. `lspci` from a nix-shell) must be given by absolute path. Read-only inspection often needs no elevation at all (`systemctl status`, `ip addr show`, `df -h`, `journalctl` for the current user, plain `lspci`) — check that first. System package/config changes go through **nix-config** / **nix-upgrade**, not ad-hoc `nixos-rebuild` calls from here.

## Diagnose before escalating

A permission error is a hypothesis, not a verdict. Before re-running as root, confirm the cause:

```bash
ls -ld <path>            # owner/mode
test -e <path> || echo missing
findmnt -no OPTIONS <path> | grep -o ro   # read-only mount
command -v <cmd> || echo "not on PATH → dev-env"
```

Then elevate only for the real privilege gap. Re-running a broken command as root turns a harmless failure into a system change.

## Failure modes

| Symptom | Meaning / action |
|---|---|
| `pkexec must be setuid root` | `pkexec` was resolved off the default PATH (PATH was tampered with) — re-run with the default PATH, see above. |
| `Not authorized` / `Failed to get authentication` | This session really has no reachable agent (headless/remote/system-service — see the session check above). Hand the command to the user. |
| `… No such file or directory` while executing | The command isn't on pkexec's secure PATH — add the `env PATH=…` prefix or use an absolute path. |
| Command hangs | Dialog is waiting on the desktop — tell the user, and use a timeout. |
| Dialog dismissed / timed out | Treat as a decline: stop, report, don't retry. |
| macOS `sudo` prints `Password:` (expect `FLOW:PASSWORD_FALLBACK`) | pam_tid not enabled / fell back — use the osascript path or enable pam_tid (macOS section). |

## macOS — Touch ID `sudo` (primary), `osascript` (fallback)

`pkexec` does not exist on macOS. The agent's tool shell has **no TTY** (verified 2026-12-09), so `sudo` cannot prompt from it directly — but a **pty wrapper** (`expect`, stock at `/usr/bin/expect`) allocates a pseudo-terminal, and `sudo` under it **does** show the **Touch ID dialog on the user's desktop** (verified 2026-12-09, macOS 27). Two elevated paths, same ask-first rule:

### Primary: Touch ID via pty-wrapped `sudo` (recommended)

Wrap the batch in `expect` so `sudo` authenticates with Touch ID and runs the commands in **one** invocation:

```bash
expect -c '
  set timeout 180
  spawn sudo /bin/sh -c "<batched root commands>"
  expect {
    -re {(?i)password} { puts "\nFLOW:PASSWORD_FALLBACK"; exit 60 }
    timeout            { puts "\nFLOW:TIMEOUT"; exit 61 }
    eof                { catch wait r; exit [lindex $r 3] }
  }
'
```

- **One dialog per invocation.** The sudo timestamp is **per-session** and does **not** carry across separate tool calls, so auth and the commands must share one pty. Batch all root steps into the single `sudo /bin/sh -c "…"` — for multi-step batches write a disposable script and run `sudo /bin/sh /tmp/elevate.sh` to avoid nested-quote trouble (same one-invocation rule as pkexec).
- Tell the user to **expect a Touch ID dialog and tap it** (or double-click the Apple Watch crown). Bound the wait with `set timeout`.
- Needs the user present at the Mac in a local GUI session; SSH/tmux/headless can't show the prompt.
- **Fallback signals:** `FLOW:PASSWORD_FALLBACK` (exit 60) means pam_tid isn't enabled or fell back — switch to the osascript path below. `FLOW:TIMEOUT` (exit 61) means the dialog went unanswered — treat as a decline: stop, report, don't retry. Any other exit code is the command's own status.
- Gotchas (same as any root script): minimal environment — set `PATH` explicitly where needed (nix: `/nix/var/nix/profiles/default/bin`); **root's home is `/var/root` — macOS has no `/root`** (sealed read-only root volume; writes there fail with `Read-only file system`).

### Fallback: `osascript` password dialog (always available, no setup)

`osascript -e 'do shell script "<cmd> 2>&1" with administrator privileges'` — the system security agent shows the **admin password dialog on the user's desktop**, the tool call blocks until answered, and the command runs as root (verified 2026-11-18, macOS 27). Use it when Touch ID isn't enabled, the user can't tap, or you want a path needing no pty/setup. **The prompt is password-only**: since Sonoma this dialog offers no Touch ID / Apple Watch — it authenticates through PAM's `authorization` stack (`pam_opendirectory.so`), which has no biometric module (`pam_localauthentication.so` lives in a different stack, `authorization_la`, unused here); `pam_tid` gates `sudo` only. Batch root steps into one disposable script per prompt, same as the pkexec one-invocation rule.

### Enabling Touch ID for `sudo` (one-time, survives updates)

Apple ships a Touch ID PAM module (filed as `/usr/lib/pam/pam_tid.so.2`; the `pam_tid.so` reference in the config resolves — verified working 2026-12-09). Enable it once and `sudo` shows a Touch ID prompt instead of a password prompt:

- macOS Sonoma+ (survives OS updates):
  ```bash
  sed "s/^#auth/auth/" /etc/pam.d/sudo_local.template | sudo tee /etc/pam.d/sudo_local
  ```
- Older macOS: add `auth sufficient pam_tid.so` as the first line of `/etc/pam.d/sudo` (reset by OS updates).

Notes:

- Apple Watch works with the same prompt (double-click crown) when "Approve requests with your Apple Watch" is on (System Settings → Touch ID & Password) — even with the Mac locked.
- The prompt appears for a local GUI session; tmux/SSH fall back to password.
- Until enabled, `sudo` asks for the password — the expect recipe detects this (`FLOW:PASSWORD_FALLBACK`) and falls back to osascript.
- `pam_tid` gates `sudo` **only** — the osascript `with administrator privileges` dialog uses the separate PAM `authorization` stack and always asks for the password (verified 2026-11-18 on macOS 27).
