# Level 12 → Level 13

## 1. Objective

The objective of this level was to find the password for the next level.

The password was stored in a file named `data.txt`, which contained a hexadecimal dump of a file that had been repeatedly compressed and archived using different formats.

The challenge required reversing these transformations to recover the original text file containing the password.

## 2. Initial Analysis

After connecting to the server, I listed the contents of the home directory and found a file named `data.txt`.

The file was not directly readable because it contained a hexadecimal representation of binary data.

To solve the challenge, I needed to:

- Create a temporary working directory.
- Copy `data.txt` into the temporary directory.
- Reverse the hexadecimal dump using `xxd`.
- Identify the resulting file format using `file`.
- Decompress or extract the file according to its format.
- Repeat this process until the original readable text was recovered.

The file contained multiple layers of compression and archiving, including Gzip, Bzip2, and TAR.

## 3. Approach

I decided to work inside a temporary directory to avoid modifying the original file.

First, I created a temporary directory using `mktemp -d` and copied `data.txt` into it.

I then converted the hexadecimal dump back into binary data using `xxd -r -p`.

After recovering the binary file, I used `file` to identify its format.

Depending on the identified format, I used the appropriate utility:

- `gzip` to decompress Gzip files.
- `bzip2` to decompress Bzip2 files.
- `tar` to extract TAR archives.

Since the extracted files sometimes had extensions that did not match their actual formats, I used `mv` to rename them when necessary.

I repeated these operations until the file was identified as ASCII text.

Finally, I used `cat` to display its contents and retrieve the password.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit12@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection to a remote server.
- `-p`: Specifies the port used for the connection.
- `2220`: The port number used by the OverTheWire Bandit server.
- `bandit12`: The username used to authenticate.
- `@`: Separates the username from the server address.
- `bandit.labs.overthewire.org`: The hostname of the remote server.

### 4.2. Listing the contents of the home directory

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The command showed a file named `data.txt`.

### 4.3. Creating a temporary directory

```bash
mktemp -d
```

- `mktemp`: Creates a temporary file or directory with a unique name.
- `-d`: Specifies that a directory should be created instead of a regular file.

The command generated a temporary directory inside `/tmp`.

The generated path was then used as the working directory for the following operations.

### 4.4. Copying the original file

```bash
cp data.txt /tmp/<temporary-directory>
```

- `cp`: Copies files or directories.
- `data.txt`: The source file to copy.
- `/tmp/<temporary-directory>`: The destination directory created with `mktemp -d`.

This operation created a copy of the original file inside the temporary directory.

### 4.5. Entering the temporary directory

```bash
cd /tmp/<temporary-directory>
```

- `cd`: Changes the current working directory.
- `/tmp/<temporary-directory>`: The path of the temporary directory.

Working inside this directory allowed me to perform the decompression operations without modifying the original file.

### 4.6. Listing the copied file

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The output showed `data.txt`.

### 4.7. Renaming the file

```bash
mv data.txt tempdata.txt
```

- `mv`: Moves or renames files and directories.
- `data.txt`: The original filename.
- `tempdata.txt`: The new filename.

Renaming the file made it easier to distinguish the original hexadecimal dump from the files generated during the following operations.

### 4.8. Reversing the hexadecimal dump

```bash
xxd -r -p tempdata.txt > datat.txt
```

- `xxd`: Creates hexadecimal dumps of files and can also convert hexadecimal data back into binary data.
- `-r`: Reverses the hexadecimal dump, reconstructing the original binary data.
- `-p`: Uses the plain hexadecimal dump format, without additional address or ASCII columns.
- `tempdata.txt`: The input file containing the hexadecimal representation.
- `>`: Redirects standard output to a file instead of displaying it in the terminal.
- `datat.txt`: The destination file containing the reconstructed binary data.

After this operation, I had recovered the binary file from its hexadecimal representation.

### 4.9. Identifying the file format

```bash
file datat.txt
```

- `file`: Examines a file and identifies its type based on its contents.
- `datat.txt`: The file to analyse.

The output identified the file as Gzip-compressed data.

This showed that the next step was to decompress it using the Gzip utility.

### 4.10. Renaming the Gzip file

```bash
mv datat.txt datat.gz
```

- `mv`: Moves or renames files and directories.
- `datat.txt`: The original filename.
- `datat.gz`: The new filename, using the conventional Gzip extension.

Renaming the file made its compression format easier to recognise.

### 4.11. Decompressing the Gzip file

```bash
gzip -d datat.gz
```

- `gzip`: Utility used to compress and decompress files using the Gzip format.
- `-d`: Stands for decompress and instructs the utility to extract the original contents.

The command decompressed the file and produced a file named `datat`.

### 4.12. Identifying the new file format

```bash
file datat
```

- `file`: Identifies the format of a file by examining its contents.
- `datat`: The file generated by the previous decompression operation.

The output identified the file as Bzip2-compressed data.

This meant that another decompression step was necessary.

### 4.13. Decompressing the Bzip2 file

```bash
bzip2 -d datat
```

- `bzip2`: Utility used to compress and decompress files using the Bzip2 format.
- `-d`: Stands for decompress and instructs the utility to decompress the file.
- `datat`: The Bzip2-compressed file.

The command produced the following message:

```text
bzip2: Can't guess original name for datat -- using datat.out
```

This happened because the input file did not have the expected `.bz2` extension, so `bzip2` could not determine the original filename.

Instead, it used `datat.out` as the output filename.

### 4.14. Listing the extracted file

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The output showed `datat.out` and `tempdata.txt`.

### 4.15. Identifying the next compression format

```bash
file datat.out
```

- `file`: Identifies the format of a file.
- `datat.out`: The file generated by the Bzip2 decompression.

The output identified the file as Gzip-compressed data.

### 4.16. Renaming the Gzip file

```bash
mv datat.out datat.gz
```

- `mv`: Moves or renames files and directories.
- `datat.out`: The original filename.
- `datat.gz`: The new filename, using the conventional Gzip extension.

### 4.17. Decompressing the second Gzip file

```bash
gzip -d datat.gz
```

- `gzip`: Utility used to compress and decompress files using the Gzip format.
- `-d`: Instructs the utility to decompress the file.
- `datat.gz`: The Gzip-compressed input file.

The command extracted the contents and generated a file named `datat`.

### 4.18. Identifying the TAR archive

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The output showed the newly decompressed `datat` file.

I then inspected its format:

```bash
file datat
```

- `file`: Identifies the format of a file.
- `datat`: The file to analyse.

The output identified it as a POSIX TAR archive.

### 4.19. Renaming the TAR archive

```bash
mv datat datat.tar
```

- `mv`: Moves or renames files and directories.
- `datat`: The original filename.
- `datat.tar`: The new filename, using the conventional TAR extension.

This made the archive format easier to recognise.

### 4.20. Extracting the TAR archive

```bash
tar -x -f datat.tar
```

- `tar`: Utility used to create and extract archive files.
- `-x`: Extracts the contents of an archive.
- `-f`: Specifies the archive file to process.
- `datat.tar`: The TAR archive to extract.

The extraction produced additional files, including `data5.bin`.

### 4.21. Identifying the next archive

```bash
file data5.bin
```

- `file`: Identifies the format of a file.
- `data5.bin`: The file to analyse.

The output identified `data5.bin` as a POSIX TAR archive.

### 4.22. Extracting the archive

```bash
tar -x -f data5.bin
```

- `tar`: Utility used to create and extract archive files.
- `-x`: Extracts the contents of the archive.
- `-f`: Specifies the archive file to process.
- `data5.bin`: The TAR archive to extract.

The extraction produced another file named `data6.bin`.

### 4.23. Listing the extracted files

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The output showed the newly extracted `data6.bin` file.

### 4.24. Extracting the next archive

```bash
tar -x -f data6.bin
```

- `tar`: Utility used to create and extract archive files.
- `-x`: Extracts the contents of the archive.
- `-f`: Specifies the archive file to process.
- `data6.bin`: The TAR archive to extract.

The extraction produced another file named `data8.bin`.

### 4.25. Identifying the next compression format

```bash
file data8.bin
```

- `file`: Identifies the format of a file.
- `data8.bin`: The file to analyse.

The output identified the file as Gzip-compressed data.

### 4.26. Renaming the Gzip file

```bash
mv data8.bin data8.gz
```

- `mv`: Moves or renames files and directories.
- `data8.bin`: The original filename.
- `data8.gz`: The new filename, using the conventional Gzip extension.

### 4.27. Decompressing the final Gzip file

```bash
gzip -d data8.gz
```

- `gzip`: Utility used to compress and decompress files using the Gzip format.
- `-d`: Instructs the utility to decompress the file.
- `data8.gz`: The Gzip-compressed input file.

The command extracted the contents and generated a file named `data8`.

### 4.28. Verifying the final file format

```bash
ls
```

- `ls`: Lists the files and directories in the current working directory.

The output showed the newly extracted `data8` file.

I then checked its format:

```bash
file data8
```

- `file`: Identifies the format of a file.
- `data8`: The file to analyse.

The output identified the file as ASCII text.

This indicated that the decompression and extraction process was complete and that the file could finally be read as ordinary text.

### 4.29. Reading the final file

```bash
cat data8
```

- `cat`: Displays the contents of a file in the terminal.
- `data8`: The final text file containing the password.

The command displayed the original readable text and revealed the password required to access the next level.

## 5. Results

By repeatedly identifying and reversing the different compression and archiving formats, I successfully recovered the original text file.

The final file, `data8`, was identified as ASCII text.

Using `cat`, I displayed its contents and retrieved the password required to access the next level.

The password is intentionally omitted from this documentation to avoid exposing credentials in the repository.
