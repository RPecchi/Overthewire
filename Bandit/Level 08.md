# Level 7 → Level 8

## 1. Objective

The objective of this level was to find the password for the next level.

The password was stored in a file named `data.txt`, alongside several other lines of text.

The challenge provided a keyword that could be used to identify the correct line: `millionth`.

## 2. Initial Analysis

After connecting to the server, I listed the contents of the home directory and found a file named `data.txt`.

Since the challenge indicated that the password was associated with the word `millionth`, I needed to search for this specific keyword inside the file.

## 3. Approach

I used the `grep` command to search for the word `millionth` in `data.txt`.

Instead of reading the entire file manually, `grep` allowed me to locate the matching line directly.

The command returned the line containing the keyword and the password for the next level.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit7@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection to a remote server.
- `-p`: Specifies the port used for the connection.
- `2220`: The port number used by the OverTheWire Bandit server.
- `bandit7`: The username used to authenticate.
- `@`: Separates the username from the server address.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

### 4.2. Listing the contents of the home directory

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The command showed a file named `data.txt`.

### 4.3. Searching for the keyword

```bash
grep "millionth" data.txt
```

- `grep`: Searches for lines matching a specified pattern inside a file.
- `"millionth"`: The search pattern. The double quotes enclose the keyword and ensure that it is interpreted as a single argument.
- `data.txt`: The file in which `grep` performs the search.

The command displayed the line containing the word `millionth`, along with the password associated with it.

## 5. Results

The `grep` command successfully located the line containing the keyword `millionth` inside `data.txt`.

The matching line revealed the password required to access the next level.

The password is intentionally omitted from this documentation to avoid exposing credentials in the repository.
