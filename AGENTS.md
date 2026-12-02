# AGENTS.md

## What this directory is

Not a code project: a record of a CPU tweak applied to a Dell Inspiron 5566. There is no build, test, lint, package manifest, CI, or git history here. Files: `README.md` (full explanation — English section first, then pt-BR) and `commandblaster` (the one-line script). Both language versions were consolidated into the README; there are no separate per-language docs.

## The command changes real hardware

`sudo wrmsr 0x1FC 2` writes `2` (`0b0010`) to MSR `0x1FC` (`MSR_POWER_CTL`): clears bit 0 (`BD PROCHOT`), keeps bit 1 (`C1E`). Purpose: lift the 400 MHz throttle on an i5-7200U with a missing/degraded battery. Needs root and `msr-tools`. Do not run it to "check" or "verify" something — it *is* the change. `commandblaster` is a real script kept in the repo (`sudo wrmsr 0x1FC 2`), but running it reapplies the hardware change — don't use it as a test. On any other CPU, check the default with `sudo rdmsr 0x1FC` first: a hardcoded `2` overwrites all 64 bits. Disabling `BD PROCHOT` also bypasses external thermal triggers (VRM/GPU); internal CPU `PROCHOT` remains active.

## The installed state lives outside this directory

The effect was made persistent with systemd unit `/etc/systemd/system/wrmsr-1fc.service` (oneshot, `WantedBy=multi-user.target`, enabled via `systemctl enable`). That unit file and its enabled state are on the host, not in this folder. Confirm with `systemctl status wrmsr-1fc.service` and `cat /etc/systemd/system/wrmsr-1fc.service` before asserting anything about the current state. Removal order matters: `systemctl disable` → `rm` the unit file → `systemctl daemon-reload` (see `README.md`).

## Editing

`README.md` holds both languages (English, then pt-BR); keep the two sections in sync when editing. No tooling to run — verify edits by re-reading the files. If the command changes, update `commandblaster` and both README sections together.
