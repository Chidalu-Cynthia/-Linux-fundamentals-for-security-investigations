# Linux Fundamentals for Security Investigations

## Overview

This project documents hands-on Linux fundamentals and system investigation exercises carried out in an Ubuntu virtual machine.

The focus was on understanding how Linux organises its filesystem, manages users and permissions, runs processes and background services, schedules automated tasks, and records system activity through logs.

Rather than focusing only on command usage, these exercises explored what system information reveals and how it can support security investigations.

## Lab Environment

- **Operating System:** Ubuntu Linux
- **Environment:** Oracle VirtualBox
- **Tools and utilities:** Linux command line, `ps`, `systemctl`, `journalctl`, `timedatectl`, `cron`, and standard Linux account and permission utilities.

---

## 1. Linux Filesystem Hierarchy and Navigation

Started by exploring the Linux filesystem structure and understanding how directories are organised.

Inspected important locations, including:

| Directory or file | Purpose |
|---|---|
| `/` | Root of the entire filesystem hierarchy |
| `/home` | Home directories for regular users |
| `/root` | Home directory of the root account |
| `/etc` | System-wide configuration files |
| `/var` | Variable data, including logs and application state |
| `/usr/bin` | Common user commands and executables |
| `/usr/sbin` | System administration utilities |
| `/usr/lib` | Libraries and supporting program files |
| `/tmp` | Temporary files |

Also examined important system files under `/etc`, including:

- `/etc/passwd`
- `/etc/shadow`
- `/etc/group`
- `/etc/sudoers`
- `/etc/hostname`
- `/etc/hosts`
- `/etc/ssh`

### Navigation commands explored

```bash
pwd
cd /
cd ..
cd -
ls
ls -l
ls -R
```

Also practised navigating directly to locations using absolute paths, for example:

```bash
cd /home/candy/Documents
```

**What this demonstrated:** Understanding the filesystem hierarchy makes it easier to locate configuration files, user information, executables, application data, and system logs during an investigation.

---

## 2. User, Group, and Account Investigation

Examined how Linux stores user and group information and how identities are represented internally.

Files and commands explored:

```bash
cat /etc/passwd
cat /etc/group
getent passwd
getent group
id
```

Also examined `/etc/shadow` to understand where Linux stores password-related account information, including password hashes and account-related fields. The file's restricted access is an important part of its security design.

### UID and GID

Studied the difference between:

- **UID:** User ID assigned to a Linux account.
- **GID:** Group ID identifying a Linux group.
- **Primary group:** The main group associated with a user.
- **Supplementary groups:** Additional groups that can grant access to resources.

The `id` command was used to inspect the current account's UID, primary GID, and supplementary group memberships.

**Security relevance:** Account and group enumeration helps identify who exists on a system, how identities are assigned, and which group memberships may provide access or elevated privileges.

---

## 3. Linux Processes and Process Investigation

Used the process listing utility to inspect running processes and understand how Linux represents active programs.

```bash
ps aux
```

Examined the process information returned, including:

- User associated with a process.
- Process ID (PID).
- CPU and memory usage.
- Process execution details.
- Commands associated with running processes.

**Security relevance:** Process inspection is useful when investigating unexpected activity, identifying resource-intensive processes, and understanding which programs are currently executing under particular accounts.

---

## 4. Linux File and Directory Permissions

Explored Linux permission models, file ownership, and how access is controlled.

The three basic permission types were examined:

| Permission | Files | Directories |
|---|---|---|
| Read (`r`) | View file contents | List directory entries |
| Write (`w`) | Modify file contents | Create, delete, or rename entries, subject to other restrictions |
| Execute (`x`) | Execute a file when applicable | Traverse or search the directory |

An important distinction explored was that directory permissions do not simply behave like file permissions. For example, reading a directory does not automatically grant permission to read the contents of every file inside it. Directory traversal also requires execute permission on the relevant path components.

### Permission management commands

```bash
chmod
chown
chgrp
umask
stat
```

Practised symbolic permission operations using:

- `+` to add permissions.
- `-` to remove permissions.
- `=` to assign an exact permission set.

Also explored changing file ownership and group ownership, and inspecting file metadata with `stat`.

A test file named `security-notes.txt` was inspected and showed permission mode `0600`, with the current user as its owner and group.

### Understanding umask

Studied how `umask` influences the default permissions assigned when new files and directories are created.

The key distinction explored was that `umask` does not directly change permissions on existing files. Instead, it removes permissions from the defaults used when new filesystem objects are created.

**Security relevance:** Incorrect permissions and ownership can expose sensitive files or allow unauthorised modification. Understanding the difference between file and directory permissions is essential when reviewing access.

---

## 5. Special Linux Permissions: SUID, SGID, and Sticky Bit

Investigated the three special permission bits and how they affect executable files and directories.

| Special permission | Numeric value | Main purpose |
|---|---:|---|
| SUID (Set User ID) | `4` | Allows an executable to run with the file owner's effective privileges |
| SGID (Set Group ID) | `2` | Allows an executable to run with the file group's effective privileges; on directories, supports group inheritance |
| Sticky bit | `1` | Restricts deletion or renaming of entries in shared directories |

Examined how these permissions appear in `ls -l` output and how lowercase and uppercase representations differ.

### Lowercase and uppercase permission indicators

- `s` in the owner's execute position indicates SUID is set and the owner execute bit is enabled.
- `S` in the owner's execute position indicates SUID is set but the owner execute bit is disabled.
- `s` in the group's execute position indicates SGID is set and the group execute bit is enabled.
- `S` in the group's execute position indicates SGID is set but the group execute bit is disabled.
- `t` in the final permission position indicates the sticky bit is set and the others execute bit is enabled.
- `T` indicates the sticky bit is set but the others execute bit is disabled.

### Practical inspection

Inspected the permissions and ownership of:

```bash
ls -l /usr/bin/passwd
```

Observed:

```text
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```

This demonstrated a root-owned executable with SUID enabled.

Also explored how special permission values can be combined with ordinary permission values, including examples such as:

- `4755` — SUID.
- `2755` — SGID.
- `1777` — sticky bit.

**Security relevance:** Special permissions can provide legitimate functionality, but incorrectly configured privileged executables can create privilege-escalation risks. Identifying these permissions is an important part of Linux security review.

---

## 6. Services, systemd, and Background Processes

Explored how Linux manages services and background processes.

Used `systemctl` to inspect service states and understand how systemd manages services.

```bash
systemctl status ssh
systemctl status ssh.socket
```

Studied the distinction between a service and a socket unit during the SSH investigation:

- A service unit manages the actual service process.
- A socket unit can listen for incoming connections and activate its associated service when required.

Also studied systemd and the role of daemons: background processes that provide services or perform system tasks without requiring a user to initiate each operation manually.

Further explored how system services are managed and monitored through systemd.

**Security relevance:** Investigating services and background processes helps establish what is running, which services are enabled or active, and whether system behaviour is expected.

---

## 7. Cron Daemon and Scheduled Task Investigation

Explored cron as a time-based job scheduler and examined how Linux handles automated tasks.

Checked the current user's scheduled tasks:

```bash
crontab -l
```

The command returned:

```text
no crontab for candy
```

Then inspected system-wide scheduled task locations:

```bash
ls -lah /etc/cron.d/ /etc/cron.daily/ /etc/cron.hourly/ /etc/cron.weekly/
```

Studied the role of the cron daemon and the difference between a user's crontab and system-wide scheduled jobs.

**Security relevance:** Scheduled tasks can support routine maintenance and automation, but they can also be abused to maintain persistence. Reviewing user and system-wide scheduled tasks is therefore useful during security investigations.

---

## 8. System Log Investigation with journalctl

Used the systemd journal to investigate system activity, warnings, and kernel messages.

Commands explored:

```bash
journalctl
journalctl --since "..."
journalctl --until "..."
journalctl -o short-precise
```

Practised filtering journal entries by time range and using precise timestamp output to examine events in chronological order.

The investigation included reviewing:

- System messages.
- Service-related events.
- Warnings and errors.
- Kernel messages.
- Events around specific timestamps.

### Kernel Log Investigation: RCU CPU Stall

One of the practical investigations involved a kernel RCU CPU stall message.

Rather than stopping at the initial warning, the investigation went further by examining related kernel messages and surrounding system activity.

This included reviewing related CPU scheduling messages and time-synchronisation information to understand the wider context around the reported stall.

**Security and operational relevance:** Kernel messages can reveal problems that are not immediately visible through ordinary application output. Correlating events around a timestamp helps build a more useful picture of system behaviour and supports troubleshooting and incident investigation.

---

## 9. Key Skills Practised

The exercises developed practical familiarity with:

- Navigating the Linux filesystem and understanding its hierarchy.
- Locating important configuration and account files.
- Examining users, groups, UIDs, GIDs, and account information.
- Understanding file ownership and permission operations.
- Differentiating file permissions from directory permissions.
- Understanding `umask` and default file permissions.
- Identifying and interpreting SUID, SGID, and sticky-bit permissions.
- Inspecting running processes with `ps aux`.
- Examining services and background processes with `systemctl`.
- Understanding systemd and daemon behaviour.
- Reviewing cron jobs and system-wide scheduled tasks.
- Filtering and analysing system logs with `journalctl`.
- Investigating kernel warnings, including an RCU CPU stall.

## Tools and Technologies

- Ubuntu Linux
- Oracle VirtualBox
- Linux command-line utilities
- `ps`
- `chmod`, `chown`, `chgrp`, `umask`, `stat`
- `systemctl` and systemd
- Cron
- `journalctl`
- `timedatectl`

