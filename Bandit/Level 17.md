# Level 16 → Level 17

## 1. Objective

The objective of this level is to identify the correct service running on a port between `31000` and `32000`, submit the current password, and retrieve an SSH private key.

The private key can then be used to authenticate as `bandit17` and access the next level.

## 2. Initial Analysis

After connecting to the `bandit16` account, I needed to identify which service was listening on the available ports in the specified range.

Since the correct port was not provided, I used Nmap to scan the local machine and identify the services running on those ports.

The next step was to test the services that supported SSL/TLS using OpenSSL.

## 3. Approach

The procedure consisted of the following steps:

1. Connect to the `bandit16` account using SSH.
2. Scan TCP ports `31000–32000` on localhost with Nmap.
3. Identify the ports running SSL/TLS services.
4. Test the identified ports using OpenSSL.
5. Use the `-ign_eof` option to keep the connection open while interacting with the correct service.
6. Retrieve the SSH private key returned by the service.
7. Copy the private key into a local file on Windows.
8. Restrict the file permissions using `icacls`.
9. Use the private key to authenticate as `bandit17`.

## 4. Commands and Technical Explanation

### 4.1. Connecting to bandit16

```bash
ssh -p 2220 bandit16@bandit.labs.overthewire.org
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-p 2220`: Specifies the SSH port.
- `bandit16`: The username used for authentication.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.

### 4.2. Scanning the local ports with Nmap

```bash
bandit16@bandit:~$ nmap -sV -p 31000-32000 localhost
```

This command scans the TCP ports between `31000` and `32000` on the local machine and attempts to identify the services and their versions.

Command breakdown:

- `nmap`: Network exploration and port-scanning tool.
- `-sV`: Enables service and version detection. Nmap sends probes to identify which service is running on an open port.
- `-p 31000-32000`: Specifies the port range to scan, including ports `31000` and `32000`.
- `localhost`: Specifies the target machine, in this case the local host.

The scan identified the following open ports:

| Port | State | Service |
|---|---|---|
| 31046 | open | echo |
| 31518 | open | ssl/echo |
| 31691 | open | echo |
| 31790 | open | ssl/unknown |
| 31960 | open | echo |

The important results were ports `31518` and `31790`, since both were identified as SSL/TLS services.

### 4.3. Testing the service on port 31518

```bash
bandit16@bandit:~$ openssl s_client -connect localhost:31518
```

This command establishes an SSL/TLS connection to port `31518`.

Command breakdown:

- `openssl`: The OpenSSL command-line toolkit.
- `s_client`: Starts the SSL/TLS client.
- `-connect`: Specifies the destination host and port.
- `localhost:31518`: Connects to port `31518` on the local machine.

After establishing the connection, I submitted the current password.

The service did not return the expected private key. This port was identified by Nmap as an SSL echo service, so it was not the correct service for this level.

### 4.4. Testing the service on port 31790

```bash
bandit16@bandit:~$ openssl s_client -connect localhost:31790
```

This command establishes an SSL/TLS connection to port `31790`.

After connecting, I submitted the current password. The service returned a response, but the connection closed before the interaction could be completed.

I also tried submitting additional input, but the service responded with:

```text
Wrong! Please enter the correct current password.
```

This indicated that the interaction was not proceeding as expected.

### 4.5. Keeping the connection open with -ign_eof

To prevent the connection from closing when the input stream reached EOF, I used the `-ign_eof` option:

```bash
bandit16@bandit:~$ openssl s_client -ign_eof -connect localhost:31790
```

Command breakdown:

- `openssl`: Starts the OpenSSL command-line toolkit.
- `s_client`: Starts the SSL/TLS client.
- `-ign_eof`: Tells the client to ignore the end-of-file condition on standard input instead of closing the connection when EOF is encountered.
- `-connect localhost:31790`: Specifies the local host and destination port.

After establishing the connection, I submitted the current password again.

This time, the service responded with:

```text
Correct!
```

It then returned an OpenSSH private key.

The private key is intentionally omitted from this documentation.

### 4.6. Saving the private key on Windows

I copied the complete private key returned by the service and pasted it into a new file using Windows Notepad.

The file was saved locally as:

```text
openssh.chiave.txt
```

The file contains the OpenSSH private key, including its beginning and ending markers.

**Security note:** The private key must remain confidential. It should never be committed to GitHub or shared publicly.

### 4.7. Removing inherited file permissions

Before using the private key with SSH on Windows, I restricted its permissions using `icacls`.

```cmd
Desktop>icacls openssh.chiave.txt /inheritance:r
```

Command breakdown:

- `icacls`: Windows command-line utility used to display and modify file and directory permissions (ACLs).
- `openssh.chiave.txt`: The local private-key file.
- `/inheritance:r`: Removes inherited permissions from the file.

The command completed successfully.

### 4.8. Granting full control to the current user

Next, I assigned full control of the file to the current Windows user:

```cmd
Desktop>icacls openssh.chiave.txt /grant:r "%USERNAME%:(F)"
```

Command breakdown:

- `icacls`: Windows utility for managing access control lists.
- `openssh.chiave.txt`: The file whose permissions are being modified.
- `/grant:r`: Grants the specified permissions and replaces any previously explicitly granted permissions for that user.
- `%USERNAME%`: Windows environment variable containing the current username.
- `(F)`: Grants Full Control permissions.

This ensures that the current user has full control over the private-key file.

These permission changes help prevent SSH from rejecting a private key because it is accessible to other users.

### 4.9. Connecting to bandit17 using the private key

After preparing the file and adjusting its permissions, I used it to authenticate as `bandit17`:

```cmd
Desktop>ssh -i openssh.chiave.txt bandit17@bandit.labs.overthewire.org -p 2220
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-i openssh.chiave.txt`: Specifies the private key file used for authentication.
- `bandit17`: The username of the account I wanted to access.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.
- `-p 2220`: Specifies the SSH port.

The connection was successful, and I gained access to the `bandit17` account.

## 5. Results

The correct service was identified on port `31790`.

By using OpenSSL with the `-ign_eof` option, I was able to submit the current password and retrieve an OpenSSH private key.

After copying the key to Windows and configuring its file permissions with `icacls`, I successfully authenticated as `bandit17`.

## 6. Technical Notes

- **Nmap service detection (`-sV`):** Helps identify the services running on open ports, making it easier to distinguish between different network services.
- **SSL/TLS services:** The `ssl/` prefix in Nmap's output indicates that the service uses SSL/TLS.
- **OpenSSL `s_client`:** Allows users to establish SSL/TLS connections and interact with services over an encrypted channel.
- **`-ign_eof`:** Prevents OpenSSL from closing the connection simply because standard input reaches EOF. This can be useful when the connection needs to remain open for further interaction.
- **Windows ACLs:** SSH clients may reject private keys if their permissions allow access by other users. `icacls` can be used to restrict access to the key file.
- **SSH private keys:** A private key provides an alternative authentication method to passwords and must be protected carefully.
