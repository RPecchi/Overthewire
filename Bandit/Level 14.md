# Level 13 → Level 14

## 1. Objective

The objective of this level is to use the private SSH key provided in the previous level to authenticate as `bandit14` and access the next account.

Unlike the previous levels, authentication is performed using an SSH private key instead of a password.

## 2. Initial Analysis

After connecting to the `bandit13` account, I listed the contents of the home directory:

```bash
ls
```

The output showed two files:

- `HINT`
- `sshkey.private`

The `sshkey.private` file contains the private SSH key required to authenticate as `bandit14`.

I also inspected the hint file:

```bash
cat HINT
```

The file provides some troubleshooting information and points to the official level documentation. It also explains that direct login from one Bandit level to another through `localhost` is no longer supported.

## 3. Approach

The approach was to:

1. Retrieve the private SSH key from the `bandit13` account.
2. Copy its contents into a local file on Windows 11 using Notepad.
3. Save the file with the name `sshkey.private`.
4. Use Windows Command Prompt (CMD) to connect to the `bandit14` account, specifying the private key with the `-i` option.

For the SSH connections throughout these levels, I used the Windows 11 Command Prompt.

### Preparing the private key

I copied the contents of the remote `sshkey.private` file into a new file using Windows Notepad and saved it locally with the same filename.

During this process, I encountered problems when trying to use the copied key. I resolved them by adding an empty line after the final line of the private key, immediately after the closing `-----END ...-----` marker.

This was a workaround that worked in my environment. 

**Security note:** Private SSH keys must be kept confidential and should never be uploaded to a public repository or shared.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the bandit13 account

```bash
ssh -p 2220 bandit13@bandit.labs.overthewire.org
```

- `ssh`: Starts an SSH connection.
- `-p 2220`: Specifies port `2220`, used by the OverTheWire Bandit server.
- `bandit13`: The username used for authentication.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.

### 4.2. Listing the home directory contents

```bash
ls
```

The command lists the files and directories in the current location.

The output showed:

- `HINT`
- `sshkey.private`

### 4.3. Reading the hint file

```bash
cat HINT
```

- `cat`: Displays the contents of a file.
- `HINT`: The name of the file to read.

The hint provides troubleshooting information and confirms that the intended method is to use the information supplied for the level rather than attempting to connect through `localhost`.

### 4.4. Connecting as bandit14 using the private key

After copying the private key to the local Windows machine, I opened Windows Command Prompt and executed:

```cmd
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-i sshkey.private`: Specifies the identity file containing the private SSH key to use for authentication.
- `bandit14`: The username of the account I wanted to access.
- `@bandit.labs.overthewire.org`: Specifies the remote server.
- `-p 2220`: Specifies the SSH port.

The command was executed from Windows CMD, in the directory where the local `sshkey.private` file had been saved.

## 5. Results

The private key was successfully used to authenticate as `bandit14`, allowing access to the next level without entering a password.

The main concept introduced by this level is SSH public-key authentication, where a private key can be used to authenticate to a remote server.
