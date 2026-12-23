# Level 2 → Level 3

## 1. Objective

The objective of this level is to connect to the Bandit server as `bandit2` and retrieve the password for the next level.

The password is stored inside a file whose name contains spaces and begins with hyphens.

## 2. Initial Analysis

After connecting to the server, I used `ls` to inspect the contents of the current directory.

The output showed the following filename:

```text
--spaces in this filename--
```

There are two aspects of this filename that require attention:

- It contains spaces. Without quotation marks or another form of escaping, the shell would interpret the words as separate arguments.
- It begins with hyphens. A filename beginning with `-` can be interpreted as an option by some commands.

To avoid these problems, I used `./` to specify that the filename is located in the current directory and quotation marks to preserve the spaces.

## 3. Approach

The procedure consisted of three steps:

1. Connect to the server using SSH with the `bandit2` account.
2. List the contents of the home directory to identify the target file.
3. Use `cat` to read the file and retrieve its contents.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit2@bandit.labs.overthewire.org
```

- `ssh`: starts a Secure Shell connection to a remote machine.
- `-p`: specifies the port used for the connection.
- `2220`: the port number used by the OverTheWire Bandit server.
- `bandit2`: the username used to authenticate on the remote server.
- `@`: separates the username from the hostname.
- `bandit.labs.overthewire.org`: the hostname of the remote server.

After executing the command, I connected to the server as `bandit2`.

### 4.2. Listing the contents of the directory

```bash
ls
```

- `ls`: lists the files and directories contained in the current working directory.
- No additional options or arguments were used.

The output showed the following file:

```text
--spaces in this filename--
```

### 4.3. Reading the file

```bash
cat ./"--spaces in this filename--"
```

- `cat`: reads the contents of a file and displays them in the terminal.
- `./`: specifies the current directory. This makes the argument an explicit relative path rather than something that begins with a hyphen and could be interpreted as an option.
- `"`: quotation marks group the filename into a single argument, preventing the spaces from separating it into multiple arguments.
- `--spaces in this filename--`: the exact name of the file identified with `ls`.

The combination of `./` and quotation marks allows `cat` to correctly identify the file, despite its unusual name.

## 5. Results

The command successfully displayed the contents of the file in the terminal.

The displayed content provided the password required to access the next Bandit level. The password is intentionally omitted from this repository.
