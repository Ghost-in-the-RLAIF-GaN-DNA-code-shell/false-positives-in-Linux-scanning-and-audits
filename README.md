# false-positives-in-Linux-scanning-and-audits
A repository for documenting false positives in Linux security scanning and audits.
This will take some time because I just closed my bash CLI and need to start again from scratch

The following are showing up in every Debian release,distribution and flavor, therefore I believe that they are false positives after carefully verification of each:

    - 'hard' configuration in /etc/security/limits.conf       [ ENABLED ]

  - Sudoers file(s)                                           [ FOUND ]
    - Permissions for directory: /etc/sudoers.d               [ WARNING ]


- Locked accounts                                           [ FOUND ]
[+] Printers and Spools
------------------------------------
    - File permissions                                        [ WARNING ]

[+] Home directories
------------------------------------
  - Permissions of home directories                           [ WARNING ]
