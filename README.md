This project provides a comparative analysis between the legacy File Transfer Protocol (FTP) and the modern SSH File Transfer Protocol (SFTP).

The core of this analysis focuses on the vulnerability of FTP, which transmits data—including usernames, passwords, and file contents—in plaintext. This makes it susceptible to packet sniffing and man-in-the-middle (MITM) attacks, as there is no native encryption layer.

In contrast, the project explores how SFTP integrates with the Secure Shell (SSH) protocol to provide a secure channel for data transfer. It demonstrates how SFTP uses robust encryption algorithms to protect data integrity and confidentiality during transmission, effectively neutralizing the security risks inherent in traditional FTP.
