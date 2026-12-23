# Level 8 → Level 9

## 1. Objective

The objective of this level was to find the password for the next level.

The password was stored in a file named `data.txt`.

The challenge required finding the only line of text that appeared exactly once in the file.

## 2. Initial Analysis

After connecting to the server, I listed the contents of the home directory and found a file named `data.txt`.

The file contained several lines of text, and the objective was to identify the unique line.

To solve this challenge, I explored the use of commands such as `sort`, `grep`, and `uniq` to process and filter the file contents.

## 3. Approach

My initial approach was to try sorting the contents of `data.txt` using the `sort` command.

However, sorting alone does not identify which line appears only once.

A more precise approach is to combine multiple commands in a pipeline:

1. Extract individual words from the file using `grep`.
2. Sort the extracted words using `sort`.
3. Identify the words that occur exactly once using `uniq -u`.

This approach makes it possible to isolate the unique word containing the password.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit8@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection to a remote server.
- `-p`: Specifies the port used for the connection.
- `2220`: The port number used by the OverTheWire Bandit server.
- `bandit8`: The username used to authenticate.
- `@`: Separates the username from the server address.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

### 4.2. Listing the contents of the home directory

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The command showed a file named `data.txt`.

### 4.3. Attempting to display file contents

```bash
cat data.txt
```

- `cat`: Displays the contents of files or reads from standard input.
- `data.txt`: Display the contents of the file data.txt

### 4.4. Extracting and identifying the unique word

```bash
grep -oE '\w+' data.txt | sort | uniq -u
```

This command combines three utilities using pipes.

**First command: `grep -oE '\w+' data.txt`**

- `grep`: Searches for patterns in text.
- `-o`: Prints only the matching portions of each line instead of the entire line.
- `-E`: Enables Extended Regular Expressions (ERE).
- `'\w+'`: A regular expression matching one or more word characters.
  - `\w`: Matches word characters, such as letters, digits, and underscores.
  - `+`: Requires one or more occurrences of the preceding pattern.
- `data.txt`: The input file to search.

This extracts individual words from the file.

**Second command: `sort`**

- `sort`: Sorts the extracted words alphabetically.
- The pipe (`|`) sends the output of the previous command to `sort` as its input.

Sorting is necessary because `uniq` only detects consecutive identical lines.

**Third command: `uniq -u`**

- `uniq`: Filters repeated adjacent lines.
- `-u`: Displays only lines that occur exactly once.
- The pipe (`|`) sends the sorted output to `uniq`.

The final output contains only words that appear exactly once.

## 5. Results

The pipeline successfully identifies the word that occurs only once in the file.

That unique word is the password required to access the next level.

The password is intentionally omitted from this documentation to avoid exposing credentials in the repository.
