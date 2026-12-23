# Level 24 → Level 25

## 1. Objective

The goal of this level is to retrieve the password for the `bandit25` user.

A service running on localhost port `30002` requires two values on a single line:

- The current password for `bandit24`.
- A secret four-digit PIN.

The objective is to identify the correct PIN and obtain the next password.

## 2. Initial Analysis

After connecting to the server as `bandit24`, I used Nmap to scan port `30002` on localhost.

The scan showed that the port was open.

I then connected to the service using Netcat. The service identified itself as a PIN checker for `bandit25` and requested the current `bandit24` password and the secret PIN, separated by a space.

I initially tested the service with an arbitrary PIN (`1234`), but the response indicated that the credentials were incorrect.

Since the PIN consists of four digits, there are 10,000 possible combinations, ranging from `0000` to `9999`.

I decided to automate the process using a Bash script that generates all possible PINs and sends them to the service through Netcat.

## 3. Approach

The solution involved the following steps:

1. Scan localhost port `30002` using Nmap to verify that the service is running.
2. Connect to the service using Netcat and inspect its input requirements.
3. Test the service with an arbitrary PIN to understand its response.
4. Create a Bash script that generates all four-digit PIN combinations.
5. Include the current `bandit24` password before each generated PIN.
6. Pipe the script output directly into Netcat, connecting to localhost port `30002`.
7. Allow the service to check the generated combinations until the correct PIN is found.
8. Retrieve the password for `bandit25` from the successful response.

## 4. Commands and Technical Explanation

### 4.1. Connecting to the server

```bash
ssh -p 2220 bandit24@bandit.labs.overthewire.org
```

- `ssh`: Starts a Secure Shell connection.
- `-p 2220`: Specifies port `2220` for the SSH connection.
- `bandit24@bandit.labs.overthewire.org`: Specifies the username and remote server.

### 4.2. Scanning the service port with Nmap

```bash
nmap -p 30002 localhost
```

- `nmap`: Network exploration and port scanning tool.
- `-p 30002`: Specifies that only port `30002` should be scanned.
- `localhost`: Targets the local machine (`127.0.0.1`).

The scan returned:

```text
PORT      STATE SERVICE
30002/tcp open  pago-services2
```

This confirmed that TCP port `30002` was open and accepting connections.

The service name displayed by Nmap is based on its port database and does not necessarily identify the actual application running on that port.

### 4.3. Connecting to the service using Netcat

```bash
nc localhost 30002
```

- `nc`: Starts Netcat, a utility for establishing network connections and transferring data.
- `localhost`: Specifies the local machine as the destination.
- `30002`: Specifies the destination TCP port.

The service displayed the following message:

```text
I am the pincode checker for user bandit25. Please enter the password for user bandit24 and the secret pincode on a single line, separated by a space.
```

This revealed the required input format:

```text
<bandit24-password> <four-digit-PIN>
```

I tested the service with an arbitrary PIN:

```text
<bandit24-password> 1234
```

The service returned:

```text
Wrong! Please enter the correct current password and pincode. Try again.
```

This confirmed that the password and PIN had to be supplied together and that the tested PIN was incorrect.

### 4.4. Creating the Bash brute-force script

I created a script named `prova.sh` inside `/tmp/prova1`.

```bash
#!/bin/bash
echo "inizio"

for i in {0000..9999}; do
        echo "<bandit24-password> $i"
done
```

Technical explanation:

- `#!/bin/bash`: Specifies Bash as the interpreter.
- `echo "inizio"`: Prints an initial message.
- `for i in {0000..9999}; do`: Starts a loop that iterates over all four-digit values from `0000` to `9999`.
- `{0000..9999}`: Bash brace expansion generates the complete sequence of values, preserving leading zeros.
- `i`: Variable that stores the current PIN during each iteration.
- `echo`: Prints the current password followed by the generated PIN.
- `done`: Marks the end of the loop.

For each iteration, the script generates a line containing the current `bandit24` password and one PIN.

The password is represented by a placeholder in this documentation and is not included in the repository.

### 4.5. Inspecting the script

```bash
cat prova.sh
```

- `cat`: Displays the contents of a file.
- `prova.sh`: The Bash script being inspected.

This allowed me to verify the loop and the format of the generated input.

### 4.6. Executing the script and sending the combinations to Netcat

```bash
./prova.sh | nc localhost 30002
```

This command combines the Bash script and Netcat using a pipeline.

Technical explanation:

- `./prova.sh`: Executes the script located in the current directory.
- `|`: Pipe operator, which sends the standard output of the script to the standard input of the next command.
- `nc localhost 30002`: Opens a TCP connection to the service running on localhost port `30002`.

The script generates all possible PIN combinations, each preceded by the current password.

Netcat forwards these lines to the PIN-checking service.

The service checks the submitted combinations and returns an error message for incorrect PINs.

When the correct combination is received, the service returns a success message and provides the password for `bandit25`.

## 5. Results

The automated process successfully identified the correct PIN.

The service returned:

```text
Correct!
The password of user bandit25 is [REDACTED]
```

The password for `bandit25` was successfully retrieved.
