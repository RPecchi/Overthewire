# Level 4 → Level 5

## 1. Objective

The objective of this level was to find the password for the next level.

The password was stored in one of the files inside the `inhere` directory. The challenge required identifying the correct file among several files with similar names.

## 2. Initial Analysis

After connecting to the server, I listed the contents of the home directory and found a directory named `inhere`.

Inside this directory, I found ten files:

- `-file00`
- `-file01`
- `-file02`
- `-file03`
- `-file04`
- `-file05`
- `-file06`
- `-file07`
- `-file08`
- `-file09`

Since the filenames were very similar, I needed to inspect their contents to identify which one contained the password.

## 3. Approach

I decided to use a manual approach.

I opened the files one by one using the `cat` command and inspected their contents until I found the file containing the password.

The file that contained the password was `-file07`.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit4@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection to a remote server.
- `-p`: Specifies the port used for the connection.
- `2220`: The port number used by the OverTheWire Bandit server.
- `bandit4`: The username used to authenticate.
- `@`: Separates the username from the server address.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

### 4.2. Listing the contents of the home directory

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The command showed a directory named `inhere`.

### 4.3. Entering the `inhere` directory

```bash
cd inhere
```

- `cd`: stands for `change directory` and is used to move from the current working directory to another directory.
- `inhere`: specifies the name of the directory I wanted to enter.

After executing the command, the working directory changed from the home directory (`~`) to `~/inhere`.

### 4.4. Identifying the available files

Inside the `inhere` directory, I listed its contents:

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The output showed ten files, named from `-file00` to `-file09`.

### 4.5. Reading the file containing the password

After inspecting the files one by one, I identified `-file07` as the file containing the password.

```bash
cat ./"-file07"
```

- `cat`: Displays the contents of a file in the terminal.
- `./`: Specifies that the file is located in the current working directory.
- `"`: Encloses the filename, allowing it to be interpreted as a single argument.
- `-file07`: The name of the file to read. The initial hyphen is part of the filename.

Using `./` is particularly useful when a filename begins with a hyphen, because it prevents the filename from being interpreted as a command-line option.

## 5. Results

The command successfully displayed the contents of `-file07`, revealing the password required to access the next level.

The password is intentionally omitted from this documentation to avoid exposing credentials in the repository.

## 6. Alternative Approach

Although the manual approach worked, there is a more efficient way to solve this level.

Instead of opening every file individually, the `file` command can be used to identify the type of each file:

```bash
file ./*
```

- `file`: Determines and displays the type of each specified file.
- `./`: Refers to the current working directory.
- `*`: A wildcard that matches all filenames in the current directory.

This command examines all files in the directory and displays information about their file types.

By inspecting the output, it is possible to identify the file containing human-readable text without manually opening every file.

Once the correct file has been identified, the `cat` command can be used to read its contents.

This alternative approach is more efficient because it reduces the number of commands needed to locate the correct file.
