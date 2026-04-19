# Labs-HTB-Fawn
This entry documents the exploitation of the "Fawn" machine on Hack The Box. This lab focuses on the File Transfer Protocol (FTP), identifying common misconfigurations like Anonymous Authentication, and practicing data exfiltration from a remote server.

Target Information

    Machine Name: Fawn (HTB Starting Point)
    Target IP: [Target IP]
    Difficulty: Very Easy
    Service Explored: FTP (Port 21)

    
1. Technical Background

File Transfer Protocol (FTP) is a standard communication protocol used for the transfer of computer files from a server to a client on a computer network.

    Default Port: 21
    Security Note: Standard FTP is insecure as it sends data in plain text. It is often secured with SSL/TLS (FTPS) or replaced with the SSH File Transfer Protocol (SFTP).

2. Enumeration & Setup

To interact with the target, I first ensured the necessary tools were installed and checked their capabilities.
Tools & Commands:

    Install FTP Client:

        sudo apt install ftp -y

    Check Help Menu:
    bash

    ftp -?

    Initial Scan: Using Nmap (as established in previous labs) to confirm Port 21 is open.
    bash

    sudo nmap -sV [Target IP]

3. Exploitation (Anonymous Login)

A common misconfiguration for FTP servers is allowing an "Anonymous" account to access the server. This allows any user to log in without a unique account or a valid password.
Execution:

    Connect to the Target:
    bash

    ftp [Target IP]

    Authentication:
        Username: anonymous
        Password: [Left blank or any random string]
    Result: Login successful. The server accepted the anonymous credentials, granting access to the file system.

4. Post-Exploitation & Data Exfiltration

Once logged in, I used FTP-specific commands to navigate the server and retrieve the flag.

    help: Used to see all available commands within the FTP prompt.
    ls: Listed all files in the current directory. I identified flag.txt in the file list.
    get flag.txt: Used the get command to download the flag file from the remote server to my local machine.

bash

ftp> ls
229 Entering Extended Passive Mode (|||40038|)
150 Here comes the directory listing.
-rw-r--r--    1 0        0              32 Jun 04  2021 flag.txt
226 Directory send OK.

ftp> get flag.txt
local: flag.txt remote: flag.txt
229 Entering Extended Passive Mode (|||41953|)
150 Opening BINARY mode data connection for flag.txt (32 bytes).
100% |************************************************|    32       37.31 KiB/s    00:00 ETA
226 Transfer complete.

5. Security Analysis
The "Why":

The system was vulnerable due to the FTP service allowing Anonymous Authentication. This misconfiguration exposes the internal file structure and potentially sensitive files to unauthenticated users on the network.
Remediation:

    Disable Anonymous Access: Configure the FTP server to require valid, unique credentials for all users.
    Use Secure Alternatives: Implement SFTP (over SSH) or FTPS (FTP over TLS) to ensure that both credentials and data transfers are encrypted.
    Permissions: Apply the "Principle of Least Privilege" to ensure that even authenticated users can only access the specific directories required for their tasks.

Summary: This lab highlights the risks of legacy protocols and the importance of disabling guest or anonymous access features in production environments.
