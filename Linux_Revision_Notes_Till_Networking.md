# Linux Administration Notes --- Revision Master Notes

> **Purpose:** These notes are designed for spaced recall. Read them
> from top to bottom when something fades. The focus is practical Linux
> administration for **Linux → OpenStack → DevOps** work.
>
> **Learning level:** Medium depth --- concepts are explained enough to
> build reasoning without drowning in unnecessary academic detail.
>
> **Important:** Topics marked **\[REFERENCE / NOT YET STUDIED\]** are
> included for future understanding and should not be treated as topics
> already completed.

------------------------------------------------------------------------

# 0. How to Use These Notes

For each topic, remember this pattern:

1.  **Why does it exist?**
2.  **What is it?**
3.  **How does it work?**
4.  **What commands do I use?**
5.  **What would I check in production?**
6.  **What should I never do blindly?**

When revising, try to explain the concept before looking at the command.

------------------------------------------------------------------------

# Day 1 --- Linux Fundamentals

## 1. What is Linux?

Linux is an operating-system kernel. A complete Linux operating system
is usually built from the Linux kernel plus userspace tools, libraries,
services, package management, and applications.

For our infrastructure work, think:

``` text
Hardware
   ↓
Linux Kernel
   ↓
System services / processes
   ↓
Applications
```

The kernel manages important resources such as:

-   CPU
-   RAM
-   processes
-   devices
-   filesystems
-   networking
-   permissions

### Where will I use this?

When troubleshooting a cloud server, almost every problem eventually
touches one of these layers.

------------------------------------------------------------------------

# Day 2 --- Linux Filesystem & Navigation

## 2. Filesystem Mental Model

Linux represents almost everything through a filesystem hierarchy.

Important directories:

``` text
/
├── /etc       Configuration
├── /var       Variable data, logs, application data
├── /home      User home directories
├── /tmp       Temporary files
├── /usr       Userland programs/libraries
├── /opt       Optional software
├── /dev       Device files
├── /proc      Process/kernel information
├── /sys       Kernel/device information
└── /boot      Boot-related files
```

Do not memorize every directory. Know the ones an administrator actually
visits.

------------------------------------------------------------------------

## 3. pwd

``` bash
pwd
```

### Purpose

Shows the current working directory.

Example:

``` text
/home/prabhakar
```

### Scenario

You are unsure where you currently are before editing or inspecting
something.

``` bash
pwd
```

------------------------------------------------------------------------

## 4. ls

``` bash
ls
ls -l
ls -a
ls -lah
```

### Common meanings

-   `ls` → list directory contents
-   `-l` → long format
-   `-a` → include hidden files
-   `-h` → human-readable sizes

### Scenario

Check permissions, ownership, size, and filenames:

``` bash
ls -lah
```

------------------------------------------------------------------------

## 5. cd

``` bash
cd /etc
cd ..
cd -
cd ~
```

### Important recall

``` text
cd ..  → parent directory
cd -   → previous working directory
cd ~   → user's home directory
```

### Scenario

You moved from `/etc` to `/var/log` and want to return to `/etc`:

``` bash
cd -
```

------------------------------------------------------------------------

# Day 3 --- Creating & Managing Files

## 6. touch

``` bash
touch file.txt
```

Creates an empty file if it does not exist.

It can also update timestamps of an existing file.

------------------------------------------------------------------------

## 7. mkdir

``` bash
mkdir test
mkdir -p /tmp/a/b/c
```

`-p` creates missing parent directories.

Scenario:

``` bash
mkdir -p /opt/myapp/config
```

------------------------------------------------------------------------

## 8. cp

``` bash
cp source.txt destination.txt
cp -r source_dir destination_dir
```

`-r` is used for recursive directory copying.

------------------------------------------------------------------------

## 9. mv

``` bash
mv old.txt new.txt
mv file.txt /tmp/
```

Used to move or rename.

------------------------------------------------------------------------

## 10. rm

``` bash
rm file.txt
rm -r directory
```

### Production warning

`rm` changes/deletes data.

Never casually run:

``` bash
rm -rf
```

on production.

Before deletion, verify:

``` text
What am I deleting?
Where am I?
Why am I deleting it?
Is it production?
Do I have approval?
```

------------------------------------------------------------------------

# Day 4 --- Searching: find & grep

## 11. find

`find` searches the filesystem for objects such as files/directories.

Example:

``` bash
find /home -name "file.txt"
```

Meaning:

``` text
Start at /home
   ↓
Search recursively
   ↓
Look for an object named file.txt
```

### Scenario

You know a configuration file's name but don't know where it is:

``` bash
find /etc -name "nginx.conf"
```

### Key mental model

> **find → searches filesystem objects.**

------------------------------------------------------------------------

## 12. grep

`grep` searches text.

Example:

``` bash
grep "password" config.conf
```

### Scenario

You know the file but want to find a particular word:

``` bash
grep "server" nginx.conf
```

### Key mental model

> **grep → searches text/content.**

### find vs grep

``` text
Need to find a FILE?
        ↓
      find

Need to find TEXT?
        ↓
      grep
```

------------------------------------------------------------------------

# Day 5 --- Pipes

## 13. Pipe \|

Example:

``` bash
ps -ef | grep ssh
```

### Internal mental model

``` text
ps -ef
  ↓
produces output
  ↓
pipe |
  ↓
grep receives output
  ↓
search for "ssh"
  ↓
matching lines
```

A pipe connects the output of one command to the input of another.

### Scenario

You have hundreds of processes and want only SSH-related lines:

``` bash
ps -ef | grep ssh
```

------------------------------------------------------------------------

# Day 6 --- Permissions

## 14. Permission Model

Linux permissions normally describe:

``` text
Owner
Group
Others
```

And common permissions are:

``` text
r = read
w = write
x = execute
```

Example:

``` text
-rwxr-xr--
```

Break it down:

``` text
-   rwx   r-x   r--
    │      │      │
  owner  group  others
```

------------------------------------------------------------------------

## 15. Numeric Permissions

Values:

``` text
r = 4
w = 2
x = 1
```

Therefore:

``` text
7 = rwx
6 = rw-
5 = r-x
4 = r--
0 = ---
```

Example:

``` text
754
```

means:

``` text
Owner  = rwx = 7
Group  = r-x = 5
Others = r-- = 4
```

------------------------------------------------------------------------

## 16. chmod

``` bash
chmod 755 script.sh
```

Changes permissions.

### Production warning

`chmod` modifies system state.

Do not blindly run broad recursive permission changes such as:

``` bash
chmod -R ...
```

on production.

------------------------------------------------------------------------

## 17. chown

``` bash
chown user file.txt
chown user:group file.txt
```

Changes ownership.

### Production warning

Ownership changes can break applications. Verify before changing.

------------------------------------------------------------------------

# Day 7 --- Users & Groups

## 18. whoami

``` bash
whoami
```

Shows the effective/current username.

Scenario:

You SSH into a server and want to confirm which account you are using.

------------------------------------------------------------------------

## 19. id

``` bash
id
```

Shows identity information such as:

-   UID
-   GID
-   supplementary groups

Example conceptually:

``` text
uid=1000(user)
gid=1000(user)
groups=1000(user),27(sudo)
```

### Recall

``` text
whoami → Who am I?
id     → What are my UID/GID/groups?
```

------------------------------------------------------------------------

# Day 8 --- Cron Basics

## 20. What is Cron?

Cron is used to execute commands/jobs automatically according to a
schedule.

Examples of real uses:

-   backups
-   cleanup
-   reports
-   maintenance jobs
-   periodic scripts

The important idea:

``` text
Time schedule
     ↓
cron
     ↓
command/script
```

Do not treat cron as a replacement for every modern service scheduler.
It is still common and important for administration.

------------------------------------------------------------------------

# Day 9 --- Program vs Process

## 21. Program

A program is a stored executable/code/application on disk.

It is not necessarily running.

Example:

``` text
python application.py
```

The Python program/script exists as data/code before execution.

------------------------------------------------------------------------

## 22. Process

A process is a running instance of a program.

Mental model:

``` text
Program on disk
      ↓ execute
Running process
      ↓
PID assigned
```

Example:

``` text
python app.py
```

can create a running Python process.

------------------------------------------------------------------------

# Day 10 --- PID & PPID

## 23. PID

PID = Process ID.

Linux assigns a process ID to a running process.

Example:

``` text
PID 4300
```

can identify one process.

------------------------------------------------------------------------

## 24. PPID

PPID = Parent Process ID.

It identifies the process that created/spawned the current process.

Example:

``` text
bash
  ↓
python
  ↓
sleep
```

Conceptually:

``` text
bash PID   = 2000
python PID = 3000
sleep PID  = 4000

python PPID = 2000
sleep PPID  = 3000
```

### Critical correction

PPID has **nothing to do with directories**.

The parent of a process is another process.

------------------------------------------------------------------------

# Day 11 --- ps

## 25. ps

`ps` displays process information.

Common command:

``` bash
ps -ef
```

### Meaning

-   `-e` → show all processes
-   `-f` → full-format listing

### Scenario

You need a snapshot of currently running processes.

``` bash
ps -ef
```

------------------------------------------------------------------------

# Day 12 --- Jobs, fg & bg

## 26. Shell Jobs

A shell job is a process/job managed by the current shell's job-control
system.

Example:

``` bash
sleep 500 &
```

The `&` asks the shell to run it in the background.

You may see:

``` text
[1] 4300
```

Here:

``` text
1    = shell Job ID
4300 = PID
```

### Important

A job is **not a special kind of mini-process**.

It is a shell-level concept for managing jobs/processes.

------------------------------------------------------------------------

## 27. jobs

``` bash
jobs
```

Shows jobs managed by the current shell.

------------------------------------------------------------------------

## 28. fg

``` bash
fg %1
```

Brings job 1 to the foreground.

------------------------------------------------------------------------

## 29. bg

``` bash
bg %1
```

Continues a stopped job in the background.

------------------------------------------------------------------------

# Day 13 --- kill, Signals & Process Control

## 30. kill PID

``` bash
kill 4300
```

By default, `kill` sends SIGTERM.

SIGTERM asks the process to terminate gracefully.

The application may:

-   clean up
-   save state
-   close files
-   release resources
-   exit

### Production thinking

Prefer graceful termination when appropriate.

------------------------------------------------------------------------

## 31. kill -9

``` bash
kill -9 4300
```

Sends SIGKILL.

The kernel terminates the process without giving it an opportunity to
handle SIGTERM-style graceful cleanup.

### Production warning

Do not use `kill -9` as your first response.

Use it only when justified.

------------------------------------------------------------------------

# Day 14 --- top & htop

## 32. top

``` bash
top
```

Interactive process/system monitoring.

Useful for observing:

-   CPU
-   memory
-   load average
-   processes
-   process IDs

### CPU investigation mindset

If a process is using 100% CPU:

``` text
Observe
  ↓
Identify PID
  ↓
Understand process
  ↓
Check whether usage persists
  ↓
Check logs/context
  ↓
Decide action
```

Do not jump immediately to `kill`.

------------------------------------------------------------------------

## 33. Load Average

Load average is not simply "CPU percentage."

It represents the average number of tasks that are runnable or waiting
for certain system resources, including CPU and uninterruptible I/O
states.

Typical `top` output:

``` text
load average: 0.50, 0.80, 1.20
```

Usually:

``` text
1 min   5 min   15 min
```

A falling sequence generally indicates load has been decreasing over
those periods.

### Important

Interpret load relative to the number of CPU cores.

A load of `4` means something very different on:

``` text
2 CPU cores
```

versus:

``` text
16 CPU cores
```

------------------------------------------------------------------------

# Day 15 --- systemd & systemctl

## 34. What is systemd?

On modern Linux distributions, systemd is commonly the init/system and
service manager.

It can manage:

-   services
-   startup
-   dependencies
-   service states
-   logging integration
-   other system units

Mental model:

``` text
systemd
   ↓
service management
   ↓
nginx / ssh / docker / ...
```

------------------------------------------------------------------------

## 35. systemctl status

``` bash
systemctl status nginx
```

Shows the service state and recent information.

### First production check

When a service appears unavailable:

``` bash
systemctl status <service>
```

This is usually a useful first inspection.

------------------------------------------------------------------------

## 36. start vs enable

``` bash
systemctl start nginx
```

Starts the service **now**.

``` bash
systemctl enable nginx
```

Configures it to start automatically according to the system's boot
configuration.

### Important

These are different concepts:

``` text
start  = now
enable = future boot/startup behavior
```

------------------------------------------------------------------------

## 37. stop

``` bash
systemctl stop nginx
```

Stops the service.

⚠️ This changes service state.

Never do this on production without a reason/authorization.

------------------------------------------------------------------------

## 38. restart

``` bash
systemctl restart nginx
```

Stops/restarts the service.

Potentially causes an interruption.

⚠️ Treat as a production change.

------------------------------------------------------------------------

## 39. reload

``` bash
systemctl reload nginx
```

Asks a service to reload configuration without a full service restart,
if that service supports reload.

Not every service supports reload in the same way.

### Mental model

``` text
restart → service restarts
reload  → service remains running while configuration is re-read
```

------------------------------------------------------------------------

# Day 16 --- journalctl

## 40. Linux/systemd Journal

`journalctl` reads logs collected by the systemd journal.

------------------------------------------------------------------------

## 41. journalctl

``` bash
journalctl
```

Shows journal entries.

------------------------------------------------------------------------

## 42. Service-specific logs

``` bash
journalctl -u ssh
```

`-u` filters by systemd unit.

This is much more focused than dumping unrelated logs.

------------------------------------------------------------------------

## 43. Follow Logs

``` bash
journalctl -f
```

Follows new log entries as they arrive.

Useful when reproducing a problem and watching what gets logged.

------------------------------------------------------------------------

## 44. Recent logs

``` bash
journalctl -n 50
```

Shows the most recent 50 entries.

------------------------------------------------------------------------

## 45. Time-based logs

``` bash
journalctl --since "1 hour ago"
```

Useful for narrowing an incident to the relevant period.

------------------------------------------------------------------------

## 46. Troubleshooting Example

If SSH service is failing:

``` text
systemctl status ssh
        ↓
journalctl -u ssh
        ↓
identify error
        ↓
investigate dependency/config/network issue
        ↓
make change only when justified
        ↓
verify
```

Do not restart blindly.

------------------------------------------------------------------------

# Day 17 --- pstree

## 47. pstree

``` bash
pstree
```

Shows processes in a tree/hierarchy.

``` bash
pstree -p
```

Includes PIDs.

This is useful because process relationships are easier to understand
visually.

Example:

``` text
systemd
 └─ sshd
     └─ sshd
         └─ bash
             └─ python
```

------------------------------------------------------------------------

# Day 18 --- SSH

## 48. SSH Client vs sshd

SSH client:

``` bash
ssh user@server
```

runs on the machine initiating the connection.

`sshd` is the SSH server daemon running on the target machine.

Mental model:

``` text
Your terminal
    ↓
ssh client
    ↓ network
remote server
    ↓
sshd
    ↓
authenticated session
    ↓
shell such as bash
```

------------------------------------------------------------------------

## 49. SSH Process Model

A simplified conceptual tree can look like:

``` text
systemd
  └─ sshd
      └─ sshd
          └─ bash
              └─ command
```

The exact process structure can vary by OpenSSH/system configuration.

------------------------------------------------------------------------

# Day 19 --- Basic Production Troubleshooting

## 50. Golden Troubleshooting Method

Never start with "what command can fix this?"

Start with:

``` text
What is the symptom?
        ↓
What is the scope?
        ↓
What evidence do I need?
        ↓
Read-only checks
        ↓
Form hypothesis
        ↓
Verify hypothesis
        ↓
Smallest justified change
        ↓
Verify result
```

------------------------------------------------------------------------

## 51. Example --- SSH Not Working

### From a remote client

First establish the symptom and scope.

Possible checks may include:

``` bash
ping <server-ip>
```

Then inspect the target server:

``` bash
systemctl status ssh
```

Then:

``` bash
journalctl -u ssh
```

Then investigate:

-   Is SSH listening?
-   Is the expected port reachable?
-   Is the configuration valid?
-   Is a firewall/security control involved?
-   Did the problem begin after a known change?

Do not assume ping failure means SSH failure; ICMP and TCP are
different.

------------------------------------------------------------------------

## 52. Example --- Service Failed

``` bash
systemctl status <service>
```

Then:

``` bash
journalctl -u <service>
```

Then inspect the evidence.

Only after identifying the cause should you consider a change such as
restart.

------------------------------------------------------------------------

# Day 20 --- Linux Boot System \[REFERENCE / NOT YET STUDIED AS A LESSON\]

This section is included because boot flow is important for Linux
administration, but it should be treated as a **reference foundation**,
not as a topic you have already completed in our roadmap.

## 53. High-Level Boot Flow

A simplified Linux boot sequence:

``` text
Power On
   ↓
Firmware
BIOS / UEFI
   ↓
Bootloader
GRUB
   ↓
Linux Kernel
   ↓
initramfs / early userspace
   ↓
systemd
   ↓
system targets / services
   ↓
Login
```

------------------------------------------------------------------------

## 54. Firmware

The firmware initializes hardware and decides how the system should
boot.

Common environments:

-   BIOS
-   UEFI

------------------------------------------------------------------------

## 55. Bootloader

A common Linux bootloader is GRUB.

Its job includes selecting/loading the Linux kernel and relevant boot
parameters.

Conceptually:

``` text
Firmware
   ↓
GRUB
   ↓
Kernel
```

------------------------------------------------------------------------

## 56. Kernel

The kernel is loaded into memory.

It initializes core operating-system functionality and hardware
interaction.

It then hands system startup to userspace.

------------------------------------------------------------------------

## 57. initramfs

initramfs is an early userspace environment used during boot.

It can provide drivers/tools needed to access the real root filesystem
and perform early initialization.

------------------------------------------------------------------------

## 58. systemd

On systems using systemd, systemd becomes PID 1.

You can think:

``` text
PID 1
 ↓
systemd
 ↓
services/targets
```

This connects directly to what you already learned about `systemctl`.

------------------------------------------------------------------------

## 59. Boot Troubleshooting Mental Model

If a server fails to boot, don't randomly modify boot files.

Think by layer:

``` text
Firmware
   ↓
Bootloader
   ↓
Kernel
   ↓
initramfs
   ↓
systemd
   ↓
service
   ↓
application
```

Identify **which layer failed** before attempting a fix.

------------------------------------------------------------------------

# Production Safety Rules

For real company systems:

## 🟢 Read-only examples

``` bash
hostname
whoami
id
pwd
ps -ef
top
free -h
df -h
ip addr
ip route
systemctl status <service>
journalctl -u <service>
ss -lntup
```

These are generally inspection commands, although
privileges/implementation can vary.

## ⚠️ Commands that modify state

``` bash
chmod
chown
rm
mv
cp
systemctl start
systemctl stop
systemctl restart
systemctl enable
```

Always understand the impact first.

## 🔴 Potentially dangerous

Examples include:

``` bash
rm -rf ...
kill -9 ...
reboot
shutdown
```

Never use these casually in production.

------------------------------------------------------------------------

# Linux Recall Cheat Sheet

``` text
pwd       → where am I?
ls        → what's here?
cd        → move
find      → find filesystem objects
grep      → find text
|         → connect command output to command input

whoami    → current/effective user
id        → UID/GID/groups

chmod     → permissions
chown     → ownership

ps        → process snapshot
top       → live process/system view
PID       → process ID
PPID      → parent process ID

jobs      → shell-managed jobs
fg        → foreground job
bg        → background job
kill      → signal a process
kill -9   → SIGKILL

systemctl → service/system management
journalctl→ systemd journal/logs
pstree    → process hierarchy

ssh       → SSH client
sshd      → SSH server daemon
```

------------------------------------------------------------------------

# Final Mental Model

When you're on a Linux server, think in layers:

``` text
User
 ↓
Shell
 ↓
Process
 ↓
Service
 ↓
systemd
 ↓
Kernel
 ↓
Hardware / Network / Storage
```

This mental model becomes extremely important when we later connect
Linux to OpenStack.

------------------------------------------------------------------------

# What We Have Learned So Far

The completed learning path is:

``` text
Linux Basics
   ↓
Filesystem
   ↓
Files & Directories
   ↓
Searching
   ↓
Pipes
   ↓
Permissions
   ↓
Users & Groups
   ↓
Cron
   ↓
Processes
   ↓
PID / PPID
   ↓
Jobs
   ↓
Signals
   ↓
Process Monitoring
   ↓
systemd / systemctl
   ↓
journalctl
   ↓
pstree
   ↓
SSH
   ↓
Networking Foundations
```

**Next networking lesson:** NAT.
