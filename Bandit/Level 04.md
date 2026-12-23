# Level 3 → Level 4

## 1. Objective

The objective of this level is to find and read a hidden file inside the `inhere` directory.

The file contains the password required to access the next Bandit level.

## 2. Initial Analysis

After connecting to the server as `bandit3`, I listed the contents of the home directory.

The output showed a directory named `inhere`.

I entered this directory and listed its contents using `ls -a`, which also displays hidden files.

The output showed:

```text
.  ..  ...Hiding-From-You
```

The target file is hidden because its name begins with a dot (`.`).

## 3. Approach

The procedure consisted of three steps:

1. Connect to the server using SSH with the `bandit3` account.
2. Enter the `inhere` directory and list all its contents, including hidden files.
3. Read the hidden file using `cat`.

## 4.Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit3@bandit.labs.overthewire.org
```

- `ssh`: starts a Secure Shell connection to a remote machine.
- `-p`: specifies the port used for the connection.
- `2220`: the port number used by the OverTheWire Bandit server.
- `bandit3`: the username used to authenticate on the remote server.
- `@`: separates the username from the hostname.
- `bandit.labs.overthewire.org`: the hostname of the remote server.

### 4.2. Listing the contents of the home directory

```bash
ls
```

- `ls`: lists the files and directories in the current working directory.
- No additional options or arguments were used.

The output showed the directory:

```text
inhere
```
### 4.3. Entering the `inhere` directory

```bash
cd inhere
```

- `cd`: stands for `change directory` and is used to move from the current working directory to another directory.
- `inhere`: specifies the name of the directory I wanted to enter.

After executing the command, the working directory changed from the home directory (`~`) to `~/inhere`.

### 4.4. Listing hidden files

```bash
ls -a
```

- `ls`: lists the contents of a directory.
- `-a`: stands for `all` and includes hidden files, including entries whose names begin with a dot (`.`).
- `.`: represents the current directory.
- `..`: represents the parent directory.

The output was:

```text
.  ..  ...Hiding-From-You
```

The file `...Hiding-From-You` is the target file. Its name begins with three dots, so it is not displayed by a normal `ls` command.

### 4.5. Reading the hidden file

```bash
cat ./...Hiding-From-You
```

- `cat`: reads a file and displays its contents in the terminal.
- `./`: specifies that the file is located in the current directory.
- `...Hiding-From-You`: the exact filename, including all three leading dots.

Using `./` makes the file path explicit and avoids ambiguity when working with filenames that begin with special characters.

## 5. Results

The command successfully displayed the contents of the hidden file.

The displayed content provided the password required to access the next Bandit level. The password is intentionally omitted from this repository.
