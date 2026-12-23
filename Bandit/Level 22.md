# Level 21 → Level 22

## 1. Objective

The goal of this level is to retrieve the password for the `bandit22` user.

The password is made available by a scheduled cron job. The task involves inspecting the cron configuration, understanding which script is executed, and identifying where the script stores its output.

## 2. Initial Analysis

After connecting to the server as `bandit21`, I navigated to the `/etc/cron.d/` directory, which contains configuration files for scheduled cron jobs.

I listed the available files and identified `cronjob_bandit22` as the configuration file relevant to this level.

## 3. Approach

I inspected the cron configuration to determine which script was executed by the scheduled job.

After identifying the script path, I opened the script and examined its commands. The script changes the permissions of a temporary file and writes the `bandit22` password into it.

Finally, I read the temporary file to retrieve the password.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit21@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection.
- `-p 2220`: Specifies port `2220` for the SSH connection.
- `bandit21@bandit.labs.overthewire.org`: Specifies the username and remote server.

### 4.2. Navigating to the cron configuration directory

```bash
cd /etc/cron.d/
```

- `cd`: Changes the current working directory.
- `/etc/cron.d/`: Directory containing configuration files for scheduled cron jobs.

### 4.3. Listing the cron configuration files

```bash
ls
```

This command lists the contents of the current directory.

Among the listed files, I identified `cronjob_bandit22`.

### 4.4. Inspecting the cron job configuration

```bash
cat cronjob_bandit22
```

- `cat`: Displays the contents of a file.
- `cronjob_bandit22`: The cron configuration file being inspected.

The file contained the following entries:

```bash
@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
```

Technical explanation:

- `@reboot`: Executes the command when the system starts.
- `* * * * *`: Cron schedule specifying execution every minute.
- `bandit22`: The user account under which the command is executed.
- `/usr/bin/cronjob_bandit22.sh`: Path to the script being executed.
- `&>`: Redirects both standard output (`stdout`) and standard error (`stderr`).
- `/dev/null`: Discards the redirected output.

The configuration shows that the script runs as `bandit22` both at system startup and once every minute.

### 4.5. Inspecting the scheduled script

```bash
cat /usr/bin/cronjob_bandit22.sh
```

- `cat`: Displays the contents of the specified file.
- `/usr/bin/cronjob_bandit22.sh`: The script referenced by the cron configuration.

The script contained:

```bash
#!/bin/bash
chmod 644 /tmp/<temporary-file>
cat /etc/bandit_pass/bandit22 > /tmp/<temporary-file>
```

Technical explanation:

- `#!/bin/bash`: Shebang specifying that the script should be interpreted using Bash.
- `chmod 644`: Changes the file permissions.
  - `6` (`rw-`): The owner can read and write.
  - `4` (`r--`): The group can read.
  - `4` (`r--`): Other users can read.
- `/tmp/<temporary-file>`: Temporary file used to store the password.
- `cat /etc/bandit_pass/bandit22`: Reads the password file belonging to `bandit22`.
- `>`: Redirects the command's standard output into the specified file, overwriting its previous contents.

The script therefore copies the password from `/etc/bandit_pass/bandit22` into a temporary file and gives that file permissions that allow other users to read it.

### 4.6. Reading the temporary file

```bash
cat /tmp/<temporary-file>
```

This command displays the contents of the temporary file.

Since the cron job periodically writes the `bandit22` password into this file and its permissions allow reading, the password can be retrieved without directly accessing the original password file.

## 5. Results

The password for `bandit22` was successfully retrieved from the temporary file created by the scheduled cron job.

The main concepts explored in this level were:

- Cron job configuration and scheduling.
- Inspecting Bash scripts executed by scheduled tasks.
- Linux file permissions using `chmod`.
- Output redirection using `>`.
- The use of temporary files to transfer information between users with different permissions.

## 6. Technical Notes

This level demonstrates how scheduled tasks can expose information through files created with permissive access rights.

Even when a user cannot directly read a protected file, a scheduled script running under another account may copy its contents into a location that the user can access.
