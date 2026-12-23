# Level 27 → Level 28

## 1. Objective

The objective of this level was to retrieve the password for the next Bandit level from a remote Git repository.

The repository was accessible through SSH on the OverTheWire server. The task required cloning the repository to the local machine and inspecting its contents.

## 2. Initial Analysis

Before starting the challenge, Git was installed on the Windows machine using the official installer:

https://git-scm.com/install/windows

The repository was provided by the challenge and could be accessed using the `bandit27-git` account on the OverTheWire server.

## 3. Approach

The approach consisted of the following steps:

1. Clone the remote repository using Git over SSH.
2. Enter the newly created local repository directory.
3. List the repository contents.
4. Read the `README` file to retrieve the password.

## 4. Commands and Technical Explanation

### 4.1 Clone the remote repository

```cmd
Desktop\bandit>git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```

The `git clone` command creates a local copy of an existing Git repository.

The repository URL uses the SSH protocol and contains the following components:

- `ssh://`: Specifies that the SSH protocol must be used.
- `bandit27-git`: The remote username used to authenticate.
- `bandit.labs.overthewire.org`: The hostname of the OverTheWire server.
- `:2220`: The SSH port used by the Bandit service.
- `/home/bandit27-git/repo`: The path of the remote repository on the server.

Git successfully connected to the remote server and downloaded the repository objects.

The output confirmed that the cloning operation completed successfully:

```text
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (from 0)
Receiving objects: 100% (3/3), done.
```

Git created a local directory named `repo` containing the cloned repository.

### 4.2 Verify the local directory

```cmd
\Desktop\bandit>dir
```

The `dir` command lists the contents of the current Windows directory.

The output showed the newly created `repo` directory:

```text
20/12/2026  18:41    <DIR>          repo
```

### 4.3 Enter the repository directory

```cmd
\Desktop\bandit>cd repo
```

The `cd` command changes the current working directory.

After executing it, the prompt showed that the current directory was now `repo`.

### 4.4 List the repository contents

```cmd
\Desktop\bandit\repo>dir
```

The command displayed the files contained in the cloned repository.

The output showed one file named `README`:

```text
20/12/2026  18:41                69 README
               1 File             69 byte
```

The file was 69 bytes in size.

### 4.5 Read the README file

```cmd
\Desktop\bandit\repo>type readme
```

The `type` command is a Windows Command Prompt utility used to display the contents of a text file.

Windows file systems are generally case-insensitive, so `readme` successfully refers to the file named `README`.

The command displayed the following message:

```text
The password to the next level is: [REDACTED]
```

The password for the next level was successfully retrieved.

## 5. Results

The challenge was completed by cloning the remote Git repository over SSH and inspecting its `README` file.
