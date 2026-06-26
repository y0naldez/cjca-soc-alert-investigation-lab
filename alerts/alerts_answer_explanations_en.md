# Aurelius Blue Alert Lab - Answer Explanations

## 1. AUR-ALERT-001 - Suspicious Shell Execution by Backup Rotation Job

**Host:** ORION-WEB

**Timestamp:** 2025-07-18T08:18:55Z

**Expected Verdict:** False Positive

**Explanation:** The observed activity matches `backup-rotate --version` and normal backup tasks. The alert suggests possible shell execution, but there is no evidence that `backup-rotate` launched `sh`, `bash`, or `dash` as a child process. Because the parent/child relationship that would confirm the alert is missing, this should be classified as a false positive.

**Recommended KQL:**

```kql
host.name: "ORION-WEB" and process.name: "backup-rotate"
```

**Related Events:** AUR-EVT-000001

## 2. AUR-ALERT-002 - Command Execution from CMS Plugin Directory

**Host:** ORION-WEB

**Timestamp:** 2025-07-18T08:36:55Z

**Expected Verdict:** True Positive

**Explanation:** The evidence shows the `nginx/php-fpm` web context launched `dash` with `sh -c id` from a CMS plugin directory. The combination of a web user, parent process `php-fpm8.2`, a plugin working directory, and command execution confirms suspicious activity.

**Recommended KQL:**

```kql
host.name: "ORION-WEB" and process.name: "dash"
```

**Related Events:** AUR-EVT-000003; AUR-EVT-000004; AUR-EVT-000005

## 3. AUR-ALERT-003 - Local Account Enumeration from Web Context

**Host:** ORION-WEB

**Timestamp:** 2025-07-18T08:41:55Z

**Expected Verdict:** True Positive

**Explanation:** The `nginx` user executed commands such as `cat /etc/passwd` and `ls -la /home/elena`. Enumerating local accounts and user directories from a web context is not normal application behavior, so the alert is confirmed.

**Recommended KQL:**

```kql
host.name: "ORION-WEB" and process.command_line: (*passwd* or */home/elena*)
```

**Related Events:** AUR-EVT-000006; AUR-EVT-000007

## 4. AUR-ALERT-004 - Suspicious Access to User SSH Material

**Host:** ORION-WEB

**Timestamp:** 2025-07-18T08:46:55Z

**Expected Verdict:** True Positive

**Explanation:** There is evidence of access to `/home/elena/.ssh`, including listing or reading SSH material from a web context. A process associated with `nginx` should not inspect local users' SSH keys or SSH directories, so this is a true positive.

**Recommended KQL:**

```kql
host.name: "ORION-WEB" and file.path: */home/elena/.ssh*
```

**Related Events:** AUR-EVT-000008; AUR-EVT-000009

## 5. AUR-ALERT-005 - Unusual Outbound Connection from Web Service

**Host:** ORION-WEB

**Timestamp:** 2025-07-18T08:50:55Z

**Expected Verdict:** True Positive

**Explanation:** `php-fpm8.2` made outbound connections to `10.10.22.45` after command execution on the web server. An outbound connection from a web process to a suspicious IP on unusual ports confirms the alert.

**Recommended KQL:**

```kql
host.name: "ORION-WEB" and destination.ip: "10.10.22.45"
```

**Related Events:** AUR-EVT-000010

## 6. AUR-ALERT-006 - Suspicious Command Execution by Build Service

**Host:** FORGE-CI

**Timestamp:** 2025-07-18T09:03:55Z

**Expected Verdict:** False Positive

**Explanation:** The command `df -k /opt/forgeci/workspace` was executed by `builder` as a normal CI service health check. There is no `/tmp` usage, no `sudo`, no credential access, no payload, and no suspicious command chain. This should be dismissed as a false positive.

**Recommended KQL:**

```kql
host.name: "FORGE-CI" and process.command_line: "df -k /opt/forgeci/workspace"
```

**Related Events:** AUR-EVT-000012

## 7. AUR-ALERT-007 - Suspicious Access to Shell History

**Host:** FORGE-CI

**Timestamp:** 2025-07-18T09:18:55Z

**Expected Verdict:** True Positive

**Explanation:** The `builder` user read `/home/builder/.bash_history` from an interactive shell. Shell history access may reveal commands, sensitive paths, or accidentally typed secrets, so the alert is confirmed.

**Recommended KQL:**

```kql
host.name: "FORGE-CI" and file.path: */.bash_history
```

**Related Events:** AUR-EVT-000014

## 8. AUR-ALERT-008 - Possible Local Privilege Escalation Discovery

**Host:** FORGE-CI

**Timestamp:** 2025-07-18T09:23:55Z

**Expected Verdict:** True Positive

**Explanation:** `builder` executed `sudo -l` from an interactive shell. This command is commonly used to discover available sudo privileges and, in this context, is part of local reconnaissance activity. It should be classified as a true positive.

**Recommended KQL:**

```kql
host.name: "FORGE-CI" and process.command_line: "sudo -l"
```

**Related Events:** AUR-EVT-000016

## 9. AUR-ALERT-009 - Executable Permission Added to Temporary File

**Host:** FORGE-CI

**Timestamp:** 2025-07-18T09:29:55Z

**Expected Verdict:** True Positive

**Explanation:** `builder` executed `chmod +x` on a file located in `/tmp`, and related activity appears afterward. Adding executable permissions to a temporary file is a strong sign of suspicious execution preparation.

**Recommended KQL:**

```kql
host.name: "FORGE-CI" and process.command_line: *chmod* and process.working_directory: "/tmp"
```

**Related Events:** AUR-EVT-000018

## 10. AUR-ALERT-010 - Multiple Outbound Connections by Package Service

**Host:** ATLAS-MAIL

**Timestamp:** 2025-07-18T09:42:55Z

**Expected Verdict:** False Positive

**Explanation:** The connections were made by `apt-helper` or `unattended-upgrade` to package mirrors over ports 80/443. There are no suspicious commands nearby, no unusual destinations, and no relationship to unauthorized access activity. This is normal update traffic.

**Recommended KQL:**

```kql
host.name: "ATLAS-MAIL" and process.name: ("apt-helper" or "unattended-upgrade")
```

**Related Events:** AUR-EVT-000020; AUR-EVT-000021; AUR-EVT-000022

## 11. AUR-ALERT-011 - Suspicious IMAP Authentication Failures

**Host:** ATLAS-MAIL

**Timestamp:** 2025-07-18T09:59:55Z

**Expected Verdict:** True Positive

**Explanation:** Multiple IMAP authentication failures are observed from `10.10.22.45` against port 993. Repeated attempts from the same IP against the mail service indicate suspicious authentication activity, so the alert is true.

**Recommended KQL:**

```kql
host.name: "ATLAS-MAIL" and destination.port: 993 and source.ip: "10.10.22.45"
```

**Related Events:** AUR-EVT-000024; AUR-EVT-000025; AUR-EVT-000026; AUR-EVT-000027; AUR-EVT-000028; AUR-EVT-000029

## 12. AUR-ALERT-012 - Automation Script Executed as Root

**Host:** ATLAS-MAIL

**Timestamp:** 2025-07-18T10:14:55Z

**Expected Verdict:** True Positive

**Explanation:** `root` executed `/home/mateo/.mail-sync.sh`, followed by child actions such as `tar` or `rm`. Root executing a script located in a user profile is anomalous and sufficient to confirm the alert.

**Recommended KQL:**

```kql
host.name: "ATLAS-MAIL" and process.command_line: */home/mateo/.mail-sync.sh*
```

**Related Events:** AUR-EVT-000030; AUR-EVT-000031

## 13. AUR-ALERT-013 - Possible Anonymous SMB Enumeration

**Host:** LYRA-FS

**Timestamp:** 2025-07-18T10:31:55Z

**Expected Verdict:** False Positive

**Explanation:** There is an anonymous SMB logon, but it is an isolated event. There is no follow-up share enumeration, remote execution, repeated failures, lateral movement, or relevant later activity. Without additional evidence, this is a false positive.

**Recommended KQL:**

```kql
host.name: "LYRA-FS" and user.name: "ANONYMOUS LOGON"
```

**Related Events:** AUR-EVT-000033

## 14. AUR-ALERT-014 - Possible SMB Password Spraying

**Host:** LYRA-FS

**Timestamp:** 2025-07-18T10:46:55Z

**Expected Verdict:** True Positive

**Explanation:** Several 4625 events with LogonType 3 appear from `10.10.22.45` against multiple SMB users. The combination of the same source, multiple users, and repeated failures matches a password spraying pattern.

**Recommended KQL:**

```kql
host.name: "LYRA-FS" and event.code: "4625" and source.ip: "10.10.22.45"
```

**Related Events:** AUR-EVT-000035; AUR-EVT-000036; AUR-EVT-000037; AUR-EVT-000038; AUR-EVT-000039; AUR-EVT-000040

## 15. AUR-ALERT-015 - Suspicious Access to PowerShell History

**Host:** VEGA-WS

**Timestamp:** 2025-07-18T11:03:55Z

**Expected Verdict:** True Positive

**Explanation:** PowerShell read `ConsoleHost_history.txt` and searched for password-related strings. Searching PowerShell history can reveal credentials or sensitive commands, so this should be treated as a true positive.

**Recommended KQL:**

```kql
host.name: "VEGA-WS" and process.command_line: *ConsoleHost_history.txt*
```

**Related Events:** AUR-EVT-000041

## 16. AUR-ALERT-016 - Privileged Account Login from Suspicious Source

**Host:** NOVA-ADM

**Timestamp:** 2025-07-18T11:19:55Z

**Expected Verdict:** True Positive

**Explanation:** A 4624 LogonType 10 sign-in for `Administrator` from `10.10.22.45` is observed, followed by special privilege assignment. A privileged RDP login from a suspicious source confirms the alert.

**Recommended KQL:**

```kql
host.name: "NOVA-ADM" and event.code: "4624" and winlog.event_data.LogonType: "10"
```

**Related Events:** AUR-EVT-000043; AUR-EVT-000044

## 17. AUR-ALERT-017 - Executable Created in User AppData Directory

**Host:** NOVA-ADM

**Timestamp:** 2025-07-18T11:25:55Z

**Expected Verdict:** True Positive

**Explanation:** PowerShell created `C:\Users\Administrator\AppData\Local\syncsvc.exe`. Creating an executable in AppData under an administrator profile, especially after a suspicious login, is clear evidence of anomalous activity.

**Recommended KQL:**

```kql
host.name: "NOVA-ADM" and file.path: *AppData\\Local\\syncsvc.exe
```

**Related Events:** AUR-EVT-000045; AUR-EVT-000046

## 18. AUR-ALERT-018 - Suspicious Scheduled Task Using User Profile Path

**Host:** NOVA-ADM

**Timestamp:** 2025-07-18T11:29:55Z

**Expected Verdict:** True Positive

**Explanation:** Event 4698 shows the creation of the scheduled task `\SystemSyncCheck`, pointing to `syncsvc.exe` inside the Administrator AppData directory. A scheduled task executing binaries from a user profile is suspicious and confirms persistence.

**Recommended KQL:**

```kql
host.name: "NOVA-ADM" and event.code: "4698" and winlog.event_data.TaskName: "\\SystemSyncCheck"
```

**Related Events:** AUR-EVT-000047

## 19. AUR-ALERT-019 - rundll32.exe Executing DLL with Unusual Arguments

**Host:** NOVA-ADM

**Timestamp:** 2025-07-18T11:46:55Z

**Expected Verdict:** False Positive

**Explanation:** `rundll32.exe` executed `shell32.dll` from `C:\Windows\System32` with `explorer.exe` as the parent process and normal COM-style arguments. There is no DLL in a suspicious path, no encoded PowerShell, and no associated payload. This is a false positive.

**Recommended KQL:**

```kql
host.name: "NOVA-ADM" and process.name: "rundll32.exe"
```

**Related Events:** AUR-EVT-000049

## 20. AUR-ALERT-020 - Suspicious Process Access to LSASS

**Host:** VEGA-WS

**Timestamp:** 2025-07-18T12:01:55Z

**Expected Verdict:** False Positive

**Explanation:** Access to `lsass.exe` was performed by `svchost.exe` running as `NT AUTHORITY\SYSTEM`, with `services.exe` as the parent process. There is no evidence of a dump, `mimikatz`, suspicious PowerShell, or `comsvcs.dll`. The activity fits normal system behavior.

**Recommended KQL:**

```kql
host.name: "VEGA-WS" and event.code: "10" and target.process.name: "lsass.exe"
```

**Related Events:** AUR-EVT-000051
