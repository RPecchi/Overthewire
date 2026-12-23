# Level 28 → Level 29

## 1. Objective

The objective of this level was to retrieve the password for the next Bandit level from a Git repository.

Unlike the previous challenge, the password was not directly available in the current contents of the repository's README file. The Git commit history had to be inspected to find information that had been removed or modified.

## 2. Initial Analysis

The challenge provided access to a remote Git repository through SSH.

The repository was cloned to the local Windows machine using Git. After inspecting its contents, the `README.md` file contained some notes about the level and a placeholder instead of the actual password.

This suggested that the Git history could contain earlier versions of the file with additional information.

## 3. Approach

The following steps were performed:

1. Clone the remote repository using Git over SSH.
2. Enter the local repository directory.
3. List the repository contents.
4. Read the current `README.md` file.
5. Inspect the Git commit history, including the changes introduced by each commit, using `git log -p`.

The last command revealed the password in the repository's historical changes.

## 4. Commands and Technical Explanation

### 4.1 Clone the remote repository

```cmd
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
```

The `git clone` command downloads a complete copy of a remote Git repository and creates a corresponding local directory.

The repository URL contains the following components:

- `ssh://`: Specifies the SSH protocol.
- `bandit28-git`: The username used to access the remote repository.
- `bandit.labs.overthewire.org`: The hostname of the OverTheWire server.
- `:2220`: The SSH port used by the Bandit service.
- `/home/bandit28-git/repo`: The path of the remote repository.

The output confirmed that the repository was successfully downloaded:

```text
remote: Enumerating objects: 9, done.
remote: Counting objects: 100% (9/9), done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 9 (delta 2), reused 0 (from 0)
Receiving objects: 100% (9/9), 799 bytes | 79.00 KiB/s, done.
Resolving deltas: 100% (2/2), done.
```

The messages describe Git's process of retrieving repository objects and resolving the relationships between them.

### 4.2 Enter the repository directory

```cmd
Desktop\bandit>cd repo
```

The `cd` command changes the current working directory.

After executing it, the terminal was located inside the newly cloned `repo` directory.

### 4.3 List the repository contents

```cmd
\Desktop\bandit\repo>dir
```

The `dir` command lists the files and directories in the current Windows directory.

The output showed the following entries:

```text
20/12/2026  18:49    <DIR>          .
20/12/2026  18:49    <DIR>          ..
20/12/2026  18:49               119 README.md
               1 File            119 byte
```

The repository contained one file named `README.md`, with a size of 119 bytes.

The entries `.` and `..` represent the current directory and its parent directory, respectively.

### 4.4 Read the current README file

```cmd
\Desktop\bandit\repo>type readme.md
```

The `type` command displays the contents of a text file in Windows Command Prompt.

The output was:

```text
# Bandit Notes
Some notes for level29 of bandit.

## credentials

- username: bandit29
- password: xxxxxxxxxx
```

The file contained notes for Bandit Level 29 and the username `bandit29`, but the password was replaced by a sequence of `x` characters.

Since the actual password was not present in the current version of the file, the next step was to inspect the repository's commit history.

### 4.5 Inspect the Git commit history and changes

```cmd
\Desktop\bandit\repo>git log -p
```

The `git log` command displays the commit history of a Git repository.

The `-p` option enables the patch view, showing the changes introduced by each commit.

This is particularly useful when investigating a repository because it allows previous versions of tracked files to be examined, including information that may have been removed from the current version.

By inspecting the historical changes, the actual password was found in the Git output:

```text
password: [REDACTED]
```

The password had therefore been exposed in the repository's commit history even though it was no longer visible in the current `README.md` file.

## 5. Results

The challenge was completed by examining the Git commit history rather than relying only on the current contents of the repository.
