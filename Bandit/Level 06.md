# Level 5 → Level 6

## 1. Objective

The objective of this level was to find the password for the next level.

The password was stored in a file inside the `inhere` directory. The correct file had a specific size of 1033 bytes, is human-readable and not executable.

## 2. Initial Analysis

After connecting to the server, I listed the contents of the home directory and found a directory named `inhere`.

Inside this directory, I found several subdirectories named `maybehere00`, `maybehere01`, `maybehere02`, and so on.

Since there were many directories and files, manually inspecting each one would have been inefficient.

The challenge provided a useful clue: the file containing the password had a size of exactly 1033 bytes.

## 3. Approach

I used the `find` command with the `-size` option to search for a file with the required size.

The search returned a single result:

`./maybehere07/.file2`

After identifying the file, I used the `cat` command to display its contents and retrieve the password.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit5@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection to a remote server.
- `-p`: Specifies the port used for the connection.
- `2220`: The port number used by the OverTheWire Bandit server.
- `bandit5`: The username used to authenticate.
- `@`: Separates the username from the server address.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

### 4.2. Listing the contents of the home directory

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The command showed a directory named `inhere`.

### 4.3. Entering the inhere directory

```bash
cd inhere
```

- `cd`: Changes the current working directory.
- `inhere`: The name of the directory to enter.

After executing this command, the working directory changed from the home directory to `~/inhere`.

### 4.4. Listing the available directories

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The output showed several directories named `maybehere00`, `maybehere01`, `maybehere02`, and others.

### 4.5. Searching for the file with the required size

```bash
find -size 1033c
```

- `find`: Searches for files and directories matching specified criteria.
- `-size`: Specifies that the search should filter results according to their size.
- `1033`: The required file size, expressed as 1033 bytes.
- `c`: Indicates that the size is measured in bytes.

The command returned the following path:

```text
./maybehere07/.file2
```

This indicated that the file matching the specified size was located inside the `maybehere07` directory.

### 4.6. Reading the identified file

```bash
cat ./maybehere07/.file2
```

- `cat`: Displays the contents of a file in the terminal.
- `./`: Specifies a relative path starting from the current working directory.
- `maybehere07/`: The subdirectory containing the target file.
- `.file2`: The name of the file to read. The initial dot indicates that it is a hidden file.

The command displayed the contents of the file, revealing the password for the next level.

## 5. Results

The `find` command successfully located the file matching the required size of 1033 bytes.

By using `cat` on the identified file, I retrieved the password needed to access the next level.

The password is intentionally omitted from this documentation to avoid exposing credentials in the repository.

## 6. Alternative Approach

The original challenge also specified two additional requirements: the file had to be human-readable and not executable.

My original command only checked the file size. A more precise approach would have been to use:

```bash
find . -type f -size 1033c ! -executable
```

- `find`: Searches for files and directories matching specified criteria.
- `.`: Starts the search from the current working directory.
- `-type f`: Restricts the search to regular files, excluding directories.
- `-size 1033c`: Selects files with a size of exactly 1033 bytes.
- `!`: Negates the following condition.
- `-executable`: Matches files that are executable by the current user. Using `!` before this condition excludes executable files.

To verify that the remaining file is human-readable, the `file` command can be used:

```bash
file ./path/to/file
```

This command identifies the file type and helps determine whether its contents are human-readable text.

This approach is more accurate because it checks the file type, size, and executable status rather than relying only on the file size.
