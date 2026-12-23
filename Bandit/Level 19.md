# Level 18 → Level 19

## 1. Objective

The objective of this level is to retrieve the password for `bandit19` by accessing the `bandit18` account and reading the `readme` file in its home directory.

The main challenge is that the `bandit18` account is configured to terminate the SSH session immediately after login.

## 2. Initial Analysis

I first attempted to connect to `bandit18` using a standard SSH connection:

```bash
ssh -p 2220 bandit18@bandit.labs.overthewire.org
```

However, the server immediately closed the connection and displayed:

```text
Byebye !
Connection to bandit.labs.overthewire.org closed.
```

This indicated that a normal interactive SSH session was not available.

I then used the private key from the previous level to connect as `bandit17` and inspect the `bandit18` home directory.

## 3. Approach

The procedure consisted of the following steps:

1. Attempt a standard SSH connection to `bandit18`.
2. Observe that the connection is immediately terminated.
3. Connect to the server as `bandit17` using the SSH private key.
4. Navigate to `/home/bandit18` and inspect its contents.
5. Attempt to read `readme`, but encounter a permission error.
6. Use SSH with the `-T` option to execute commands without allocating a pseudo-terminal.
7. Read the `readme` file through the resulting SSH session and retrieve the password for `bandit19`.

## 4. Commands and Technical Explanation

### 4.1. Attempting a standard SSH connection

```cmd
Desktop>ssh -p 2220 bandit18@bandit.labs.overthewire.org
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-p 2220`: Specifies the SSH port.
- `bandit18`: The username used for authentication.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.

The connection was immediately terminated by the server, which displayed:

```text
Byebye !
Connection to bandit.labs.overthewire.org closed.
```

This behavior is intentional for this level.

### 4.2. Connecting as bandit17 using the private key

```cmd
Desktop>ssh -i openssh.chiave.txt bandit17@bandit.labs.overthewire.org -p 2220
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-i openssh.chiave.txt`: Specifies the private key file used for authentication.
- `bandit17`: The username used to connect to the remote account.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.
- `-p 2220`: Specifies the SSH port.

This connection was successful.

### 4.3. Navigating to the bandit18 home directory

```bash
bandit17@bandit:~$ cd /home/bandit18
```

Command breakdown:

- `cd`: Changes the current working directory.
- `/home/bandit18`: The absolute path to the home directory of the `bandit18` account.

After executing the command, the shell prompt changed to:

```text
bandit17@bandit:/home/bandit18$
```

This confirms that the current working directory is `/home/bandit18`, while the logged-in user is still `bandit17`.

### 4.4. Listing all files, including hidden ones

```bash
bandit17@bandit:/home/bandit18$ ls -a
```

Command breakdown:

- `ls`: Lists files and directories.
- `-a`: Displays all entries, including hidden files whose names begin with a dot (`.`).

The output showed:

- `.`
- `..`
- `.bash_logout`
- `.bashrc`
- `.profile`
- `readme`

The `readme` file appeared to contain the information required for the level.

### 4.5. Attempting to read the readme file

```bash
bandit17@bandit:/home/bandit18$ cat readme
```

Command breakdown:

- `cat`: Displays the contents of a file.
- `readme`: Specifies the file to read.

However, the command returned:

```text
cat: readme: Permission denied
```

This means that the current user, `bandit17`, does not have permission to read the file.

Although I could access the directory and list its contents, I could not read the file using the current account.

### 4.6. Connecting without allocating a pseudo-terminal

The session closes because `.bashrc` in the `bandit18` home directory has been modified to print `Byebye !` and exit. With `ssh -T`, the shell is not interactive, so commands can be typed without triggering that logout.

To overcome the immediate session termination, I used the `-T` option:

```cmd
Desktop>ssh -T -i openssh.chiave.txt bandit18@bandit.labs.overthewire.org -p 2220
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-T`: Disables pseudo-terminal allocation. This allows SSH to establish a connection without requesting an interactive terminal.
- `-i openssh.chiave.txt`: Specifies the private key file.
- `bandit18`: The username used for authentication.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.
- `-p 2220`: Specifies the SSH port.

The server requested the `bandit18` password:

```text
bandit18@bandit.labs.overthewire.org's password:
```

After providing the required password, I was able to execute commands through the SSH connection without allocating an interactive terminal.

### 4.7. Reading the readme file

I executed the following commands through the SSH connection:

```bash
ls
cat readme
```

- `ls`: Lists the contents of the current directory.
- `cat readme`: Displays the contents of the `readme` file.

The file returned the password for `bandit19`.

The actual password is intentionally omitted from this documentation.

## 5. Results

The password for `bandit19` was successfully retrieved by reading the `readme` file through an SSH connection established with the `-T` option.

The initial attempts demonstrated that:

- A standard SSH connection to `bandit18` is immediately terminated.
- Accessing the home directory as `bandit17` does not grant permission to read the `readme` file.
- Disabling pseudo-terminal allocation with `ssh -T` allows commands to be executed without requesting an interactive terminal.

## 6. Technical Notes

- **Pseudo-terminal (PTY):** A terminal interface provided by the operating system that allows interactive programs to communicate with a user.
- **SSH `-T` option:** Prevents SSH from allocating a pseudo-terminal. It is useful when executing remote commands or interacting with restricted SSH environments.
- **Linux file permissions:** Being able to list a directory does not necessarily mean that the current user has permission to read every file inside it.
- **`Permission denied`:** Indicates that the current user does not have the required permissions to perform the requested operation.
