# Debian 13 CIS

## CIS Benchmark 1.1.0
## December 2026 - QA fixes

- 1.7.7: /etc/gdm3/daemon.conf checked, passes when GDM is not installed
- 2.4.1.9, 2.4.2.1: cron.deny and at.deny accepted with benchmark permissions
- 2.4.2.1: group daemon accepted
- 5.1.5: running sshd access lists checked, skipped with a reason when deb13cis_sshd_limited is false
- 5.4.3.2: deb13cis_shell_session_file and /etc/bash.bashrc checked, any value from 1 to 900 passes
- 6.1.2.4: /etc/rsyslog.d read, skipped with a reason when deb13cis_rsyslog_ansible_managed is false
- 5.2.4: continuation lines joined before the exclude list is applied
- 5.2.7: group matched by exact name, deb13cis_sugroup_members accepted
- 5.3.3.3.1 - 5.3.3.3.3: pwhistory.conf settings accepted, a setting in both places fails
- 5.4.1.6: only accounts with a password hash checked
- 7.1.5 - 7.1.8: group shadow accepted, mode 0644 fails
- 7.1.8, 7.1.10: missing file passes
- 7.1.11, 7.1.12: docker storage skipped
- 7.1.12: subuid and subgid ranges skipped, unowned and ungrouped reported separately
- vars/CIS.yml: regenerated from the role defaults
- README: syver 0.22.0 or later required
- 5.2.1: sudo-rs or sudo accepted, libsss-sudo no longer required
- 5.2.3: sudo events in the journal accepted, or a sudoers logfile
- 5.2.4: deb13cis_sudoers_exclude_nopasswd_list users excluded
- 5.2.6: timestamp_timeout 0 to 15 passes, negative values fail
- 5.3.3.1.1: deny = 5 passes, 0 and above 5 fail
- 5.3.3.1.3: root_unlock_time of 60 or more passes
- 5.4.1.1 - 5.4.1.3: benchmark ranges checked, not the role value
- 5.4.1.5: INACTIVE pattern anchored, 450 no longer passes
- 5.4.2.6: passes when no weak umask is set for root
- 5.4.3.3: weak umask in /etc/profile, /etc/profile.d or login.defs fails
- 7.1.11: world writable files checked as well as directories
- 7.1.11, 7.1.12: benchmark mount and path exclusions, skipped with a reason when run_heavy_tests is false
- 6.2.3.3: sudo log path from deb13cis_sudolog_location
- run_audit.sh minimum raised to syver 0.22.0
- syver.yml and standalone.yml carry the syver-version marker
- run_audit.sh: os_distribution and os_release fall back when /etc/os-release is absent
- vars/CIS.yml: min_int_uid and deb13cis_aide_scan defaults
- 1.1.1.1 - 1.1.1.10: install /bin/true or /bin/false accepted
- 1.1.1.9, 1.1.1.10: NIST900-53R5 key changed to NIST800-53R5
- 1.3.1.1 - 1.3.1.4: skipped with a reason when deb13cis_apparmor_disable is true
- 1.3.1.2: apparmor=0 checked in /etc/default/grub, grub.d and every grub.cfg linux line
- 1.3.1.3: profiles not in enforce mode and processes in other modes fail
- 1.5.x: sysctl patterns anchored, ^* no longer makes the anchor optional
- 1.5.10: hard core values above 0 fail
- 1.6.2, 1.6.3, 1.7.1: banner text trimmed before comparing
- 1.7.1 - 1.7.5: lock files scanned per key, any lock file name accepted
- 1.7.2 - 1.7.5: keyfile paths 60-*
- 1.7.6: Enable=true checked in the [xdmcp] section only
- 1.7.7: WaylandEnable=false required
- 2.1.21: skipped with a reason on desktop or X server hosts
- 2.1.22: ports 25, 465 and 587 checked, inet_interfaces read with postconf
- 2.2.4: telnet-ssl checked
- 2.2.6: tnftp, atftp, inetutils-ftp and ftp-ssl checked
- 3.1.2: wireless driver modules checked for loadable, loaded and deny listed
- 5.1.8: ClientAlive values anchored, 0 fails
- 5.1.18: MaxAuthTries anchored
- 5.2.2: use_pty found in Defaults lists, !use_pty fails
- 5.3.3.1.2: unlock_time 0 or 900 and above passes
- 5.1.1: sshd_config.d drop-ins checked in one test, count no longer depends on the files present
- 1.1.2.1.2 - 1.1.2.1.4: skipped with a reason when /tmp is not mounted
- 1.1.2.1.2 - 1.1.2.1.4: persistent options read from fstab or tmp.mount
- 5.1.14: sshd -T kexalgorithms checked per OpenSSH version
- 5.4.1.1 - 5.4.1.3: per-user checks list failing accounts only
- 5.4.2.5: root PATH checks print the failing entries
- 6.1.1.1.5: rotation values read as in the benchmark
- 6.1.1.1.6, 6.1.1.1.7: journald values read with systemd-analyze cat-config, last value wins
- 6.1.3.1: benchmark audit script ported, per-path mode, owner and group
- 6.1.2.x: depends-on rendered only with its target test
- 6.2.1.3, 6.2.1.4: every grub.cfg linux line checked
- 6.2.2.2, 6.2.2.4: max_log_file_action and space_left_action anchored
- 6.2.3.x: auid>= reads min_int_uid, auid!=unset, -1 or 4294967295 accepted
- 6.2.3.x: b32 rule checks added where the benchmark lists them
- 6.2.3.4: /etc/localtime rule checked
- 6.2.3.35: commented -e 2 no longer passes
- 6.2.4.3: log_group read from active lines only
- 6.3.2: aide cron check needs an active line running aide --check
- 6.3.2: dailyaidecheck timer checked by default
- 7.2.2: empty password check reads /etc/shadow with a file test
- 7.2.10: dot file mode, owner and .forward/.rhosts checks as in the benchmark
- 7.2.10, 7.2.11: interactive users from /etc/shells, network filesystem homes skipped, find -xdev
- 7.2.11: dot directory ownership checked
- 7.2.9: users selected by valid shell, home mode 750 or stricter passes

## CIS Benchmark 1.1.0
## November 2026 - syver 0.16.0

- run_audit.sh minimum raised to syver 0.16.0
- goss.yml renamed syver.yml, gossfile key renamed syverfile
- goss wording in run_audit.sh and .yamllint changed to syver
- 6.1.1.1.2: service and socket checked with masked, service mask was never checked
- 2.1.x, 2.3.1.1 and 3.1.3: 29 /dev/null symlink checks replaced by service masked
- 2.1.x: required services reported as skipped with a reason, were dropped from the report
- 6.3.2: meta moved inside the cron block, timer variant rendered an orphan meta key
- 5.1.1, 5.1.3 and 5.1.4: one file check per key and config.d file, config.d and public key mode checks could never fail
- 6.2.4.1 - 6.2.4.10: one file check per log, config and tool file, passed when any one file complied
- 1.1.2.3.x - 1.1.2.7.x: mount option checks skipped with a reason when the partition does not exist (addresses https://github.com/ansible-lockdown/DEBIAN13-CIS-Audit/issues/9) - Thank you @tob123
- 2.4.1.9: cron.allow group root or crontab accepted
- 6.2.4.1 - 6.2.4.7: expected audit files plus one find over all files, same test count with or without auditd
- 6.2.3.x: rules file checks anchored to uncommented lines, no longer depend on file count (addresses https://github.com/ansible-lockdown/DEBIAN13-CIS-Audit/issues/21) - Thank you @VATICAN-PSYCHO
- 6.2.3.x: auid!= alternative typo fixed in 13 files
- 5.4.3.1: commented nologin lines in /etc/shells ignored
- 2.1.19: nginx-plus package checked

## Based on CIS v1.1.0 - Branch benchmark_1.1.0

- benchmark_1.1.0 branch
  - Aligned to CIS Debian Linux 13 Benchmark v1.1.0, 350/350 controls
  - Retired 14 goss files for controls dropped or merged
  - Renumbered 48 goss files, mapped by control title
  - Removed section_6/cis_6.1.1.2.x, no 6.1.1.2 subsection in v1.1.0
  - 6.1.2.3 becomes 6.1.1.1.3, stays in the rsyslog gated directory
  - Added 21 goss files for the new controls
  - Added sshd_banner_file, disable_dynamic_motd and screensaver vars
  - 1.2.1.3, 3.3.1.1, 5.1.9 and 5.1.10 moved to the Level 1 gate
  - Goss binary moved to krameff v0.6.0, run_audit.sh minimum raised to 0.6.0
  - depends-on added to the rsyslog group, dependents skip when rsyslog is absent
  - 1.7.1: duplicate goss key aborted the whole audit, keys split
  - 1.7.6 and 1.7.7: shared resource key meant the XDMCP check never ran
  - 6.1.2.10: missing .Vars. prefix aborted the audit on rsyslog hosts
  - 6.1.2.8: stray exec under a package resource aborted the audit
  - 2.1.22: no longer fails when no mail transfer agent is installed
  - 7.2.3: rewritten to avoid writing temp files during the audit
  - 3.2.7: manual check pattern, was asserting no net module is loaded
  - 1.6.11 and 1.6.12: command checks, pass cleanly when the unit is absent
  - 7.2.11: asserts on a counted result rather than empty output
  - README updates and updated contributing and contributors
  - October 2026 QA fixes carried forward, mapped by control title
  - audit binary switched from goss v0.6.0 to syver v0.13.0, run_audit.sh minimum raised to 0.13.0
  - 5.1.6: conf.d Banner none check could never fail
  - 1.1.1.11: manual check, was running modprobe with no module
  - 1.6.4: pam_motd checked in sshd, login, su and gdm-password
  - 1.2.1.12 to 1.2.1.15: read effective apt-config values
  - 3.2.1 to 3.2.6: lsmod matches the exact module name
  - 3.3.2.3 to 3.3.2.8 gated on deb13cis_ipv6_required
  - 3.3.1.19, 6.2.2.4 and 5.2.6 patterns anchored
  - 1.2.1.1 Signed-By match case-insensitive
  - level gates corrected: 1.5.2, 2.1.21, 2.2.5, 3.2.7, 1.2.1.4, 1.2.1.5, 1.2.1.7, 1.2.1.8
  - level meta corrected for 1.1.1.11, 1.2.1.4, 1.2.1.5, 1.2.1.7, 1.2.1.8, 1.6.12, 2.2.3, 2.2.4, 2.2.6, 5.3.3.1.3, 6.1.2.9, 6.1.2.10, 6.2.1.3
  - README requirements and links describe syver
  - 1.7.2: checks the user dconf profile and the disable-user-list lock
  - 5.1.x: sshd_config path from deb13cis_sshd_config_file
  - 6.2.3.26: no longer gated on deb13cis_apparmor_disable
  - 7.2.11: checks interactive user homes, not only /home
  - README syver docs links moved to syver.readthedocs.io
  - vars/CIS.yml rsyslog_stream_cafile default matches the role
  - 5.1.5: sshd_config path from deb13cis_sshd_config_file

## October 2026 - QA fixes

- 5.4.1.5 root checked only when deb13cis_inactivelock_include_root is true
- 6.1.1.1.x journald tests run whatever the syslog choice, 6.1.1.1.4 journald only
- goss files start with --- on line 1
- 7.1.11 to 7.1.13 read the mount point from $6
- 7.1.13 SUID/SGID review checks package ownership and integrity
- 1.3.1.3 rewritten for dash, complain and unconfined counts
- 5.3.3.4.1 and 5.3.3.4.2 list the common-* files explicitly
- 7.2.9 uid range read with awk
- 2.1.2 package avahi-daemon, 2.1.16 package telnetd
- 2.1.22 postfix check only when postfix is installed
- 6.2.3.19 asserts the chown syscalls
- 6.2.4.6 and 6.2.4.7 use find ! -user / ! -group root
- 5.4.1.2 lists only passwords with min days below 1
- 5.4.1.5 uses the benchmark inactive check
- 1.2.1.6 and 1.2.1.9 use find with owner and mode
- 5.4.2.1 to 5.4.2.3 use awk instead of character classes
- 7.2.5 to 7.2.8 sort before uniq -d
- standalone.yml globs aligned with goss.yml
- config file assertions anchored so comments cannot satisfy them
- 6.1.2.11 CA file variable read from .Vars, rsyslog audits no longer abort
- 6.1.2.9 invalid exec attribute removed from the package test
- 6.1.2.3 reads the effective journald ForwardToSyslog value
- 6.1.2.6 gated on deb13cis_remote_log_server, 6.1.2.7 split client and server
- 6.3.1 gated on deb13cis_config_aide
- level gates corrected for 3.3.2.1, 3.3.2.2, 5.4.1.2 and 6.3.3
- deb13cis_exclude_unowned_search_path spacing fixed
- Company name updated to MindPoint Group - A Quantum Sky Company
- run_audit.sh uses syver v0.13.0 by default
- README describes syver

## Based on CIS v1.0.0 - Branch sept26_updates

- 1.7.2 defined the goss key gdm_profile_banner twice in one command: map, so the
  banner-message-enable assertion was lost and goss aborts on a duplicate key
- 1.7.10 and 1.7.11 both keyed on /etc/gdm3/custom.conf; level_1 and level_2 both default
  true, so goss merged them and 1.7.10 was silently dropped. Both now use named keys
- 1.6.1, 1.6.2 and 1.6.3 asserted '!/(?i)linux' with no closing /, which goss reads as a
  literal string, so the OS-disclosure check never fired. Host-proven: all three banner
  files contained "Debian GNU/Linux" while the audit reported clean
- 1.1.1.6 checked the non-existent overlayfs module; the FATAL "module not found" message
  itself contained the string being grepped, so it always passed. Now overlay

- 6.2.3.10 was a placeholder that echoed "Manual" then asserted the output must not contain
  "Manual", so it could only ever fail and checked nothing. Replaced with conf and running
  checks on the -k privileged rules, in the POSIX echo-on-failure style used by 6.2.3.9

- updated from Audit to AUDIT

## Based on CIS v1.0.0 - Branch align_1.0.0

- 5.4.2.8 used bash process substitution. Goss runs commands under sh, which is dash on Debian,
  so the check failed to parse, produced no output and always reported compliant. Rewritten
  POSIX-safe and verified against a real host
- 5.4.1.6 used a bash [[ ]] test, so the comparison never fired, and asserted on "Failure" while
  the script echoes "failure". Both corrected, plus a guard for accounts with no last-change date
- 2.3.2.1 joined the configured NTP names with no separator, so the pattern only matched when
  exactly one pool or server was set
- Added .yamllint so the repo has a working YAML gate, and cleared the issues it surfaced in
  vars/CIS.yml (sequence indentation, comment spacing, missing trailing newline)
- Updated `run_audit.sh` to the current version shared by the other audit repos. OS discovery now
  derives the content path from `BENCHMARK_OS` instead of parsing `/etc/os-release`, and the goss
  version check reads only the first line of `goss -v` so multi-line version output no longer fails
  the pre-check. Minimum goss version raised to 0.4.8 in the script and the README
- Corrected 12 files gated on the wrong `deb13cis_rule_*` toggle, which silently disabled the neighbouring control's check: 1.1.2.6.4, 1.1.2.7.4, 2.1.7, 2.1.15, 2.1.21, 2.1.22, 2.1.23, 2.4.1.9, 3.2.3, 3.2.5, 3.2.6, 5.3.3.3.3
- Corrected the 1.7.10 / 1.7.11 GDM config path `/etc/gdm/custom.conf` -> `/etc/gdm3/custom.conf`, the path remediation actually writes on Debian
- Corrected the 6.3.3 AIDE config path `/etc/aide.conf` -> `/etc/aide/aide.conf` and the five audit tool paths `/sbin/*` -> `/usr/sbin/*`, matching remediation
- Removed 6 unreferenced ssh algorithm lists from vars/CIS.yml - no goss test consumed them and their names had drifted from the remediation `sshd_`-prefixed equivalents
- Aligned `deb13cis_legacy_boot` and `deb13cis_set_boot_pass` to the remediation defaults (false); as `true` they produced false failures in standalone audit runs
- Added CONTRIBUTING.rst (was missing) and replaced the stub .gitignore with the standard Lockdown set
- Fixed inverted 2.1.22 gate - the check only ran when the host *was* a mail server, the opposite of the remediation condition, so it never ran on a normal host
- Fixed 2.1.22 file resource path `/etc/postfix/main.conf` -> `/etc/postfix/main.cf`, the file the remediation actually writes
- Removed orphan `section_6/cis_6.1.1.1.x/cis_6.1.1.4.yml` - filename ID does not exist in v1.0.0, it reused the 6.1.1.1.4 toggle for an unrelated syslog-service check with no remediation counterpart
- Corrected the 2.1.22 title - wrong leading ID (2.1.21), missing separator, and singular "agent" where the benchmark says "agents are"
- Rewrote both 1.2.1.3 checks - they used bash process substitution `< <(find ...)` and `$'\0'`, which dash rejects outright, so the tests failed on syntax before any logic ran; the first also had a malformed line continuation that folded `done` into the `stat` arguments. Now a single POSIX `find` with `-exec`
- Rewrote 1.2.1.1 with `find` - it relied on brace expansion `*.{list,sources}`, which dash does not perform, so any offending file in `/etc/apt/sources.list.d/` would have been missed
- Corrected 1.3.1.4 expected value 0 -> 1. The benchmark contradicts itself: title, description and remediation all say the setting must be enabled (1), while its audit text says verify 0. The test had copied the audit text, so it disagreed with remediation; 0 would disable the protection
- Converted 1.5.12 / 1.5.13 from `command` + grep to `file:` resources on the exact paths remediation writes (`/etc/systemd/coredump.conf.d/60-coredump.conf` and `/etc/systemd/coredump.conf`). The old stdout patterns `'/^*.conf:...'` were degenerate (`^` followed by `*`) and could never match, and 1.5.13 searched only the drop-in directory while remediation writes `Storage=none` to `coredump.conf` itself
- Rewrote 5.1.4 - `exec` produced `AllowUsers <value>` while `stdout` expected `allowusers: <value>`, a format grep never emits, and all four allow/deny directives were required even though every one of the backing variables defaults to empty. Each directive is now asserted only when its variable is set
- Closed three unterminated regexes in 6.1.1.2.2 - `'/ServerKeyFile=.*.pem'` has no closing slash, so goss searched for that text literally. The file was correctly configured all along
- Rewrote 6.2.3.8 / 6.2.3.9 to assert a rule for every network config path that exists, matching the remediation, which gates each auditd rule on path existence. The tests previously demanded rules for `/etc/netplan` and `/etc/NetworkManager` unconditionally and so failed on hosts where those paths are absent
- Fixed a false pass in the 6.2.3.9 conf check - a plain `grep system-locale` matched the commented-out NetworkManager line, reporting compliance based on a comment. Both checks now match only lines beginning `-a`
- Fixed the 7.2.9 permissions check - `exec` ran bare `stat` (multi-line output) while `stdout` expected `stat -c '%a'` format, so it could never match. Now lists non-compliant home directories and asserts none

## March 2026 — audit alignment

- Removed CIS v8-only markers
- Added YAML document headers (`---`) to `goss.yml`, `standalone.yml`, and `vars/CIS.yml`
- Aligned Goss titles and `CIS_ID` values
- corrected several mis-keyed section 2 / 3 / 5 audit files
- Spellings
- variable naming aligned with remediate
  - deb13cis_gui variable renamed to deb13cis_desktop_required
  - deb13cis_time_pool_name to deb13cis_time_pool
  - deb13cis_syslog_server to deb13cis_system_is_log_server

# 1.0.0 - Initial
