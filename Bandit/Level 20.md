# Level 19 → Level 20

## 1. Objective

The objective of this level is to retrieve the password for `bandit20` by using a specially configured executable available in the home directory of the `bandit19` account.

The executable, named `bandit20-do`, allows commands to be executed with the privileges of another user.

## 2. Initial Analysis

After connecting to the `bandit19` account, I listed the contents of the home directory, including file permissions and ownership information.

The output showed an executable named `bandit20-do`.

I then used the `file` command to inspect its type and identify its executable format and SUID configuration.

## 3. Approach

The procedure consisted of the following steps:

1. Connect to the `bandit19` account using SSH.
2. Inspect the home directory and identify the `bandit20-do` executable.
3. Examine its file type and permissions.
4. Execute the program without arguments to understand how it works.
5. Use the executable to run `whoami` and verify which user context it provides.
6. Execute `cat` through the program to read the password file belonging to `bandit20`.

## 4. Commands and Technical Explanation

### 4.1. Connecting to bandit19

```bash
ssh -p 2220 bandit19@bandit.labs.overthewire.org
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-p 2220`: Specifies the SSH port.
- `bandit19`: The username used for authentication.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.

### 4.2. Listing files and permissions

```bash
bandit19@bandit:~$ ls -l
```

The `ls -l` command displays files in long format, including permissions, ownership, file size and modification date.

The output was:

```text
total 16
-rwsr-x--- 1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do
```

The important details are:

- `-rwsr-x---`: File permissions, including the SUID bit.
- `bandit20`: The owner of the executable.
- `bandit19`: The group associated with the file.
- `14880`: The file size in bytes.
- `bandit20-do`: The executable filename.

The `s` in the owner's execute position indicates that the SUID permission is enabled.

This means that when the executable is run, it operates with the effective user ID of its owner, `bandit20`, rather than the privileges of the user who launched it.

### 4.3. Inspecting the executable

```bash
bandit19@bandit:~$ file bandit20-do
```

The `file` command identifies the type of a file by examining its contents.

The output identified the executable as:

```text
bandit20-do: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=263f71465a75a599f568ae40f1caca2a9e937892, for GNU/Linux 3.2.0, not stripped
```

Important details:

- `setuid`: Confirms that the executable has the SUID property.
- `ELF`: Executable and Linkable Format, the standard executable format used by Linux.
- `32-bit`: Indicates that the executable is compiled for a 32-bit architecture.
- `Intel i386`: Identifies the target architecture.
- `dynamically linked`: Indicates that the executable uses shared libraries.
- `not stripped`: Indicates that debugging and symbol information has not been completely removed.

The most relevant information for this level is the `setuid` property.

### 4.4. Executing the program without arguments

```bash
bandit19@bandit:~$ ./bandit20-do
```

The `./` prefix specifies that the executable should be launched from the current directory.

The program displayed:

```text
Run a command as another user.
  Example: ./bandit20-do whoami
```

This message explains that the program accepts another command as an argument and executes it using its configured privileges.

### 4.5. Verifying the effective user

```bash
bandit19@bandit:~$ ./bandit20-do whoami
```

Command breakdown:

- `./bandit20-do`: Executes the SUID program from the current directory.
- `whoami`: The command passed as an argument. It displays the username associated with the effective user ID.

The output was:

```text
bandit20
```

This confirms that the command was executed with the effective privileges of `bandit20`.

### 4.6. Reading the bandit20 password file

```bash
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
```

This command uses the SUID executable to run `cat` with the privileges of `bandit20`.

Command breakdown:

- `./bandit20-do`: Executes the program with its SUID privileges.
- `cat`: The command passed to the executable, used to display file contents.
- `/etc/bandit_pass/bandit20`: The path to the password file associated with the `bandit20` account.

Since the executable runs with the effective user ID of `bandit20`, it can access the corresponding password file.

The command returned the password for the next level. The actual password is intentionally omitted from this documentation.

## 5. Results

The password for `bandit20` was successfully retrieved by using the `bandit20-do` executable.

The `whoami` command confirmed that the executable runs commands with the effective privileges of its owner, `bandit20`.

## 6. Technical Notes

- **SUID (Set User ID):** A special permission bit that allows an executable to run with the effective user ID of its file owner.
- **Effective User ID (EUID):** The identity used by the operating system when checking permissions for a process.
- **`ls -l`:** Displays file permissions and ownership, making it possible to identify special permission bits such as SUID.
- **`file`:** Identifies file formats and provides information about executable files.
- **`./`:** Specifies that a program should be executed from the current directory.
