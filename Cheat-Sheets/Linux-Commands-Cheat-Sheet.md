# Linux Commands Cheat Sheet

Examples use ordinary files and directories. Replace names such as
`practice.txt` with paths you have checked. Some commands can permanently
change or remove data; read the description and verify the target before
running them. Use `man command` for full documentation.

## Getting help and navigating

1. `man ls` — Open the manual for a command. Example: `man cp`.
2. `command --help` — Show a command's short help. Example: `cp --help`.
3. `pwd` — Print the current directory. Example: `pwd`.
4. `ls` — List files and directories. Example: `ls`.
5. `ls -la` — List all entries, including hidden ones, with details.
   Example: `ls -la`.
6. `cd` — Change directory. Example: `cd Documents`.
7. `cd ..` — Move to the parent directory. Example: `cd ..`.
8. `clear` — Clear the terminal display. Example: `clear`.
9. `history` — Show recent shell commands. Example: `history`.
10. `whoami` — Print the current username. Example: `whoami`.

## Working with files and directories

11. `mkdir` — Create a directory. Example: `mkdir practice`.
12. `touch` — Create an empty file or update its timestamp. Example:
    `touch practice.txt`.
13. `cp` — Copy a file. Example: `cp practice.txt practice-copy.txt`.
14. `cp -r` — Copy a directory and its contents. Example:
    `cp -r practice practice-backup`.
15. `mv` — Move or rename a file. Example:
    `mv practice-copy.txt renamed.txt`.
16. `rm -i` — Remove a file after asking for confirmation. Example:
    `rm -i renamed.txt`. **Removal can be permanent; check the path first.**
17. `rmdir` — Remove an empty directory. Example: `rmdir empty-folder`.
18. `file` — Identify a file's type. Example: `file practice.txt`.
19. `stat` — Show file metadata. Example: `stat practice.txt`.
20. `basename` — Print the final part of a path. Example:
    `basename /home/alex/practice.txt`.
21. `dirname` — Print the directory part of a path. Example:
    `dirname /home/alex/practice.txt`.
22. `ln -s` — Create a symbolic link. Example:
    `ln -s practice.txt practice-link`.

## Reading and searching text

23. `cat` — Print a small file's contents. Example: `cat practice.txt`.
24. `less` — View a file one screen at a time. Example: `less /etc/hosts`.
25. `head` — Show the first lines of a file. Example:
    `head -n 5 practice.txt`.
26. `tail` — Show the last lines of a file. Example:
    `tail -n 5 practice.txt`.
27. `wc` — Count lines, words, or bytes. Example: `wc -l practice.txt`.
28. `sort` — Sort lines of text. Example: `sort names.txt`.
29. `uniq` — Remove adjacent duplicate lines (sort first if needed). Example:
    `sort names.txt | uniq`.
30. `grep` — Find matching text. Example: `grep "hello" practice.txt`.
31. `grep -n` — Show matching lines with line numbers. Example:
    `grep -n "hello" practice.txt`.
32. `find` — Find files below a directory. Example:
    `find . -name "*.txt"`.
33. `cut` — Select fields or character ranges from lines. Example:
    `cut -d: -f1 /etc/passwd`.
34. `tr` — Translate or remove characters from standard input. Example:
    `echo "hello" | tr 'a-z' 'A-Z'`.
35. `sed` — Make a simple text transformation in output. Example:
    `echo "hello" | sed 's/hello/hi/'`.
36. `awk` — Process text by fields. Example: `echo "red blue" | awk '{print $1}'`.
37. `tee` — Write input to a file and also display it. Example:
    `echo "sample" | tee sample.txt`.
38. `diff` — Compare two text files. Example: `diff original.txt updated.txt`.

## Permissions and archives

39. `chmod` — Change file permissions. Example for a practice file:
    `chmod u+x script.sh`. Check the path and understand who gains access.
40. `chown` — Change file owner (usually requires administrator rights).
    Example: `sudo chown "$USER" practice.txt`.
41. `umask` — Show or set the default permission mask. Example: `umask`.
42. `tar -tf` — List an archive's contents without extracting it. Example:
    `tar -tf archive.tar`.
43. `tar -czf` — Create a compressed archive. Example:
    `tar -czf practice.tar.gz practice/`.
44. `gzip -k` — Compress a file while keeping the original. Example:
    `gzip -k practice.txt`.
45. `unzip -l` — List the contents of a ZIP archive. Example:
    `unzip -l archive.zip`.

## System and process information

46. `date` — Show the current date and time. Example: `date`.
47. `cal` — Display a calendar (if installed). Example: `cal`.
48. `uname -a` — Show kernel and system information. Example: `uname -a`.
49. `hostname` — Show the system's host name. Example: `hostname`.
50. `uptime` — Show how long the system has been running and load averages.
    Example: `uptime`.
51. `free -h` — Show memory usage in readable units. Example: `free -h`.
52. `df -h` — Show available filesystem space. Example: `df -h`.
53. `du -sh` — Show a directory's total size. Example: `du -sh Documents`.
54. `ps` — Show processes associated with the current terminal. Example:
    `ps`.
55. `ps aux` — Show a broader process list. Example: `ps aux`.
56. `top` — View processes and system activity interactively. Example: `top`;
    press `q` to exit.
57. `kill` — Ask a process to stop by its PID. Example:
    `kill 12345` (only use a PID you own and have verified).
58. `jobs` — List jobs started in the current shell. Example: `jobs`.
59. `sleep` — Wait for a specified time. Example: `sleep 2`.

## Users and networking

60. `id` — Show your user and group IDs. Example: `id`.
61. `groups` — Show groups for the current user. Example: `groups`.
62. `ip addr` — Show network interfaces and addresses. Example: `ip addr`.
63. `ip route` — Show the local routing table. Example: `ip route`.
64. `ping -c 4` — Test reachability of a host with a few packets. Example:
    `ping -c 4 example.com`. Use only where permitted; some networks block it.
65. `getent hosts` — Look up a host name using the system name service.
    Example: `getent hosts example.com`.
66. `ss -tuln` — Show local listening TCP and UDP sockets. Example:
    `ss -tuln`.
67. `curl -I` — Request response headers from a web address. Example:
    `curl -I https://example.com`. Use for ordinary access to sites you are
    authorized to visit.

## Shell and package basics

68. `echo` — Print text or a variable. Example: `echo "Hello, Linux"`.
69. `printf` — Print formatted text. Example: `printf 'Name: %s\n' "Alex"`.
70. `env` — Display environment variables. Example: `env`. Avoid sharing
    output; it may contain sensitive values.
71. `which` — Show the path of a command found in `PATH`. Example: `which ls`.
72. `command -v` — Check how the shell will resolve a command. Example:
    `command -v python3`.
73. `sudo` — Run a command with elevated privileges when authorized. Example:
    `sudo apt update` on a Debian-based system. Review commands carefully and
    do not use administrator access unnecessarily.
74. `apt search` — Search available packages on Debian-based systems. Example:
    `apt search editor`.
75. `apt show` — View package details on Debian-based systems. Example:
    `apt show nano`.

Command availability and options vary by Linux distribution. Avoid running
unfamiliar commands as administrator, and be especially careful with commands
that delete files, change permissions, or modify system settings.
