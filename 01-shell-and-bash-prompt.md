# Module 01: Working with Shell & Linux Bash Prompt

Hands-on practice notes and key commands from **KodeKloud Linux Basics Course**—building core CLI foundations for Cloud Security Engineering.

---

## 1. Working with Shell & Basic Navigation
* **Check current default shell:** `echo $SHELL`
* **View available shells on the system:** `cat /etc/shells`
* **Directory navigation & stack management:**
  * `pwd` — Print current working directory
  * `mkdir -p dir1/dir2` — Create nested directories
  * `pushd /path/to/dir` — Switch directory and save previous location to stack
  * `popd` — Return to the saved directory
* **File operations & viewing:**
  * `cp source.txt dest.txt` — Copy files
  * `mv oldname.txt new.txt` — Rename or move files
  * `rm -r folder_name` — Remove directory recursively
  * `cat file.txt` — Display file content
  * `more file.txt` — View large file page by page
* **Command Chaining Operators:**
  * `;` — Run commands sequentially regardless of success or failure (`cmd1 ; cmd2`)
  * `&&` — Run second command only if the first succeeds (`cmd1 && cmd2`)
  * `||` — Run second command only if the first fails (`cmd1 || cmd2`)

---

## 2. Environment Variables & Linux Bash Prompt (`PS1`)
* **View & set environment variables:**
  * `env` — List all environment variables
  * `echo $PATH` — View system executable search paths
  * `export VAR_NAME="value"` — Export variable to child processes
* **Customize Bash Prompt (`PS1`):**
  * `echo $PS1` — View current prompt format
  * `export PS1="[\u@\h \W]\$ "` — Set prompt to `[user@host current_dir]$`
  * `\u` (Current username), `\h` (Hostname), `\W` (Current working directory), `\$` (`#` for root, `$` for regular user)
* **Create Command Shortcuts (`alias`) & Persist Settings:**
  * `alias ll='ls -la'` — Temporary alias for current session
  * To make `PS1`, `export`, and `alias` permanent across sessions, add them to `~/.profile` or `~/.bashrc` and reload using `source ~/.profile`
