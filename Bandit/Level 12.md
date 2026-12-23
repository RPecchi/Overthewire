# Level 11 → Level 12

## 1. Objective

The objective of this level was to find the password for the next level.

The password was stored in a file named `data.txt`.

The challenge indicated that all lowercase and uppercase letters had been encrypted using the ROT13 substitution cipher.

To retrieve the original content, it was necessary to reverse this character substitution.

## 2. Initial Analysis

After connecting to the server, I listed the contents of the home directory and found a file named `data.txt`.

The file contained text in which alphabetic characters had been transformed using ROT13.

ROT13 is a simple substitution cipher that replaces each letter with the letter 13 positions ahead in the alphabet.

Since the English alphabet contains 26 letters, applying ROT13 twice restores the original text.

## 3. Approach

I used the `tr` command to translate the encoded characters back into their original form.

The command defined two character sets:

- The first set represented the original uppercase and lowercase alphabet.
- The second set represented the corresponding ROT13-transformed alphabet.

The contents of `data.txt` were then passed to `tr` using input redirection.

This operation reversed the ROT13 transformation and revealed the password.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit11@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection to a remote server.
- `-p`: Specifies the port used for the connection.
- `2220`: The port number used by the OverTheWire Bandit server.
- `bandit11`: The username used to authenticate.
- `@`: Separates the username from the server address.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

### 4.2. Listing the contents of the home directory

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The command showed a file named `data.txt`.

### 4.3. Decoding the ROT13 text

```bash
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt
```

This command uses the `tr` utility to translate characters according to two specified character sets.

- `tr`: Translates or deletes characters from standard input.
- `'A-Za-z'`: Defines the first character set, containing all uppercase letters (`A-Z`) followed by all lowercase letters (`a-z`).
- `'N-ZA-Mn-za-m'`: Defines the second character set, representing the ROT13 transformation:
  - `N-Z`: Uppercase letters from N to Z.
  - `A-M`: Uppercase letters from A to M.
  - `n-z`: Lowercase letters from n to z.
  - `a-m`: Lowercase letters from a to m.
- `<`: The input redirection operator. It redirects the contents of a file to the standard input of a command.
- `data.txt`: The file containing the ROT13-encoded text.

The `tr` command matches each character in the first set with the corresponding character in the second set.

Because ROT13 is its own inverse, this translation restores the original text.

## 5. Results

The command successfully reversed the ROT13 transformation applied to the contents of `data.txt`.

The resulting text revealed the password required to access the next level.

The password is intentionally omitted from this documentation to avoid exposing credentials in the repository.
