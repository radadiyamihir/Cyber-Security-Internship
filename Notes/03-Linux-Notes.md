# 03 — Linux Notes

## What is Linux?

Linux is a family of open-source operating systems. A Linux **distribution**
(or distro) combines the Linux kernel with software and tools; examples
include Ubuntu, Fedora, and Debian. Linux is widely used on servers,
workstations, embedded devices, and cloud systems.

## Files and directories

Linux stores files in a directory tree that begins at `/` (the root
directory). Your personal files are usually in a home directory such as
`/home/alex`. A path beginning with `/` is absolute; a path such as
`Documents/notes.txt` is relative to the current directory. The special
directory `..` means the parent directory and `.` means the current directory.

Useful starting commands:

```bash
pwd
ls -la
cd Documents
```

`pwd` prints the current directory, `ls` lists its contents, and `cd` changes
directories. Use `man command` or `command --help` to learn about a command.

## Users, permissions, and privileges

Linux uses users and groups to control access. For each file, permissions
describe what the owner, group, and other users may do:

- **r** means read.
- **w** means write.
- **x** means execute (or, for a directory, access its contents).

Use `ls -l` to inspect permissions. `chmod` changes permissions and `chown`
changes ownership; only make changes you understand. The `sudo` command runs
an approved command with elevated privileges. Use it only when needed and
review the command before confirming.

## Processes and system activity

A process is a running program. Commands such as `ps`, `top`, and `free` help
you inspect processes and memory. A process ID (PID) identifies a process on
the current system. Avoid stopping unfamiliar processes, especially with
administrator privileges.

## Basic Linux security practices

- Install software from trusted distribution repositories or other verified
  sources.
- Apply security updates regularly.
- Use a unique account password and MFA where available.
- Use a standard user account for everyday tasks and limit `sudo`.
- Protect sensitive files with appropriate permissions and keep backups.
- Do not run commands copied from untrusted sources without understanding
  them.
- Treat destructive commands such as `rm`, `dd`, and recursive permission
  changes with care. Verify the path and options before pressing Enter.
- Keep secrets such as passwords and private keys out of command history,
  screenshots, and shared files.

## Practical exercises

Practice in a temporary directory with files that contain no private data.

1. Use `pwd`, `ls`, and `cd` to navigate to a practice directory.
2. Create a file with `touch practice.txt`, add a short line with a text
   editor, and read it with `cat practice.txt`.
3. Use `cp` to make a copy and `mv` to rename that copy. Confirm the results
   with `ls -l`.
4. Inspect the file's permissions with `ls -l`, then use `chmod` on this
   practice file only. Check the result again.
5. Use `ps` or `top` to observe processes. Exit the viewer without stopping
   any process.
6. Find the manual page for a command you used, and write down one option you
   learned.

For a larger command reference, see the [Linux Commands Cheat Sheet](../Cheat-Sheets/Linux-Commands-Cheat-Sheet.md).
