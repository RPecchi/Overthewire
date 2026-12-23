# Level 30 → Level 31

## 1. Objective

The objective of this level was to retrieve the password for the next Bandit level from a Git repository.

The repository's README file contained only a message indicating that it was empty. Therefore, the Git references had to be inspected to find other objects containing useful information.

The password was stored in a Git tag named `secret`.

## 2. Initial Analysis

The remote repository was accessible through SSH.

After cloning it, the `README.md` file contained the following message:

```text
just an epmty file... muahaha
```

Since the file did not contain the password, the next step was to inspect the repository's references and look for other Git objects.

## 3. Approach

The following steps were performed:

1. Clone the remote repository using Git over SSH.
2. Read the README file.
3. Display the repository references using `git show-ref`.
4. List the available tags using `git tag -l`.
5. Display the object associated with the `secret` tag using `git show secret`.
6. Retrieve the password from the displayed output.

## 4. Commands and Technical Explanation

### 4.1 Clone the remote repository

```cmd
git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo
```

The `git clone` command downloads a complete copy of a remote Git repository and creates a local directory containing its files and Git metadata.

The SSH URL contains the following components:

- `ssh://`: Specifies the SSH protocol.
- `bandit30-git`: The username used to access the remote repository.
- `bandit.labs.overthewire.org`: The hostname of the OverTheWire server.
- `:2220`: The SSH port used by the Bandit service.
- `/home/bandit30-git/repo`: The path of the remote repository.

The output confirmed that the repository was successfully cloned:

```text
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Total 4 (delta 0), reused 0 (from 0)
Receiving objects: 100% (4/4), done.
```

### 4.2 Read the README file

```cmd
\Desktop\bandit\repo>type readme.md
```

The `type` command displays the contents of a text file in Windows Command Prompt.

The output was:

```text
just an epmty file... muahaha
```

The file contained no useful information about the password.

This indicated that the information might be stored elsewhere in the Git repository.

### 4.3 Inspect the repository references

```cmd
\Desktop\bandit\repo>git show-ref
```

The `git show-ref` command displays references stored in the repository, together with the object IDs to which they point.

Git references are names that identify specific Git objects, such as commits or tags.

The output was:

```text
95fc519a42e9776d4a68c68de2c0f8e3931e09c5 refs/heads/master
95fc519a42e9776d4a68c68de2c0f8e3931e09c5 refs/remotes/origin/HEAD
95fc519a42e9776d4a68c68de2c0f8e3931e09c5 refs/remotes/origin/master
6a76bc87a774031428feb5cc910568293c335545 refs/tags/secret
```

The output revealed four references:

- `refs/heads/master`: The local `master` branch.
- `refs/remotes/origin/HEAD`: The remote repository's default branch reference.
- `refs/remotes/origin/master`: The remote-tracking `master` branch.
- `refs/tags/secret`: A Git tag named `secret`.

The last entry was particularly interesting because it revealed a tag that was not immediately visible in the README file.

The object ID preceding each reference is the identifier of the Git object associated with it.

### 4.4 List the available tags

```cmd
C:\Users\<username>\Desktop\bandit\repo>git tag -l
```

The `git tag` command manages and displays tags in a Git repository.

The `-l` option means *list* and displays the available tags.

The output was:

```text
secret
```

This confirmed that the repository contained a tag named `secret`.

Git tags are references used to identify specific points or objects in a repository. They are commonly used to mark releases, versions, or other important points in a project's history.

### 4.5 Display the secret tag

```cmd
C:\Users\<username>\Desktop\bandit\repo>git show secret
```

The `git show` command displays information about a Git object, such as a commit, tag, or other referenced object.

The argument `secret` specifies the tag to inspect.

The output revealed the password:

```text
PASSWORD: [REDACTED]
```

The password for the next Bandit level was successfully retrieved.

## 5. Results

The challenge was completed by discovering and inspecting the `secret` tag.

The `git show-ref` command revealed the existence of the tag, `git tag -l` confirmed its name, and `git show secret` displayed the information associated with it.
