# Level 14 → Level 15

## 1. Objective

The objective of this level is to retrieve the password for `bandit15` by communicating with a service running on the local machine through TCP port `30000`.

The password for the current account, `bandit14`, must be submitted to the service to receive the next password.

## 2. Initial Analysis

I started by connecting to the `bandit14` account using the private SSH key obtained in the previous level.

Once connected, I needed to retrieve the password associated with the current account and submit it to a service listening on localhost.

## 3. Approach

The procedure consisted of the following steps:

1. Connect to `bandit14` using the private SSH key.
2. Retrieve the current account's password from the system password directory.
3. Use Netcat (`nc`) to connect to the service listening on localhost, port `30000`.
4. Submit the current password to the service.
5. Read the response containing the password for the next level.

## 4. Commands and Technical Explanation

### 4.1. Connecting to bandit14

```cmd
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

- `ssh`: Starts the SSH client.
- `-i sshkey.private`: Specifies the private key file used for authentication.
- `bandit14`: The remote username.
- `@bandit.labs.overthewire.org`: Specifies the remote server.
- `-p 2220`: Specifies the SSH port.

### 4.2. Retrieving the current account's password

```bash
bandit14@bandit:~$ cat /etc/bandit_pass/$(whoami)
```

This command reads the password file associated with the currently logged-in Bandit account.

Command breakdown:

- `cat`: Displays the contents of a file.
- `/etc/bandit_pass/`: Directory containing the password files for the Bandit accounts.
- `$(whoami)`: Command substitution. Executes `whoami` and replaces the expression with its output.
- `whoami`: Prints the username of the current logged-in user.

Since the current account is `bandit14`, the command effectively reads:

```bash
bandit14@bandit:~$ cat /etc/bandit_pass/bandit14
```

The output is the password required by the service in the next step. The actual password is intentionally omitted from this documentation.

### 4.3. Connecting to the local service using Netcat

```bash
bandit14@bandit:~$ nc localhost 30000
```

This command establishes a connection to a service running on the local machine.

- `nc`: Starts Netcat, a utility used to read from and write to network connections.
- `localhost`: Refers to the local machine, meaning the same host where the command is executed.
- `30000`: Specifies the TCP port to connect to.

After establishing the connection, the service waits for input.

### 4.4. Submitting the current password

I entered the password retrieved in the previous step into the Netcat connection.

The service responded with:

```text
Correct!
```

This confirmed that the submitted password was valid.

The service then returned the password for the `bandit15` account. The password is omitted from this repository for security reasons.

## 5. Results

The password for `bandit15` was successfully retrieved by submitting the `bandit14` password to the service listening on `localhost:30000`.

This level introduced the use of Netcat to communicate with a local network service and demonstrated how command substitution can dynamically construct a file path using the current username.

## 6. Technical Notes

- **Netcat (`nc`)** is a versatile networking utility that can establish TCP or UDP connections and exchange data.
- **Localhost** refers to the machine on which the command is executed. In this case, the connection is made from the remote Bandit server to a service running on that same server.
- **Port 30000** identifies the service to which Netcat connects.
- **Command substitution (`$(...)`)** allows the output of one command to be used as part of another command.

An important distinction is that the SSH connection was initiated from Windows CMD, while the `cat` and `nc` commands were executed inside the remote Linux shell after logging in.
