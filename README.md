# A repository for documenting false positives in Linux security scanning and audits.
The following are showing up in every Debian release, distribution and flavor,and as far as I remember also any Fedora of redhat, therefore I believe that they are false positives after carefully verification of each:

## Hard limits in `/etc/security/limits.conf`

Hard limits intentionally cap what a user can raise their soft resource limits to; their presence is often part of resource-control hardening.

- `'hard'` configuration in `/etc/security/limits.conf` — **ENABLED**

## `/etc/sudoers.d`

This directory is normally used for sudo configuration snippets. A warning may reflect a scanner’s expected mode rather than an unsafe setting. Check that it is owned by root and not writable by untrusted users, and that its files have suitably restrictive permissions.

- Sudoers file(s) — **FOUND**
  - Permissions for directory: `/etc/sudoers.d` — **WARNING**

## Locked accounts

- Locked accounts — **FOUND**

CUPS normally runs under a dedicated system account (often named `cups` or `lp`) so the printing service can access its spool files without running as root. That account is intended for service use, not interactive human login; it is commonly locked or configured with a non-login shell. A scanner may flag the locked account as a problem, or warn about spool ownership and permissions, even though these can be appropriate for an isolated service account and its queue files.

## Printers and spools

- File permissions — **WARNING**

## Home-directory permissions

Hardened homes are often restricted to their owner or a trusted group. A scanner may warn because their modes differ from its baseline; check ownership and ensure other users cannot write to them.

- Permissions of home directories — **WARNING**

## Kernel hardening
Sysctl checks marked **DIFFERENT**:

- They mean the running kernel/network settings differ from a hardening baseline.
- They indicate weaker-than-expected configuration, not necessarily compromise.
These 4 lines are Linux kernel/network sysctl hardening settings. They appeared identically in both scan lists, marked [ DIFFERENT ], meaning the running system’s current values do not match the expected hardened values. They are not firewall prerequisites and not malware indicators; they are configuration-baseline deviations.



| Setting | Expected | What it does | Caveat |
|---|---|---|---|
| `kernel.sysrq` | `0` | Disables the Magic SysRq key entirely. | Removes emergency `Alt+SysRq+REISUB` recovery/debugging. |
| `kernel.unprivileged_bpf_disabled` | `1` | Disables unprivileged eBPF. | May affect unprivileged eBPF-based tracing and networking tools. |
| `kernel.yama.ptrace_scope` | `1`, `2`, or `3` | Restricts ptrace debugging and process inspection. | `1` allows only descendants; `2` and `3` are increasingly restrictive and can break `gdb -p` workflows for non-root users. |
| `net.core.bpf_jit_harden` | `2` | Enables the strongest BPF JIT hardening, including constant blinding. | Adds CPU overhead to BPF-heavy workloads. |


    kernel.yama.ptrace_scope should be pinned to one value in the repo; 1 is the least disruptive common choice.

    kernel.unprivileged_bpf_disabled=1 and net.core.bpf_jit_harden=2 can affect performance/tooling, so document that in the commit or README.

    kernel.sysrq=0 removes an emergency recovery shortcut; note that trade-off.


  ## Performing malware checks

- Checking for suspicious (large) shared memory segments — **WARNING**

Modern multi-process applications frequently use shared memory for
inter-process communication and high-performance working datasets.
Browsers, databases, GPU runtimes, JIT engines, media software, and the 
virtualization tools can therefore create large or multiply attached
segments. Modern applications commonly use memory-mapped shared regions or POSIX System V IPC for fast inter-process communication and large working datasets. 

A large shared-memory segment is not by itself evidence of malware. The warning "Checking for suspicious (large) shared memory segments" is triggered automatically when running multiple processes because it uses an extremely low default threshold (1.0 MB) to define what counts as "large," and many everyday applications routinely exceed this limit. It is not that "multiple processes" themselves cause the warning; rather, having several typical desktop processes running makes it almost statistically certain that at least one of them will allocate a shared memory segment larger than the tiny allowed size.
⚙️ How the Detection Works
The check is based on the ipc_shared_mem test. that is inspecting active shared memory segments and flags any segment that is larger than a configured maximum size. By default, this allowed size is set to 1.0 MB (or 1,000,000 bytes) . Any segment exceeding this threshold is reported as a warning, because malware can sometimes use large shared memory segments.

## Performing filesystem checks

- Checking `/dev` for suspicious file types — **Warning**
- Checking for hidden files and directories — **Warning**

## Suspicious files and directories

Searching for suspicious files and directories — **WARNING**

**WARNING:** The following suspicious files and directories were found:

- `/usr/lib/.../modules/...` — [From Debian package:...]

## Network interface checking

**If your network interface is up you would always have:**

- Checking `sniffer` — **WARNING**

**WARNING:** Output from `ifpromisc`:


**The rest is Debian only specific**
Decode the M5?????? part. The string is nine characters, and each position reports on a specific attribute of the file.

    Position 1 (?): Could not check. This test is not currently supported.

    Position 2 (M): Mode has changed (e.g., file permissions or type).

    Position 3 (5): MD5 checksum has changed, meaning the file's content is different.

    Positions 4-9 (??????): These checks for the file's device numbers, symlink target, owner, group, and modification time have either passed (.) or were not performed (?).

The c after the nine-character string indicates that this is a configuration file (c). This is helpful because configuration files are expected to change. I.e. ?M5?????? c /etc/dpkg/origins/default

    Likely benign / false positive.

    It indicates a changed mode and MD5 for a configuration file/symlink.

    /etc/dpkg/origins/default is a symlink; the target is commonly updated by package/system upgrades. Not inherently a security issue.

 ??5?????? c /etc/ssh/ssh_config
etc.
While debsums do not have a false positive as far as I know and yes Debian would probably always use md5, why ? Because if a hash function is broken it does not stop working because it is not a cryptographic algorithm,😮‍💨never ending debates⏳somehow the you just have to enum all collisions argument failed🫩. Speaking of which: the /etc/cryptsetup-initramfs/conf-hook is always different in OffSec's Community Projects releases and their forks !
