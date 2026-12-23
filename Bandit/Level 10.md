# Level 9 → Level 10

## 1. Objective

The objective of this level was to find the password for the next level.

The password was stored inside the file `data.txt`.

The file contained mostly non-text data, but the password was hidden among a few human-readable strings.

The challenge required identifying the readable strings preceded by several `=` characters.

## 2. Initial Analysis

After connecting to the server, I listed the contents of the home directory and found a file named `data.txt`.

Since the file contained non-text data, using `cat` directly would not have been an effective way to inspect its contents.

I needed a command capable of extracting readable character sequences from the file and then filtering the output to find the relevant information.

## 3. Approach

I used the `strings` command to extract human-readable strings from `data.txt`.

I then piped its output to `grep`, using the pattern `^=` to identify lines beginning with an equals sign.

This allowed me to filter the extracted strings and locate the relevant information containing the password.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit9@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection to a remote server.
- `-p`: Specifies the port used for the connection.
- `2220`: The port number used by the OverTheWire Bandit server.
- `bandit9`: The username used to authenticate.
- `@`: Separates the username from the server address.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

### 4.2. Listing the contents of the home directory

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The command showed a file named `data.txt`.

### 4.3. Extracting readable strings and filtering the output

```bash
strings data.txt | grep ^=
```

This command combines two utilities using a pipe.

**First command: `strings data.txt`**

- `strings`: Extracts sequences of printable characters from a file, making readable text easier to identify in binary or non-text data.
- `data.txt`: Specifies the file to inspect.

The command outputs readable character sequences found inside the file.

**Second command: `grep ^=`**

- `grep`: Searches input text for lines matching a specified pattern.
- `^`: A regular expression anchor that matches the beginning of a line.
- `=`: Matches a literal equals sign.

Together, `^=` matches lines that begin with an equals sign.

**Pipe (`|`)**

- `|`: Redirects the standard output of the command on its left to the standard input of the command on its right.

This allows `grep` to filter the strings extracted by `strings` without creating an intermediate file.

## 5. Results

The combination of `strings` and `grep` successfully filtered the readable strings and helped identify the relevant line containing the password for the next level.

The password is intentionally omitted from this documentation to avoid exposing credentials in the repository.
