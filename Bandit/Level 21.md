# Level 20 → Level 21

## 1. Objective

The objective of this level is to retrieve the password for `bandit21` by using the `suconnect` executable.

The program connects to a specified TCP port on localhost and checks whether the password received from the other side matches the current account's password.

If the password is correct, the program sends the next password back through the established connection.

## 2. Initial Analysis

After connecting to the `bandit20` account, I inspected the contents of the home directory.

The output showed an executable named `suconnect`.

I then used the `file` command to inspect the executable and identify its SUID configuration.

Finally, I executed the program without arguments to understand how it works and which parameters it requires.

The program indicated that it needs a port number and that it connects to localhost using TCP.

## 3. Approach

To complete this level, I used **Termux to split the terminal into two separate terminal sessions**, allowing me to work with two terminals simultaneously while remaining connected to the same `bandit20` account.

The two terminals were used for different purposes:

- **Terminal 1:** Used to start Netcat in listening mode and wait for an incoming TCP connection.
- **Terminal 2:** Used to execute the `suconnect` program and initiate the connection to the listener.

The procedure was performed in the following order:

1. Connect to the `bandit20` account using SSH.
2. Inspect the `suconnect` executable and its permissions.
3. Execute the program without arguments to read its usage instructions.
4. Use Termux to split the terminal into two separate sessions.
5. In Terminal 1, start a Netcat listener on localhost, port `30500`.
6. In Terminal 2, execute `suconnect` and specify port `30500`.
7. The `suconnect` program connects to the Netcat listener and sends the current password.
8. Netcat receives the password and displays it in Terminal 1.
9. The program verifies the password and sends the next password back through the connection.

Using Termux to keep both terminal sessions open simultaneously made it possible to manage the listener and the client independently.

## 4. Commands and Technical Explanation

### 4.1. Connecting to bandit20

```bash
ssh -p 2220 bandit20@bandit.labs.overthewire.org
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-p 2220`: Specifies the SSH port.
- `bandit20`: The username used for authentication.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.

### 4.2. Listing files and permissions

```bash
bandit20@bandit:~$ ls -l
```

The `ls -l` command displays files in long format, including permissions, ownership, file size and modification date.

The output showed:

```text
total 16
-rwsr-x--- 1 bandit21 bandit20 15604 Oct 25 13:37 suconnect
```

The important details are:

- `-rwsr-x---`: File permissions, including the SUID bit.
- `bandit21`: The owner of the executable.
- `bandit20`: The group associated with the file.
- `15604`: The file size in bytes.
- `suconnect`: The executable filename.

The `s` in the owner's execute position indicates that the SUID permission is enabled.

This means that when the executable is run, it operates with the effective user ID of its owner, `bandit21`.

### 4.3. Inspecting the executable

```bash
bandit20@bandit:~$ file suconnect
```

The `file` command identifies the type of a file by examining its contents.

The output identified the executable as:

```text
suconnect: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=f5f4e327efe53d15fcf0c0fb08324d5f939ac4f0, for GNU/Linux 3.2.0, not stripped
```

Important details:

- `setuid`: Confirms that the executable has the SUID property.
- `ELF`: Executable and Linkable Format, the standard executable format used by Linux.
- `32-bit`: Indicates that the executable targets a 32-bit architecture.
- `Intel i386`: Identifies the target architecture.
- `dynamically linked`: Indicates that the executable uses shared libraries.
- `not stripped`: Indicates that debugging and symbol information has not been completely removed.

The most relevant information is the `setuid` property, which allows the program to operate with the effective privileges of `bandit21`.

### 4.4. Executing suconnect without arguments

```bash
bandit20@bandit:~$ ./suconnect
```

The `./` prefix specifies that the executable should be launched from the current directory.

The program displayed:

```text
Usage: ./suconnect <portnumber>
This program will connect to the given port on localhost using TCP. If it receives the correct password from the other side, the next password is transmitted back.
```

This message explains how the program works:

- It requires a port number as an argument.
- It connects to localhost using TCP.
- It expects to receive the current password from the other side.
- If the password is correct, it sends the next password back through the connection.

### 4.5. Starting the Netcat listener – Terminal 1

In the first Termux terminal, I started Netcat in listening mode:

```bash
bandit20@bandit:~$ nc -lv -s localhost -p 30500
```

Command breakdown:

- `nc`: Starts Netcat, a utility used to establish TCP or UDP connections.
- `-l`: Enables listening mode, waiting for an incoming connection.
- `-v`: Enables verbose output, displaying additional connection information.
- `-s localhost`: Specifies the local source address to bind to.
- `-p 30500`: Specifies the local port on which Netcat listens.

The listener displayed:

```text
Listening on localhost 30500
```

At this point, Netcat was waiting for an incoming TCP connection on port `30500`.

**Important:** The listener must be started before executing `suconnect` in the second terminal.

### 4.6. Executing suconnect – Terminal 2

In the second Termux terminal, I executed:

```bash
bandit20@bandit:~$ ./suconnect 30500
```

Command breakdown:

- `./suconnect`: Executes the SUID program from the current directory.
- `30500`: Specifies the TCP port to which the program must connect.

The program established a connection to the Netcat listener running in the first terminal.

It then sent the current `bandit20` password through the TCP connection.

### 4.7. Receiving and verifying the password – Terminal 1 and Terminal 2

After the connection was established, the first terminal displayed:

```text
Connection received on localhost 50402
[REDACTED]
```

This confirms that Netcat received the connection and the password sent by `suconnect`.

The second terminal displayed:

```text
Read: [REDACTED]
Password matches, sending next password
```

The program successfully verified the submitted password and transmitted the password for `bandit21` through the same TCP connection.

The password was received in the first terminal, where Netcat was listening.

The actual password is intentionally omitted from this documentation.

## 5. Results

The password for `bandit21` was successfully retrieved by establishing a TCP connection between `suconnect` and a Netcat listener running on localhost, port `30500`.

The first terminal acted as the TCP listener, while the second terminal executed `suconnect` and initiated the connection.

The program verified the current password and returned the next password through the established connection.

## 6. Technical Notes

- **Netcat (`nc`):** A networking utility that can establish TCP or UDP connections and exchange data.
- **Listening mode (`-l`):** Allows Netcat to wait for incoming connections on a specified port.
- **Verbose mode (`-v`):** Displays additional information about the connection.
- **Localhost:** Refers to the local machine. Both processes communicate through the same host.
- **TCP:** Transmission Control Protocol, which provides a reliable, connection-oriented communication channel.
- **SUID:** Allows an executable to run with the effective user ID of its owner.
- **Two-terminal workflow:** Using two separate terminal sessions makes it possible to run a listener and a client simultaneously.
