# false-positives-in-Linux-scanning-and-audits
A repository for documenting false positives in Linux security scanning and audits.
This will take some time because I just closed my bash CLI and need to start again from scratch

The following are showing up in every Debian release,distribution and flavor, therefore I believe that they are false positives after carefully verification of each:

# hard limits in /etc/security/limits.conf: Hard limits intentionally cap what a user can raise their soft resource limits  to; their presence is often part of resource-control hardening.
    - 'hard' configuration in /etc/security/limits.conf       [ ENABLED ]

# /etc/sudoers.d: This directory is normally used for sudo configuration snippets. A warning may reflect a scanner’s expected mode rather than an unsafe setting. Check that it is owned by root and not writable by untrusted users, and that its files have suitably restrictive permissions.
  - Sudoers file(s)                                           [ FOUND ]
    - Permissions for directory: /etc/sudoers.d               [ WARNING ]


- Locked accounts                                           [ FOUND ]
  CUPS normally runs under a dedicated system account (often named `cups` or `lp`) so the printing service can access its spool files without running as root. That account is intended for service use, not interactive human login; it is commonly locked or configured with a non-login shell. A scanner may flag the locked account as a problem, or warn about spool ownership and permissions, even though these can be appropriate for an isolated service account and its queue files. Verify the account is actually used by the CUPS service, has no interactive login path, and that spool access is limited to the service and authorized administrators. Treat the finding as a false positive only when those checks match your distribution's configuration and policy.
[+] Printers and Spools
------------------------------------
    - File permissions                                        [ WARNING ]


# Home-directory permissions: Hardened homes are often restricted to their owner or a trusted group. A scanner may warn because their modes differ from its baseline; check ownership and ensure other users cannot write to them.
[+] Home directories
------------------------------------
  - Permissions of home directories                           [ WARNING ]


[+] Kernel Hardening
------------------------------------

Sysctl checks marked [ DIFFERENT ]

    Not false positives in the malware sense.

    They mean the running kernel/network settings differ from a hardening baseline.

    They indicate weaker-than-expected configuration, not necessarily compromise.




  Performing malware checks

Checking for suspicious (large) shared memory segments   [ Warning ]

  Performing filesystem checks
    Checking /dev for suspicious file types                  [ Warning ]
    Checking for hidden files and directories                [ Warning ]






Searching for suspicious files and dirs...                  WARNING

WARNING: The following suspicious files and directories were found:
/usr/lib/hashcat/modules/.gitkeep [From Debian package:...]

# If you are connected to the Internet you would always have:
Checking `sniffer'...                                       WARNING

WARNING: Output from ifpromisc:
