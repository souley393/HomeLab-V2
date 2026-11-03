# DC01 Network Profile Recovery

**Windows Server 2022 · Active Directory · PowerShell · Task Scheduler**

DC01 started with `Unidentified network / Public` instead of recognizing its `lab.local` domain network. A conditional PowerShell recovery script, launched by a delayed startup task, restored `DomainAuthenticated` without a manual adapter restart during the recorded reboot test.

**Status:** Automated workaround verified on November 2, 2026. The underlying startup timing issue remains a hypothesis, not a confirmed root cause or permanent fix.

## Lab context

| Component | Configuration |
|---|---|
| Server | DC01, Windows Server 2022 |
| Domain | `lab.local` |
| Services checked | DNS, AD DS (`NTDS`), Netlogon |
| Network | VMware VMnet1, host-only |
| Adapter | `Ethernet0` |
| Addressing | Static IPv4; existing DNS and blank gateway retained |
| Recovery script on DC01 | `C:\LabScripts\DC01-NetworkRecovery.ps1` |
| Recovery log on DC01 | `C:\LabScripts\NetworkRecovery.log` |

This case study documents the existing lab configuration, it is not a general DNS or gateway configuration recommendation.

## Problem and investigation

After reboot, user-supplied PowerShell output showed:

```text
Name                 NetworkCategory
----                 ---------------
Unidentified network Public
```

Restarting the adapter after services became available restored domain identification. This supported a working hypothesis that startup ordering or network identification timing contributed to the behavior. No event trace or dependency analysis established the exact cause.

The investigation progressed from a healthy-profile test to manual recovery and then an automatic reboot test:

1. The script passed a PowerShell parser check reported in the troubleshooting conversation.
2. With an existing domain profile, the script logged that no action was needed.
3. After reboot produced a Public profile, a manual script run restored `DomainAuthenticated`.
4. A startup task with a two-minute delay was configured and its saved settings inspected.
5. Following another reboot, the user reported recovery without manually restarting Ethernet0; task output, recovery logs, and the final profile supported that result.

The three included screenshots capture final verification. The original Public state and task configuration are supported by user-supplied text in the troubleshooting record, not by additional screenshots in this package.

## Conditional recovery design

The recovery script described in the source conversation:

1. Logs the start of a check and reads the profile for `Ethernet0`.
2. Exits successfully without restarting the adapter if it is already `DomainAuthenticated`.
3. Checks that DNS, NTDS, and Netlogon are running and that a DNS SRV lookup for `_ldap._tcp.dc._msdcs.lab.local` returns the expected `dc01.lab.local` target. The lookup uses the lab DC's DNS address.
4. Makes up to 12 readiness attempts, sleeping 10 seconds between unsuccessful checks; if readiness fails, logs the failure and skips the restart.
5. Rechecks the profile, then restarts `Ethernet0` once if recovery is still needed.
6. Waits 15 seconds, logs the resulting category, and returns success only if the category is `DomainAuthenticated`; failed recovery returns a nonzero exit code.

These readiness checks are prerequisites for this workaround, not a comprehensive AD health assessment. The implementation targets any non-domain profile rather than only the literal `Public` category.

The script itself is not included as a deployable artifact: the original file on DC01 was not exported for this package. Its behavior is documented from the recorded script and test results. No recovery commands were executed while preparing this documentation.

## Scheduled task

| Setting | Recorded value |
|---|---|
| Task name | `DC01-NetworkRecovery` |
| Saved state | `Ready` |
| Trigger | At startup (`MSFT_TaskBootTrigger`) |
| Delay | `PT2M` (two minutes) |
| Account | `SYSTEM` |
| Privileges | Highest, as configured in the recorded registration command |
| Program | `powershell.exe` |
| Arguments | `-NoProfile -NonInteractive -ExecutionPolicy Bypass -File "C:\LabScripts\DC01-NetworkRecovery.ps1"` |

The delay allows initialization time before the conditional readiness checks. `ExecutionPolicy Bypass` is recorded here for fidelity to the lab setup. Because this task runs a script as SYSTEM, modification rights to the script and its directory matter.

An adapter restart briefly interrupts networking. The original tests used the VMware console. This lab-specific workaround should be reviewed and tested before reuse elsewhere.

## Verified results

All times below are displayed DC01 times on **2026-11-02**. The screenshots do not establish the server's timezone or clock synchronization; no timezone conversion has been applied.

| Time | Evidence |
|---|---|
| 01:26:51 | Healthy-profile test: `DomainAuthenticated already active. No action needed.` |
| 01:35:35 | Manual recovery check started |
| 01:35:36 | Adapter restart logged |
| 01:35:52 | Manual recovery logged `DomainAuthenticated` |
| 22:33:33 | Task `LastRunTime`; `LastTaskResult = 0` |
| 22:33:57 | Latest recovery check started; domain profile not detected |
| 22:33:58 | Automatic adapter restart logged |
| 22:34:13 | Recovery logged `DomainAuthenticated` |

The latest logged check took **16 seconds** from its first message to the final category, with **15 seconds** between the restart message and the final category. This is not the total boot-to-recovery duration.

The task's displayed last-run time precedes the first script log entry by 24 seconds. The available evidence does not explain that gap. `LastTaskResult = 0` supports successful task completion, while the log and profile screenshot provide the separate evidence of domain identification. The screenshots are separate observations, not a continuous execution trace.

### Final network profile

The captured command returns `lab.local / DomainAuthenticated`:

![PowerShell shows lab.local with the DomainAuthenticated network category](evidence/Get-NetConnectionProfile.png)

### Scheduled task result

The captured task query shows `11/2/2026 10:33:33 PM` and result `0`:

![DC01-NetworkRecovery last run time and LastTaskResult of zero](evidence/LastTaskResult-0.png)

### Recovery log

The captured log shows both the healthy-profile no-op and successful recovery runs:

![Recovery log showing conditional checks, adapter restart, and DomainAuthenticated result](evidence/NetworkRecovery-log.png)

## Read-only verification commands

These commands reproduce the types of checks used in the case; they do not install or run the recovery script:

```powershell
Get-NetConnectionProfile | Select-Object Name, NetworkCategory

Get-ScheduledTask -TaskName "DC01-NetworkRecovery" |
    Select-Object TaskName, State,
        @{Name="Trigger";Expression={$_.Triggers[0].CimClass.CimClassName}},
        @{Name="Delay";Expression={$_.Triggers[0].Delay}},
        @{Name="RunAs";Expression={$_.Principal.UserId}}

Get-ScheduledTaskInfo -TaskName "DC01-NetworkRecovery" |
    Select-Object LastRunTime, LastTaskResult

Get-Content "C:\LabScripts\NetworkRecovery.log" -Tail 10
```

## Evidence and privacy review

The three original screenshots were visually reviewed and copied without image edits. `LastTaskResult = 0.png` was renamed to `LastTaskResult-0.png` for simpler repository links.

Visible information includes the lab domain, task and adapter names, timestamps, the local `Administrator` account name, and local script/log paths. No passwords, API keys, tokens, email addresses, or public IP addresses were visible. These retained identifiers provide case-study context and reveal limited internal lab information. The images do not show private IP addresses; the exact private address used by the script has been omitted from this README because it is unnecessary to explain the result.

This is a review of visible screenshot content, not a forensic metadata audit or a security review of an exported script. No redactions were needed for the visible content.

## Lessons learned and limits

- Test the no-op path as well as the recovery path before enabling startup automation.
- Gate a disruptive action on relevant service and DNS readiness, and recheck the profile before restarting the adapter.
- Combine task exit status, application logs, and observed network state to validate the outcome.
- Preserve timestamps and distinguish script duration from startup delay and total boot time.
- A successful adapter restart can mitigate a symptom without proving its underlying cause.

The evidence supports the recorded lab recovery and healthy-profile test. It does not establish reliability across many reboots, all startup conditions, or other environments. Further investigation would require startup event correlation and repeated controlled tests.

## Package contents

```text
troubleshooting/
└── dc01-network-profile-recovery/
    ├── README.md
    └── evidence/
        ├── Get-NetConnectionProfile.png
        ├── LastTaskResult-0.png
        └── NetworkRecovery-log.png
```

Prepared from the Home Lab Blueprint Documentation troubleshooting record and its three final evidence screenshots. This package is intended for local review and manual addition to a repository; nothing was pushed or changed remotely.
