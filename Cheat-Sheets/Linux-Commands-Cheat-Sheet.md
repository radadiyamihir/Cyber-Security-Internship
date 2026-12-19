# Linux Commands Cheat Sheet

Linux commands are useful for everyday computer use, system administration,
networking, and cybersecurity. Examples below are for learning on a system you
own or are authorized to use. Check paths before changing or deleting files;
some actions cannot easily be undone. Command options can vary between Linux
distributions.

## 1. Basic Commands

| Command | Description |
|---|---|
| `pwd` | Show the current directory. |
| `ls` | List files and directories. |
| `ls -la` | Show all entries, including hidden files, with details. |
| `cd folder` | Change to the specified directory. |
| `cd ..` | Go to the parent directory. |
| `mkdir test` | Create a directory named `test`. |
| `touch file.txt` | Create an empty file or update its timestamp. |
| `cat file.txt` | Print a small text file's contents. |
| `less file.txt` | Read a file one screen at a time; press `q` to exit. |
| `head -n 5 file.txt` | Show the first five lines of a file. |
| `tail -n 5 file.txt` | Show the last five lines of a file. |
| `cp file.txt copy.txt` | Copy a file. |
| `cp -r folder backup` | Copy a directory and its contents. |
| `mv old.txt new.txt` | Rename or move a file. |
| `rm file.txt` | Delete a file. Deletion may be permanent; verify the path first. |
| `rmdir empty-folder` | Remove an empty directory. |
| `clear` | Clear the terminal display. |
| `file file.txt` | Identify a file's type. |
| `stat file.txt` | Show file metadata such as size and permissions. |
| `find . -name "*.txt"` | Find text files under the current directory. |
| `grep "word" file.txt` | Find lines containing text in a file. |
| `wc -l file.txt` | Count the lines in a file. |
| `sort names.txt` | Sort lines in a text file. |
| `diff old.txt new.txt` | Compare the contents of two text files. |
| `echo "Hello, Linux"` | Print text in the terminal. |
| `man ls` | Open the manual page for `ls`. |
| `ls --help` | Show brief help for `ls`. |
| `history` | Show recent commands entered in the shell. |

## 2. System Information

| Command | Description |
|---|---|
| `whoami` | Show the current username. |
| `hostname` | Show the computer's host name. |
| `uname -a` | Show kernel and system information. |
| `date` | Show the current date and time. |
| `uptime` | Show how long the system has been running and its load averages. |
| `df -h` | Show filesystem space in readable units. |
| `free -h` | Show memory information in readable units. |
| `du -sh folder` | Show the total size of a directory. |
| `ps` | Show processes associated with the current terminal. |
| `ps aux` | Show a broader list of running processes. |
| `top` | View processes and system activity interactively; press `q` to exit. |
| `id` | Show the current user's ID and group memberships. |
| `groups` | Show the groups for the current user. |
| `env` | Display environment variables; review output before sharing. |
| `which ls` | Show the location of a command found in the search path. |
| `cal` | Display a calendar, if the utility is installed. |
| `sleep 2` | Wait for two seconds. |

## 3. Networking Commands

Use network commands only on systems and networks where you have permission.
Some networks block connectivity checks, and an unsuccessful response does not
necessarily mean a host is offline.

| Command | Description |
|---|---|
| `ip addr` | Display network interfaces and their IP addresses. |
| `ip route` | Display the local routing table. |
| `ping 8.8.8.8` | Test connectivity to a public address; stop with `Ctrl+C`. |
| `ss -tuln` | Show local listening TCP and UDP sockets. |
| `hostname -I` | Display local IP addresses on many Linux distributions. |
| `getent hosts example.com` | Look up a host name using the system name service. |
| `curl -I https://example.com` | Request response headers from a website. |

## 4. File Permissions

Use permission and ownership commands only on files you own or are authorized
to administer. Check the target path before making changes.

| Command | Description |
|---|---|
| `ls -l` | View file permissions, owner, and group. |
| `chmod 755 file.sh` | Set owner read/write/execute and group/other read/execute permissions. |
| `chmod u+x file.sh` | Add execute permission for the file's owner. |
| `chown user file.txt` | Change the file owner; normally requires administrator privileges. |
| `umask` | Display the default permission mask for newly created files. |
| `sudo command` | Run an authorized command with elevated privileges; use only when needed. |
| `ln -s file.txt file-link` | Create a symbolic link to a file. |

## 5. Help Commands

| Command | Description |
|---|---|
| `man ls` | Open the detailed manual for `ls`. |
| `ls --help` | Show a short usage guide for `ls`. |
| `command --help` | Show help for a command, when supported. |
| `history` | Review recent commands in the current shell. |
| `command -v python3` | Check how the shell will resolve a command. |

## More Useful Commands

### Text and data

| Command | Description |
|---|---|
| `cut -d: -f1 /etc/passwd` | Select the first colon-separated field from each line. |
| `tr 'a-z' 'A-Z'` | Translate lowercase letters to uppercase from standard input. |
| `sed 's/old/new/' file.txt` | Print text with the first matching `old` changed to `new` on each line. |
| `awk '{print $1}' file.txt` | Print the first whitespace-separated field from each line. |
| `tee output.txt` | Write standard input to a file and display it. |
| `uniq` | Remove adjacent duplicate lines; sort first if needed. |
| `printf 'Name: %s\n' "Alex"` | Print formatted text. |

### Archives and packages

| Command | Description |
|---|---|
| `tar -tf archive.tar` | List the contents of a tar archive without extracting it. |
| `tar -czf practice.tar.gz practice/` | Create a compressed archive of a directory. |
| `gzip -k file.txt` | Compress a file while keeping the original. |
| `unzip -l archive.zip` | List the contents of a ZIP archive. |
| `apt search editor` | Search packages on Debian-based distributions. |
| `apt show nano` | Show package information on Debian-based distributions. |

### Additional system and shell tools

| Command | Description |
|---|---|
| `basename /home/alex/file.txt` | Print the final component of a path. |
| `dirname /home/alex/file.txt` | Print the directory component of a path. |
| `jobs` | List jobs started from the current shell. |
| `kill 12345` | Ask the process with the specified ID to stop; verify the ID first. |
| `hostname` | Display the system's host name. |
| `command -v ls` | Show how the current shell resolves `ls`. |

## Conclusion

Linux commands are essential for system administration, networking, and
cybersecurity. Practice with harmless sample files, learn what a command will
do before running it, and use elevated privileges only when necessary.
