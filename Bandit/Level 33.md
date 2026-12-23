# Level 32 → Level 33

## 1. Objective

The objective of this level was to escape the restricted shell environment and retrieve the password for the next level.

After connecting to the server, the user is placed inside a special shell called the **Uppercase Shell**, which converts entered commands to uppercase. This prevents normal command execution because Linux command names are case-sensitive.

The challenge was to find a way to escape this restricted environment and execute commands through a normal shell.

## 2. Initial Analysis

The connection to the server was established using SSH:

```bash
ssh -p 2220 bandit32@bandit.labs.overthewire.org
```

After authentication, the server displayed:

```text
WELCOME TO THE UPPERCASE SHELL
```

The `>>` prompt indicated that the session was running inside the restricted shell.

An initial attempt to list the directory contents was unsuccessful:

```text
>> ls
sh: 1: LS: Permission denied
```

The error showed that the command had been converted from `ls` to `LS`.

Since Linux command names are case-sensitive, `LS` is not equivalent to `ls`.

## 3. Approach

The following steps were performed:

1. Connect to the server using SSH.
2. Attempt to execute `ls` inside the Uppercase Shell.
3. Observe that the command is converted to uppercase and cannot be executed.
4. Use `$0` to invoke the shell represented by the current shell's name.
5. Obtain a normal shell prompt.
6. Inspect the available files and identify the `uppershell` executable.
7. Inspect the executable with `file`.
8. Read the password file for Bandit Level 33.

## 4. Commands and Technical Explanation

### 4.1 Connect to the server

```bash
ssh -p 2220 bandit32@bandit.labs.overthewire.org
```

The `ssh` command establishes a secure remote connection.

The arguments are:

- `-p 2220`: Specifies port 2220 instead of the default SSH port 22.
- `bandit32`: The username used to authenticate.
- `bandit.labs.overthewire.org`: The hostname of the OverTheWire server.

After connecting, the Uppercase Shell was displayed.

### 4.2 Attempt to list the directory contents

```text
>> ls
```

The `ls` command normally lists files and directories in the current working directory.

However, the restricted shell converted the command to uppercase before attempting to execute it.

The resulting error was:

```text
sh: 1: LS: Permission denied
```

Linux distinguishes between uppercase and lowercase characters in command names and file paths.

Therefore, `ls` and `LS` are treated as different commands.

### 4.3 Escape the Uppercase Shell

```text
>> $0
```

The `$0` special shell parameter expands to the name or invocation used to start the current shell.

When entered in this environment, it caused another shell process to be invoked, allowing the restricted uppercase command-processing behavior to be bypassed.

The prompt changed from:

```text
>>
```

to:

```text
$
```

This indicated that a normal shell was now available.

The important point is that `$0` was interpreted as a shell parameter rather than as an ordinary command name.

### 4.4 List the available files

```bash
$ ls
```

After escaping the restricted shell, the `ls` command worked normally.

The output was:

```text
uppershell
```

This showed that the current directory contained an executable named `uppershell`.

### 4.5 Inspect the executable

```bash
$ file uppershell
```

The `file` command identifies the type of a file by examining its contents and metadata.

The output was:

```text
uppershell: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=fb9a82a6921a8788d50baa8f8dadd8d35354b5bf, for GNU/Linux 3.2.0, not stripped
```

The output identifies `uppershell` as a 32-bit ELF executable.

Important details:

- `setuid`: The executable has the Set User ID permission bit enabled.
- `ELF`: Executable and Linkable Format, the standard executable format used by Linux.
- `32-bit`: The executable is compiled for a 32-bit architecture.
- `LSB`: Least Significant Byte, indicating little-endian byte order.
- `Intel i386`: The target architecture is the Intel 80386-compatible architecture.
- `dynamically linked`: The executable uses shared libraries.
- `not stripped`: Symbol and other nonessential information has not been removed from the executable.

The executable was the program responsible for providing the restricted shell environment.

### 4.6 Read the next level's password

```bash
$ cat /etc/bandit_pass/bandit33
```

The `cat` command displays the contents of a file.

The path `/etc/bandit_pass/bandit33` identifies the password file associated with Bandit Level 33.

The command successfully displayed the password:

```text
[REDACTED]
```

The password for the next level was successfully retrieved.

## 5. Results

The challenge was completed by escaping the Uppercase Shell using `$0`.

Once a normal shell was available, the `ls`, `file`, and `cat` commands could be executed normally.

The password was retrieved from `/etc/bandit_pass/bandit33`.
