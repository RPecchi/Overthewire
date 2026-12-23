# Level 6 → Level 7

## 1. Objective

The objective of this level was to find the password for the next level.

The password was stored somewhere on the server, not necessarily inside the user's home directory.

The challenge provided three conditions that the target file had to satisfy:

- It had to be 33 bytes in size.
- It had to be owned by the user `bandit7`.
- It had to belong to the group `bandit6`.

## 2. Initial Analysis

After connecting to the server, I needed to search for a file across the filesystem rather than only inside the home directory.

To do this, I moved to the root directory `/`, which allowed me to start the search from the top of the filesystem.

I then used the `find` command with multiple criteria to identify the file matching the conditions specified by the challenge.

## 3. Approach

The approach consisted of the following steps:

1. Connect to the server using SSH.
2. Move to the root directory.
3. List the contents of the root directory to inspect the filesystem.
4. Use `find` to search for a file with the required size, owner, and group.
5. Read the identified file using `cat`.

The search returned the following path:

`./var/lib/dpkg/info/bandit7.password`

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit6@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection to a remote server.
- `-p`: Specifies the port used for the connection.
- `2220`: The port number used by the OverTheWire Bandit server.
- `bandit6`: The username used to authenticate.
- `@`: Separates the username from the server address.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

### 4.2. Moving to the root directory

```bash
cd /
```

- `cd`: Changes the current working directory.
- `/`: Represents the root directory of the Linux filesystem.

Moving to `/` allowed me to start searching from the top of the filesystem instead of limiting the search to my home directory.

### 4.3. Listing the contents of the root directory

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The command displayed the main directories of the Linux filesystem, such as `bin`, `etc`, `home`, `root`, `tmp`, `usr`, and `var`.

### 4.4. Searching for the target file

```bash
find -size 33c -group bandit6 -user bandit7
```

- `find`: Searches for files and directories matching specified criteria.
- `-size`: Filters results according to their size.
- `33c`: Specifies a size of exactly 33 bytes. The `c` suffix indicates that the size is measured in bytes.
- `-group bandit6`: Selects files belonging to the group `bandit6`.
- `-user bandit7`: Selects files owned by the user `bandit7`.

By combining these conditions, `find` searches for an item that satisfies all three requirements.

The command returned the following path:

```text
./var/lib/dpkg/info/bandit7.password
```

### 4.5. Reading the identified file

```bash
cat ./var/lib/dpkg/info/bandit7.password
```

- `cat`: Displays the contents of a file in the terminal.
- `./`: Specifies a relative path starting from the current working directory.
- `var/lib/dpkg/info/`: The directory path containing the target file.
- `bandit7.password`: The name of the file containing the password.

The command displayed the contents of the file, revealing the password required to access the next level.

## 5. Results

The `find` command successfully located the file matching all three conditions specified by the challenge.

Using `cat`, I was able to read the file and retrieve the password for the next level.

The password is intentionally omitted from this documentation to avoid exposing credentials in the repository.
