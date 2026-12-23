# Level 17 → Level 18

## 1. Objective

The objective of this level is to find the password for `bandit18` by comparing two files containing password lists.

The two files are `passwords.new` and `passwords.old`. Their contents are almost identical, but one line has changed.

## 2. Initial Analysis

After connecting to the `bandit17` account using the SSH private key obtained in the previous level, I listed the contents of the home directory.

The output showed two files:

- `passwords.new`
- `passwords.old`

Since the filenames suggest that one file contains a newer version of the password list, the next step was to compare their contents and identify the difference.

## 3. Approach

The procedure consisted of the following steps:

1. Connect to the `bandit17` account using the private SSH key.
2. List the files in the home directory.
3. Compare `passwords.new` and `passwords.old` using `diff`.
4. Identify the line that differs between the two files.
5. Use the value from the newer file as the password for `bandit18`.

## 4. Commands and Technical Explanation

### 4.1. Connecting to bandit17

```cmd
Desktop>ssh -i openssh.chiave.txt bandit17@bandit.labs.overthewire.org -p 2220
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-i openssh.chiave.txt`: Specifies the private key file used for authentication.
- `bandit17`: The username used to connect to the remote account.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.
- `-p 2220`: Specifies the SSH port.

### 4.2. Listing the home directory contents

```bash
bandit17@bandit:~$ ls
```

The `ls` command lists the files and directories in the current location.

The output showed:

- `passwords.new`
- `passwords.old`

### 4.3. Comparing the two files

```bash
bandit17@bandit:~$ diff passwords.new passwords.old
```

The `diff` command compares two files line by line and displays the differences between them.

Command breakdown:

- `diff`: Compares the contents of two files.
- `passwords.new`: The first file being compared.
- `passwords.old`: The second file being compared.

The command returned:

```text
42c42
< [REDACTED]
---
> [REDACTED]
```

This output indicates that line 42 of the first file differs from line 42 of the second file.

Understanding the output:

- `42c42`: Indicates that line 42 in the first file must be changed to match line 42 in the second file. The letter `c` means "change".
- `<`: Identifies the line from the first file, `passwords.new`.
- `---`: Separates the contents of the two files in the difference report.
- `>`: Identifies the line from the second file, `passwords.old`.

Since the objective is to find the updated password, the relevant value is the one shown with `<`, because it belongs to `passwords.new`.

The actual password is intentionally omitted from this documentation.

## 5. Results

The comparison revealed that only one line differed between the two files: line 42.

The value found in `passwords.new` was the password required to access the `bandit18` account.

This level introduced the use of `diff` to compare files and identify changes efficiently, without having to inspect their contents manually.

## 6. Technical Notes

- **`diff`** is a standard Linux utility used to compare files and display the differences between them.
- **`c`** in the default `diff` output means that a line has changed.
- **`<` and `>`** indicate which file each displayed line comes from. Their meaning depends on the order in which the files are supplied to `diff`.
- The order of the filenames matters: in this case, `passwords.new` is the first file and `passwords.old` is the second one.
