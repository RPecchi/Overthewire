# Level 26 → Level 27

## 1. Objective

The goal of this level is to retrieve the password for the `bandit27` user.

The challenge provides an executable named `bandit27-do`, which has the SUID permission enabled.

The objective is to understand how this executable works and use it to execute a command with the privileges of `bandit27`, allowing access to the corresponding password file.

## 2. Initial Analysis

After connecting to the server as `bandit26` using the previously obtained SSH private key, I listed the contents of the home directory.

I identified an executable named `bandit27-do` and a file named `text.txt`.

I then used the `file` command to inspect the executable. The `file` output identified it as a 32-bit ELF executable with the SUID bit set.

To understand its purpose, I executed it without arguments. It displayed a usage message explaining that it can run a command as another user.

I then tested it with the `id` command to verify which user privileges were used during execution.

The output showed that the effective user ID (`euid`) was `bandit27`, confirming that the SUID mechanism was working.

## 3. Approach

The solution involved the following steps:

1. Connect to the server as `bandit26` using the SSH private key.
2. List the contents of the home directory and identify `bandit27-do`.
3. Inspect the executable using the `file` command.
4. Execute the program without arguments to understand its usage.
5. Run `id` through the executable to verify the effective user identity.
6. Attempt to execute `bandit27` directly through the program, which resulted in a permission error.
7. Use the executable to run `cat` on `/etc/bandit_pass/bandit27`.
8. Retrieve the password from the command output.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -i chiave.bandit26 -p 2220 bandit26@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection.
- `-i chiave.bandit26`: Specifies the private key used for authentication.
- `-p 2220`: Specifies the SSH port.
- `bandit26@bandit.labs.overthewire.org`: Specifies the username and remote server.

### 4.2. Listing the home directory

```bash
ls
```

Lists the contents of the current directory.

The output showed:

```text
bandit27-do  text.txt
```

The executable `bandit27-do` was the relevant file for this challenge.

### 4.3. Identifying the executable

```bash
file bandit27-do
```

- `file`: Identifies the type and format of a file by examining its contents.
- `bandit27-do`: The executable being inspected.

The output identified it as:

```text
bandit27-do: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=..., for GNU/Linux 3.2.0, not stripped
```

Technical explanation:

- `setuid`: Indicates that the executable has the Set User ID permission enabled.
- `ELF`: Executable and Linkable Format, the standard executable format used by Linux.
- `32-bit`: Indicates that the executable is compiled for a 32-bit architecture.
- `LSB`: Least Significant Byte, describing the byte order.
- `Intel i386`: Identifies the target architecture.
- `dynamically linked`: Indicates that the executable uses shared libraries.
- `interpreter`: Specifies the dynamic linker used to load the required libraries.
- `not stripped`: Indicates that some symbol and debugging information has not been removed.

The important detail is the SUID permission, which allows the executable to run with the effective user ID of its owner.

### 4.4. Executing the program without arguments

```bash
./bandit27-do
```

- `./`: Specifies that the executable is located in the current directory.
- `bandit27-do`: The executable being launched.

The program displayed:

```text
Run a command as another user.
  Example: ./bandit27-do id
```

This message revealed that the executable expects a command as an argument.

### 4.5. Verifying the effective user with id

```bash
./bandit27-do id
```

- `./bandit27-do`: Executes the SUID program.
- `id`: Command passed as an argument to the executable.

The output was:

```text
uid=11026(bandit26) gid=11026(bandit26) euid=11027(bandit27) groups=11026(bandit26)
```

Technical explanation:

- `uid=11026(bandit26)`: The real user ID is still `bandit26`.
- `gid=11026(bandit26)`: The primary group ID is `bandit26`.
- `euid=11027(bandit27)`: The effective user ID is `bandit27`.
- `groups=11026(bandit26)`: Displays the supplementary group information associated with the process.

The effective user ID is particularly important because Linux uses it when checking permissions for many operations.

This confirms that the command executed through `bandit27-do` has the effective privileges of `bandit27`.

### 4.6. Attempting to execute bandit27 directly

```bash
./bandit27-do bandit27
```

The command returned:

```text
env: 'bandit27': Permission denied
```

This happened because `bandit27` was interpreted as the name of a command to execute, not as a request to start a shell or switch users.

The executable attempts to run the supplied command, but `bandit27` is not an executable command available in this context.

### 4.7. Reading the bandit27 password file

```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

- `./bandit27-do`: Executes the SUID program with the effective privileges of `bandit27`.
- `cat`: Command passed to the executable.
- `/etc/bandit_pass/bandit27`: Path to the password file belonging to `bandit27`.

Because the command runs with the effective user ID of `bandit27`, it can access the corresponding password file.

The output displayed the password for the next level.

## 5. Results

The password for `bandit27` was successfully retrieved.

The key to solving this level was understanding how SUID works and recognizing that the `bandit27-do` executable allows commands to be executed with the effective privileges of its owner.
