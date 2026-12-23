# Level 10 → Level 11

## 1. Objective

The objective of this level was to find the password for the next level.

The password was stored in a file named `data.txt`.

The challenge indicated that the file contained data encoded using Base64.

To retrieve the original content, it was necessary to decode the Base64 representation.

## 2. Initial Analysis

After connecting to the server, I listed the contents of the home directory and found a file named `data.txt`.

I used the `cat` command to inspect its contents and noticed a string containing Base64-encoded data.

Since Base64 is an encoding method rather than encryption, the original content could be recovered using the appropriate decoding command.

## 3. Approach

I followed these steps:

1. Connect to the server using SSH.
2. List the contents of the home directory.
3. Display the contents of `data.txt` to inspect the encoded string.
4. Use the `base64` command without additional options to observe its encoding behaviour.
5. Use the `-d` option to decode the original contents of the file.

The decoded output contained the password required to access the next level.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit10@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection to a remote server.
- `-p`: Specifies the port used for the connection.
- `2220`: The port number used by the OverTheWire Bandit server.
- `bandit10`: The username used to authenticate.
- `@`: Separates the username from the server address.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

### 4.2. Listing the contents of the home directory

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The command showed a file named `data.txt`.

### 4.3. Reading the encoded file

```bash
cat data.txt
```

- `cat`: Displays the contents of a file in the terminal.
- `data.txt`: Specifies the file to read.

The command displayed a string encoded using Base64.

### 4.4. Decoding the file

```bash
base64 -d data.txt
```

- `base64`: Executes the Base64 encoding and decoding utility.
- `-d`: Stands for decode and instructs the command to convert Base64-encoded data back into its original representation.
- `data.txt`: Specifies the file containing the encoded data.

The command decoded the contents of the file and displayed the original text, revealing the password for the next level.

## 5. Results

The `base64 -d data.txt` command successfully decoded the contents of the file.

The decoded text revealed the password required to access the next level.

The password is intentionally omitted from this documentation to avoid exposing credentials in the repository.
