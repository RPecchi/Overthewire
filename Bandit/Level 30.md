# Level 29 → Level 30

## 1. Objective

The objective of this level was to retrieve the password for the next Bandit level from a Git repository.

The current `README.md` file did not contain the password. The repository had multiple branches, so the task required inspecting the available branches and switching to a different one to find the relevant information.

## 2. Initial Analysis

The remote Git repository was accessible through SSH.

After cloning the repository, the `README.md` file contained notes for Bandit Level 30 and the following placeholder:

```text
- password: <no passwords in production!>
```

Since the password was not available in the current file, the next step was to investigate the repository's branches.

## 3. Approach

The following steps were performed:

1. Clone the remote repository using Git over SSH.
2. Read the current `README.md` file.
3. List all local and remote branches using `git branch -a`.
4. Identify the available remote branches.
5. Switch to the `origin/dev` branch using `git checkout origin/dev`.
6. Inspect the changes displayed after switching branches and retrieve the password.

## 4. Commands and Technical Explanation

### 4.1 Clone the remote repository

```cmd
\Desktop\bandit>git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
```

The `git clone` command downloads a complete copy of a remote Git repository and creates a local directory containing the repository.

The SSH URL is composed of the following elements:

- `ssh://`: Specifies the SSH protocol.
- `bandit29-git`: The username used to access the remote repository.
- `bandit.labs.overthewire.org`: The hostname of the OverTheWire server.
- `:2220`: The SSH port used by the Bandit service.
- `/home/bandit29-git/repo`: The path of the remote repository.

The output confirmed that the repository was successfully cloned:

```text
remote: Enumerating objects: 16, done.
remote: Counting objects: 100% (16/16), done.
remote: Compressing objects: 100% (11/11), done.
remote: Total 16 (delta 2), reused 0 (from 0)
Receiving objects: 100% (16/16), 1.44 KiB | 737.00 KiB/s, done.
Resolving deltas: 100% (2/2), done.
```

### 4.2 Read the current README file

```cmd
\Desktop\bandit\repo>type readme.md
```

The `type` command displays the contents of a text file in Windows Command Prompt.

The output was:

```text
# Bandit Notes
Some notes for bandit30 of bandit.

## credentials

- username: bandit30
- password: <no passwords in production!>
```

The README file contained the username for the next level, but the password was replaced by a placeholder.

This indicated that the password might be available in another branch of the repository.

### 4.3 List all available branches

```cmd
\Desktop\bandit\repo> git branch -a
```

The `git branch` command displays the branches in a Git repository.

The `-a` option means *all*, so Git displays both local branches and remote-tracking branches.

The output was:

```text
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
  remotes/origin/sploits-dev
```

The output revealed three remote branches:

- `origin/master`
- `origin/dev`
- `origin/sploits-dev`

The asterisk (`*`) indicates the branch currently checked out, which was `master`.

The entry `origin/HEAD -> origin/master` indicates that the remote repository's default branch points to `master`.

The `origin/` prefix identifies branches associated with the remote repository named `origin`.

The presence of the `dev` branch suggested that it could contain a different version of the repository and potentially the missing password.

### 4.4 Switch to the remote dev branch

```cmd
\Desktop\bandit\repo>git checkout origin/dev
```

The `git checkout` command changes the current working tree to the specified branch or commit.

In this case, `origin/dev` refers to the remote-tracking branch corresponding to the remote repository's `dev` branch.

Git switched to that revision and displayed the differences in the README file:

```diff
- username: bandit30
-- password: <no passwords in production!>
+- password: [REDACTED]
```

The diff markers indicate the changes between the previous and the newly checked-out version:

- `-`: A line present in the previous version but removed in the new version.
- `+`: A line added in the new version.

The new version contained the actual password for Bandit Level 30.

## 5. Results

The challenge was completed by inspecting the remote branches and switching from the default `master` branch to `origin/dev`.

The password was present in the README file version associated with the `dev` branch.
