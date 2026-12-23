# Level 31 → Level 32

## 1. Objective

The objective of this level was to submit a specific file to the remote Git repository.

Unlike the previous challenges, the password was not hidden in the repository's history, branches, or tags. The task required creating a file with the exact name and content specified in the README, committing it, and pushing it to the remote repository.

The repository instructions specified:

- **File name:** `key.txt`
- **Content:** `May I come in?`
- **Branch:** `master`

After successfully pushing the file, the remote server validated the submission and returned the password for the next level.

## 2. Initial Analysis

The remote repository was accessed through SSH and cloned to the local Windows machine.

After opening the `README.md` file, the following instructions were displayed:

```text
This time your task is to push a file to the remote repository.

Details:
    File name: key.txt
    Content: 'May I come in?'
    Branch: master
```

The instructions clearly indicated that a file named `key.txt` had to be created with the exact content `May I come in?` and pushed to the remote `master` branch.

## 3. Approach

The following steps were performed:

1. Clone the remote repository using Git over SSH.
2. Read the README file to understand the submission requirements.
3. Create `key.txt` with the required content.
4. Force Git to add the file to the staging area.
5. Create a commit containing the new file.
6. Push the commit to the remote `master` branch.
7. Retrieve the password returned by the remote server after successful validation.

## 4. Commands and Technical Explanation

### 4.1 Clone the remote repository

```cmd
git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo
```

The `git clone` command downloads a complete copy of a remote Git repository and creates a corresponding local directory.

The repository URL contains the following components:

- `ssh://`: Specifies the SSH protocol.
- `bandit31-git`: The username used to access the remote repository.
- `bandit.labs.overthewire.org`: The hostname of the OverTheWire server.
- `:2220`: The SSH port used by the Bandit service.
- `/home/bandit31-git/repo`: The path of the remote repository.

The output confirmed that the repository was successfully cloned:

```text
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 4 (delta 0), reused 0 (from 0)
Receiving objects: 100% (4/4), done.
```

### 4.2 Read the README file

```cmd
\Desktop\bandit\repo>type README.md
```

The `type` command displays the contents of a text file in Windows Command Prompt.

The README provided the exact requirements for the submission:

- The file had to be named `key.txt`.
- Its content had to be `May I come in?`.
- It had to be pushed to the `master` branch.

### 4.3 Create the required file

```cmd
\Desktop\bandit\repo>echo May I come in?> key.txt
```

The `echo` command displays text or writes it to standard output.

The `>` redirection operator redirects that output into a file.

In this case:

- `May I come in?` is the required text.
- `>` redirects the output to a file.
- `key.txt` is the destination file.

If the file does not exist, it is created. If it already exists, its previous contents are overwritten.

The command therefore created `key.txt` containing the required message, followed by a newline.

### 4.4 Add the file to the Git staging area

```cmd
\Desktop\bandit\repo>git add -f key.txt
```

The `git add` command stages changes so that they can be included in the next commit.

The `-f` option means *force*.

It forces Git to add the specified file even if it would normally be ignored by a `.gitignore` rule or another ignore mechanism.

The command staged `key.txt` for the next commit.

### 4.5 Create a commit

```cmd
\Desktop\bandit\repo>git commit -m "aggiunto key.txt"
```

The `git commit` command creates a new commit containing the changes currently staged in Git.

The `-m` option allows a commit message to be specified directly in the command.

In this case:

- `-m`: Specifies the commit message.
- `"aggiunto key.txt"`: Describes the change included in the commit.

Git confirmed that the commit was created successfully:

```text
[master 0641f45] aggiunto key.txt
 1 file changed, 1 insertion(+), 1 deletion(-)
```

The output indicates that:

- The commit was created on the `master` branch.
- `0641f45` is the abbreviated commit hash.
- One file was changed.
- Git reported one insertion and one deletion.

### 4.6 Push the commit to the remote repository

```cmd
\Desktop\bandit\repo>git push origin master
```

The `git push` command sends local commits to a remote repository.

The command contains two arguments:

- `origin`: The default name assigned to the remote repository when it was cloned.
- `master`: The branch receiving the pushed commits.

The command therefore uploaded the local commit to the remote repository's `master` branch.

The output confirmed that Git successfully transferred the objects:

```text
Enumerating objects: 13, done.
Counting objects: 100% (13/13), done.
Delta compression using up to 12 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (12/12), 1014 bytes | 507.00 KiB/s, done.
Total 12 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
```

The remote server then executed its validation process:

```text
remote: ### Attempting to validate files... ####
remote:
remote: .oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.
remote:
remote: Well done! Here is the password for the next level:
remote: [REDACTED]
```

The validation was successful, and the server returned the password for the next level.

## 5. Results

The challenge was completed by creating the required `key.txt` file, staging it, committing the change, and pushing the commit to the remote `master` branch.

The remote repository validated the submitted file and returned the password for Bandit Level 32.
