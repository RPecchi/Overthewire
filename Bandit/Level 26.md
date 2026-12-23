# Level 25 → Level 26

## 1. Objective

The goal of this level is to retrieve the password for the `bandit26` user.

The challenge involves connecting to the server using an SSH private key and understanding why the connection closes immediately.

The `bandit26` account does not use a standard Bash shell. Instead, it uses a custom program that displays a text file through the `more` command.

The objective is to exploit the interactive behavior of `more` to access a shell and retrieve the password.

## 2. Initial Analysis

After connecting to the server as `bandit25`, I listed the contents of the home directory and identified a file named `bandit26.sshkey`.

I inspected the file using the `file` command, which identified it as an OpenSSH private key.

I copied the private key into a local file and configured its permissions before using it to connect to the server as `bandit26`.

However, the SSH connection closed immediately after connecting.

To investigate this behavior, I inspected `/etc/passwd` and identified the shell assigned to `bandit26`:

```text
bandit26:x:11026:11026:bandit level 26:/home/bandit26:/usr/bin/showtext
```

The assigned shell was `/usr/bin/showtext`, rather than a standard shell such as `/bin/bash`.

I then inspected this program and discovered that it executes `more` to display a text file.

## 3. Approach

The solution involved the following steps:

1. Locate and identify the SSH private key provided in the `bandit25` home directory.
2. Copy the private key into a local file and configure its permissions.
3. Attempt to connect to `bandit26` using the private key.
4. Investigate why the SSH connection closes immediately.
5. Inspect `/etc/passwd` to identify the shell assigned to `bandit26`.
6. Read `/usr/bin/showtext` to understand how the custom shell works.
7. Reconnect using SSH and reduce the terminal window height to one line, forcing `more` to enter its interactive mode.
8. Press `v` to open the displayed file in the editor.
9. Configure the editor to use `/bin/bash` as its shell and execute the shell command.
10. Read the password file for the current user.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit25@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection.
- `-p 2220`: Specifies port `2220`.
- `bandit25@bandit.labs.overthewire.org`: Specifies the username and remote server.

### 4.2. Listing the home directory

```bash
ls
```

Lists the contents of the current directory.

The output showed:

```text
bandit26.sshkey
```

This file contains the private SSH key required to authenticate as `bandit26`.

### 4.3. Identifying the private key

```bash
file bandit26.sshkey
```

- `file`: Identifies the type and format of a file by examining its contents.
- `bandit26.sshkey`: The file being inspected.

The output identified it as:

```text
bandit26.sshkey: OpenSSH private key
```

This confirmed that the file contained an SSH private key.

### 4.4. Copying the private key locally

I copied the contents of `bandit26.sshkey` into a local text file using Windows Notepad.

The private key was saved as:

```text
chiave.bandit26
```

The actual private key is not included in this documentation because private keys must never be published in a repository.

### 4.5. Configuring the private key permissions

Before using the key, I configured its Windows file permissions.

First command:

```cmd
\Desktop>icacls chiave.bandit26 /inheritance:r
```

- `icacls`: Displays or modifies file and directory access control lists (ACLs).
- `chiave.bandit26`: The private key file.
- `/inheritance:r`: Removes inherited permissions from the file while retaining the applicable explicit permissions.

Second command:

```cmd
\Desktop>icacls chiave.bandit26 /grant:r "%USERNAME%:(F)"
```

- `/grant:r`: Grants the specified permissions and replaces existing explicit permissions for the specified user.
- `%USERNAME%`: Windows environment variable containing the current username.
- `(F)`: Grants full control.

These commands restrict access to the private key and configure permissions required for SSH authentication.

### 4.6. Attempting to connect as bandit26

```cmd
\Desktop>ssh -i chiave.bandit26 bandit26@bandit.labs.overthewire.org -p 2220
```

- `ssh`: Starts an SSH connection.
- `-i chiave.bandit26`: Specifies the private key file used for authentication.
- `bandit26@bandit.labs.overthewire.org`: Specifies the target username and server.
- `-p 2220`: Specifies the SSH port.

The connection was established but immediately closed.

This behavior suggested that the problem was not necessarily the SSH authentication itself, but the shell configured for the account.

### 4.7. Inspecting the user configuration

Back in the `bandit25` session, I executed:

```bash
cat /etc/passwd
```

- `cat`: Displays the contents of a file.
- `/etc/passwd`: System file containing information about local user accounts, including their assigned login shells.

Among the entries, I identified:

```text
bandit26:x:11026:11026:bandit level 26:/home/bandit26:/usr/bin/showtext
```

The fields are separated by colons (`:`):

- `bandit26`: Username.
- `x`: Password placeholder; the actual password is stored elsewhere.
- `11026`: User ID (UID).
- `11026`: Primary group ID (GID).
- `bandit level 26`: User description.
- `/home/bandit26`: Home directory.
- `/usr/bin/showtext`: Assigned login shell.

The last field revealed that `bandit26` uses a custom program instead of a standard interactive shell.

### 4.8. Inspecting the custom shell program

```bash
cat /usr/bin/showtext
```

The script contained:

```bash
#!/bin/sh

export TERM=linux

exec more ~/text.txt
exit 0
```

Technical explanation:

- `#!/bin/sh`: Specifies the shell used to execute the script.
- `export TERM=linux`: Sets the `TERM` environment variable to `linux`, defining the terminal type.
- `exec more ~/text.txt`: Replaces the current shell process with the `more` program, which displays the contents of `text.txt`.
- `~`: Represents the home directory of the current user.
- `exit 0`: Terminates the script with a successful exit status. In this case, it is effectively redundant because `exec` replaces the shell process if successful.

This explains why the SSH connection closes: instead of starting Bash, the login process executes `more` to display a text file.

### 4.9. Reconnecting to bandit26

```cmd
\Desktop>ssh -i chiave.bandit26 -p 2220 bandit26@bandit.labs.overthewire.org
```

This command uses the same private key and SSH port, with the options arranged in a different order.

After connecting, the terminal displayed the contents of the text file through `more`.

### 4.10. Forcing more into interactive mode

I reduced the terminal window height to approximately one line.

This caused `more` to display its interactive prompt:

```text
---MORE---
```

Normally, `more` displays content page by page when the text exceeds the available terminal space.

By reducing the terminal height, I forced it to enter its interactive paging mode, allowing access to its available commands.

### 4.11. Opening the editor from more

At the `--MORE--` prompt, I pressed:

```text
v
```

The `v` command opens the current file in the configured text editor.

This provided access to the editor's command mode, where I could modify its shell configuration.

### 4.12. Changing the editor shell

Inside the editor, I entered:

```vim
:set shell=/bin/bash
```

Technical explanation:

- `:`: Opens the editor's command-line mode.
- `set`: Changes an editor option.
- `shell`: Specifies the shell used by the editor to execute external commands.
- `/bin/bash`: Sets Bash as the shell.

I then executed:

```vim
:shell
```

- `:shell`: Starts an interactive shell using the shell configured in the editor.

Since the shell had been changed to `/bin/bash`, this opened a Bash session.

The editor displayed:

```text
[No write since last change]
```

This message indicated that there were no unsaved changes to the text file. It did not prevent the shell from being opened.

### 4.13. Retrieving the bandit26 password

Once inside the Bash session, I executed:

```bash
cat /etc/bandit_pass/$(whoami)
```

Technical explanation:

- `cat`: Displays the contents of a file.
- `/etc/bandit_pass/`: Directory containing the password files for the Bandit users.
- `$(whoami)`: Command substitution that executes `whoami` and inserts its output into the path.
- `whoami`: Displays the current effective username.

Because the shell was running as `bandit26`, the command effectively became:

```bash
cat /etc/bandit_pass/bandit26
```

The command displayed the password for `bandit26`.

## 5. Results

The password for `bandit26` was successfully retrieved.

The key insight was that the account's custom login shell executed `more` instead of starting a standard shell.

By forcing `more` into interactive mode, opening the editor with `v`, and configuring the editor to use `/bin/bash`, I was able to obtain an interactive Bash session.
