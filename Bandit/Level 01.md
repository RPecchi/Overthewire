# Level 0 → Level 1

## 1. Objective

Connect to the Bandit game server using SSH as `bandit0` and retrieve the password for the next level.

## 2. Initial Analysis

The starting information provides the hostname, SSH port, and username:

- Host: `bandit.labs.overthewire.org`
- Port: `2220`
- Username: `bandit0`

The first step is to establish a remote shell session. Once connected, the home directory contains a file named `readme`, which holds the next level's password.

## 3. Approach

1. Connect to the remote machine with SSH.
2. List the files in the current directory.
3. Read the contents of `readme`.

## 4. Commands and Technical Explanation

### 4.1. Connect to the server

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

- `ssh`: starts a Secure Shell connection to a remote system.
- `-p 2220`: specifies the port used by the SSH service.
- `bandit0`: the username used for authentication.
- `@`: separates the username from the remote host.
- `bandit.labs.overthewire.org`: the hostname of the Bandit server.

After the connection is established, the terminal provides a shell running on the remote machine.

### 4.2. List the files

```bash
ls
```

- `ls`: lists the files and directories in the current working directory.
- No options or arguments are supplied, so the command uses the current directory as its target.

The listing shows a file named `readme`.

### 4.3. Read the file

```bash
cat readme
```

- `cat`: reads and prints the contents of a file to standard output.
- `readme`: the name of the file to display.

The output contains the password required to access the next level.

## 5. Results

The password for `bandit1` is stored in the `readme` file.

The password is intentionally not included in this repository to avoid publishing credentials.
