Perform a full TCP port scan on your target and create an HTML report. Submit the number of the highest port as the answer.

==31337==
```bash
└─$ nmap --script smb-os-discovery 10.129.65.181 -Pn   
Starting Nmap 7.95 ( https://nmap.org ) at 2025-07-22 17:03 EAT
Nmap scan report for 10.129.65.181
Host is up (0.14s latency).
Not shown: 993 closed tcp ports (reset)
PORT      STATE SERVICE
22/tcp    open  ssh
80/tcp    open  http
110/tcp   open  pop3
139/tcp   open  netbios-ssn
143/tcp   open  imap
445/tcp   open  microsoft-ds
31337/tcp open  Elite

Host script results:
| smb-os-discovery: 
|   OS: Windows 6.1 (Samba 4.7.6-Ubuntu)
|   Computer name: ==nix-nmap-default==
|   NetBIOS computer name: NIX-NMAP-DEFAULT\x00
|   Domain name: \x00
|   FQDN: nix-nmap-default
|_  System time: 2025-07-22T16:04:07+02:00

Nmap done: 1 IP address (1 host up) scanned in 22.27 seconds

```
