# Level 1 → Level 2

## 1. Objective

Log in to the Bandit server as `bandit1` and retrieve the password required to access the next level.

## 2. Initial Analysis

After completing Level 0, the next step is to connect to the server using the `bandit1` account.

Once connected, the home directory contains a file named `-`.

This filename is unusual because the hyphen (`-`) can be interpreted by command-line utilities as a special option or standard input/output indicator.

## 3. Approach

1. Connect to the server using SSH as `bandit1`.
2. List the contents of the home directory.
3. Read the file named `-` using an explicit relative path.
4. Use the retrieved password to access the next level.

## 4. Commands and Technical Explanation

### 4.1. Connect to the server

```bash
ssh -p 2220 bandit1@bandit.labs.overthewire.org
```

- `ssh`: starts a secure remote connection.
- `-p 2220`: specifies the server port.
- `bandit1`: username used to authenticate.
- `bandit.labs.overthewire.org`: remote server hostname.

### 4.2. List directory contents

```bash
ls
```

The `ls` command lists the files and directories in the current working directory.

The output shows a file named `-`.

### 4.3. Read the file

```bash
cat ./-
```

- `cat`: displays the contents of a file.
- `./`: explicitly refers to the current directory.
- `-`: the name of the target file.

Using `./-` makes it clear that the hyphen is part of the filename, rather than an option or special argument.

## Results

The command successfully displays the contents of the file.

The retrieved password grants access to the next level, `bandit2`.

**Note:** Passwords and other credentials are intentionally excluded from this repository.
