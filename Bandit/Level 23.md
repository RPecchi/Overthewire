# Level 22 → Level 23

## 1. Objective

The goal of this level is to retrieve the password for the `bandit23` user.

The password is copied into a temporary file by a scheduled cron job. The challenge involves understanding the script, identifying how it generates the temporary filename, and reproducing its logic using the target username.

## 2. Initial Analysis

After connecting to the server as `bandit22`, I navigated to `/etc/cron.d/` and inspected the available cron job configuration files.

I identified `cronjob_bandit23` as the configuration file relevant to this level.

The configuration showed that `/usr/bin/cronjob_bandit23.sh` is executed as the `bandit23` user every minute and at system startup.

I then inspected the script to understand how it determines the destination file for the password.

## 3. Approach

First, I inspected the cron configuration and the associated Bash script.

The script uses `whoami` to retrieve the username of the account executing it. It then builds a string containing that username and calculates its MD5 hash.

The resulting hash is used as the name of a temporary file inside `/tmp/`.

I initially executed the script manually while logged in as `bandit22`. This generated a temporary file containing the `bandit22` password.

To retrieve the `bandit23` password, I reproduced the script's logic manually, replacing the dynamically obtained username with the target username, `bandit23`.

This allowed me to calculate the correct temporary filename and read the corresponding file.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit22@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection.
- `-p 2220`: Specifies port `2220` for the SSH connection.
- `bandit22@bandit.labs.overthewire.org`: Specifies the username and remote server.

### 4.2. Navigating to the cron configuration directory

```bash
cd /etc/cron.d/
```

- `cd`: Changes the current working directory.
- `/etc/cron.d/`: Contains configuration files for scheduled cron jobs.

### 4.3. Listing the cron configuration files

```bash
ls
```

Lists the contents of the current directory.

Among the available files, I identified `cronjob_bandit23`.

### 4.4. Inspecting the cron job configuration

```bash
cat cronjob_bandit23
```

- `cat`: Displays the contents of a file.
- `cronjob_bandit23`: The cron configuration file being inspected.

The file contained:

```bash
@reboot bandit23 /usr/bin/cronjob_bandit23.sh &> /dev/null
* * * * * bandit23 /usr/bin/cronjob_bandit23.sh &> /dev/null
```

Technical explanation:

- `@reboot`: Executes the command when the system starts.
- `* * * * *`: Specifies execution every minute.
- `bandit23`: The user account under which the script runs.
- `/usr/bin/cronjob_bandit23.sh`: Path to the scheduled script.
- `&>`: Redirects both standard output (`stdout`) and standard error (`stderr`).
- `/dev/null`: Discards the redirected output.

### 4.5. Inspecting the Bash script

```bash
cat /usr/bin/cronjob_bandit23.sh
```

- `cat`: Displays the contents of the specified file.
- `/usr/bin/cronjob_bandit23.sh`: The script referenced by the cron configuration.

The script contained:

```bash
#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
```

Technical explanation:

- `#!/bin/bash`: Specifies Bash as the interpreter for the script.
- `myname=$(whoami)`: Executes `whoami` and stores its output in the variable `myname`.
- `$(...)`: Command substitution, which executes a command and replaces the expression with its output.
- `whoami`: Displays the username of the current effective user.

The next line calculates the name of the temporary file:

```bash
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)
```

Its components are:

- `echo I am user $myname`: Prints the text `I am user` followed by the value stored in `myname`.
- `$myname`: Expands the variable containing the username.
- `|`: Pipe operator, which sends the output of one command to the next command.
- `md5sum`: Calculates the MD5 hash of the input.
- `cut -d ' ' -f 1`: Extracts the first field from the output.
  - `-d ' '`: Uses a space as the field delimiter.
  - `-f 1`: Selects the first field, which contains the MD5 hash.

The resulting hash is stored in the `mytarget` variable.

The script then displays the source and destination paths:

```bash
echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"
```

Finally, it copies the password into the temporary file:

```bash
cat /etc/bandit_pass/$myname > /tmp/$mytarget
```

- `cat /etc/bandit_pass/$myname`: Reads the password file associated with the current username.
- `>`: Redirects the output into the destination file, creating it or overwriting its contents.
- `/tmp/$mytarget`: Destination path, whose filename is generated from the MD5 hash.

### 4.6. Executing the script manually

```bash
./cronjob_bandit23.sh
```

- `./`: Specifies that the executable is located in the current working directory.
- `cronjob_bandit23.sh`: The script being executed.

Since I was logged in as `bandit22`, the script used `bandit22` as the value of `myname`.

It therefore generated a temporary filename based on the string:

```text
I am user bandit22
```

The script displayed the destination path and copied the `bandit22` password into that file.

### 4.7. Reading the temporary file generated for bandit22

```bash
cat /tmp/<hash-generated-for-bandit22>
```

This command displays the contents of the temporary file generated by the previous script execution.

It contains the password for `bandit22`, because the script was executed under that account.

### 4.8. Reproducing the script logic for bandit23

To calculate the temporary filename associated with `bandit23`, I manually reproduced the relevant part of the script, replacing the dynamic username with the target username.

```bash
#!/bin/bash

myname=bandit23
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
```

Technical explanation:

- `myname=bandit23`: Manually assigns the target username to the variable.
- `mytarget=$(...)`: Calculates the MD5 hash using the same logic as the original script.
- `echo I am user $myname`: Generates the input string `I am user bandit23`.
- `md5sum`: Calculates the hash of that string.
- `cut -d ' ' -f 1`: Extracts the hash from the command output.
- `echo`: Displays the source and destination paths.
- `cat /etc/bandit_pass/$myname > /tmp/$mytarget`: Attempts to copy the target password into the calculated temporary file.

The command displayed the destination path but returned:

```text
Permission denied
```

This happened because the script was manually executed as `bandit22`, which does not have permission to create or overwrite the destination file in this case.

However, the cron job already executes the original script as `bandit23`. Therefore, it creates the corresponding temporary file with the password inside it.

### 4.9. Reading the bandit23 temporary file

After obtaining the generated filename, I used:

```bash
cat /tmp/<hash-generated-for-bandit23>
```

This displayed the contents of the temporary file created by the scheduled cron job, revealing the password for `bandit23`.

## 5. Results

The password for `bandit23` was successfully retrieved by calculating the temporary filename generated by the cron job and reading the corresponding file.

## 6. Alternative Approach

Instead of manually reproducing the entire script, it is possible to calculate the temporary filename directly with:

```bash
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
```

This command performs the same hash calculation using the target username directly.

The resulting hash can then be used in:

```bash
cat /tmp/<generated-hash>
```

This approach avoids attempting to execute the password-copying operation as `bandit22`. It only calculates the filename, allowing the already-created file from the scheduled cron job to be accessed.
