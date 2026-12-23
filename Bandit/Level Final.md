# Level 33 → Level 34

## 1. Objective

This level marks the completion of the OverTheWire Bandit wargame.

Unlike the previous challenges, there is no additional password to retrieve or technical task to solve. The objective is simply to connect to the final account and read the message confirming that all available levels have been completed.

## 2. Initial Analysis

The connection to the server was established using SSH with the credentials obtained from the previous level.

After logging in as `bandit33`, the home directory was inspected to identify the available files.

## 3. Approach

The following steps were performed:

1. Connect to the server using SSH as `bandit33`.
2. List the contents of the home directory.
3. Identify the `README.txt` file.
4. Read the file to confirm the completion of the Bandit wargame.

## 4. Commands and Technical Explanation

### 4.1 Connect to the server

```bash
ssh -p 2220 bandit33@bandit.labs.overthewire.org
```

The `ssh` command establishes a secure remote connection to the OverTheWire server.

The arguments are:

- `-p 2220`: Specifies the SSH port used by the Bandit service.
- `bandit33`: The username used to authenticate.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

The connection was successful, and the terminal displayed the following prompt:

```text
bandit33@bandit:~$
```

### 4.2 List the home directory contents

```bash
bandit33@bandit:~$ ls
```

The `ls` command lists the files and directories in the current working directory.

The output was:

```text
README.txt
```

Only one file was present in the home directory.

### 4.3 Read the README file

```bash
bandit33@bandit:~$ cat README.txt
```

The `cat` command displays the contents of a file.

The output confirmed that the final level had been completed:

```text
Congratulations on solving the last level of this game!

At this moment, there are no more levels to play in this game. However, we are constantly working
on new levels and will most likely expand this game with more levels soon.
Keep an eye out for an announcement on our usual communication channels!
In the meantime, you could play some of our other wargames.

If you have an idea for an awesome new level, please let us know!
```

The message explicitly confirms that all currently available Bandit levels have been solved.

## 5. Results

The final connection was successful, and the `README.txt` file confirmed the completion of the OverTheWire Bandit wargame.

No additional password or challenge was provided at this level.

**Final result:** All available levels of OverTheWire Bandit have been completed.
