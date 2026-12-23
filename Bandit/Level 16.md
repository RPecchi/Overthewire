# Level 15 → Level 16

## 1. Objective

The objective of this level is to retrieve the password for `bandit16` by connecting to a local service that uses SSL/TLS encryption.

The password obtained in the previous level must be submitted through a secure connection to the service listening on localhost, port `30001`.

## 2. Initial Analysis

After connecting to the `bandit15` account, I needed to establish a secure connection to a service running on the local machine.

Unlike the previous level, where Netcat (`nc`) was used to communicate with a service over a standard TCP connection, this level requires an SSL/TLS connection.

The `openssl s_client` command can be used to establish and inspect this type of connection.

## 3. Approach

The procedure consisted of the following steps:

1. Connect to the `bandit15` account using SSH.
2. Start an SSL/TLS client connection to `localhost` on port `30001`.
3. Submit the password obtained from the previous level.
4. Read the service response and retrieve the password for `bandit16`.

## 4. Commands and Technical Explanation

### 4.1. Connecting to bandit15

```bash
ssh -p 2220 bandit15@bandit.labs.overthewire.org
```

Command breakdown:

- `ssh`: Starts the SSH client.
- `-p 2220`: Specifies the port used by the SSH server.
- `bandit15`: The username used for authentication.
- `@bandit.labs.overthewire.org`: Specifies the remote server hostname.

### 4.2. Establishing an SSL/TLS connection

```bash
bandit15@bandit:~$ openssl s_client -connect localhost:30001
```

This command starts an SSL/TLS client and connects to the service running on the local machine.

Command breakdown:

- `openssl`: The OpenSSL command-line toolkit, which provides cryptographic and SSL/TLS functionality.
- `s_client`: Starts the SSL/TLS client mode, allowing a connection to an SSL/TLS server.
- `-connect`: Specifies the destination host and port.
- `localhost`: Refers to the local machine on which the command is executed.
- `:30001`: Specifies the TCP port where the service is listening.

After the connection was established, the service waited for input.

### 4.3. Submitting the previous password

I entered the password obtained from the previous level into the active SSL/TLS connection.

The service responded with:

```text
Correct!
```

This confirmed that the submitted password was valid.

The service then returned the password for the `bandit16` account. The actual password is intentionally omitted from this documentation.

## 5. Results

The password for `bandit16` was successfully retrieved by submitting the `bandit15` password through an SSL/TLS connection to the service listening on `localhost:30001`.

This level introduced the use of OpenSSL's `s_client` utility to establish a secure connection and exchange data with a remote service.

## 6. Technical Notes

- **OpenSSL** is a widely used toolkit that provides cryptographic functions and tools for SSL/TLS communication.
- **SSL/TLS** provides encryption and authentication mechanisms for network communication. TLS is the modern successor to SSL.
- **`s_client`** is useful for testing SSL/TLS services and inspecting their connection behavior.
- **`localhost`** identifies the local machine. In this level, the connection is made from the Bandit server to a service running on that same machine.
- **Port `30001`** identifies the service accepting SSL/TLS connections.

The main difference from the previous level is the communication protocol: Netcat was used for a standard TCP connection, while this level requires an SSL/TLS connection through OpenSSL.
