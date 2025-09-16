## `Enumerate the SMTP service and submit the banner, including its version as the answer.`

==InFreight ESMTP v2.11==

```shell
nmap -sC -sV -p 25 10.129.146.23

PORT   STATE SERVICE VERSION
25/tcp open  smtp
| fingerprint-strings: 
|   Hello: 
|     220 InFreight ESMTP v2.11
|_    Syntax: EHLO hostname

```
## `Enumerate the SMTP service even further and find the username that exists on the system. Submit it as the answer.`

```shell
smtp-user-enum -U /home/kali/Documents/HTB\ Penetration\ Tester/footprinting-wordlist.txt -t 10.129.196.73 -v -w 20 -m 20
 ----------------------------------------------------------
|                   Scan Information                       |
 ----------------------------------------------------------
 
######## Scan started at Wed Aug  6 01:34:05 2025 #########
10.129.196.73: robin exists
```

## Open Relay

```shell
┌──(kali㉿kali)-[~]
└─$ nmap 10.129.196.73 -p25 --script smtp-open-relay -v
Starting Nmap 7.95 ( https://nmap.org ) at 2025-08-06 02:04 EAT
NSE: Loaded 1 scripts for scanning.
NSE: Script Pre-scanning.
Initiating NSE at 02:04
Completed NSE at 02:04, 0.00s elapsed
Initiating Ping Scan at 02:04
Scanning 10.129.196.73 [4 ports]
Completed Ping Scan at 02:04, 0.16s elapsed (1 total hosts)
Initiating Parallel DNS resolution of 1 host. at 02:04
Completed Parallel DNS resolution of 1 host. at 02:04, 0.02s elapsed
Initiating SYN Stealth Scan at 02:04
Scanning 10.129.196.73 [1 port]
Discovered open port 25/tcp on 10.129.196.73
Completed SYN Stealth Scan at 02:04, 0.17s elapsed (1 total ports)
NSE: Script scanning 10.129.196.73.
Initiating NSE at 02:04
Completed NSE at 02:04, 16.51s elapsed
Nmap scan report for 10.129.196.73
Host is up (0.14s latency).

PORT   STATE SERVICE
25/tcp open  smtp
| smtp-open-relay: Server is an open relay (16/16 tests)
|  MAIL FROM:<> -> RCPT TO:<relaytest@nmap.scanme.org>
|  MAIL FROM:<antispam@nmap.scanme.org> -> RCPT TO:<relaytest@nmap.scanme.org>
|  MAIL FROM:<antispam@InFreight> -> RCPT TO:<relaytest@nmap.scanme.org>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<relaytest@nmap.scanme.org>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<relaytest%nmap.scanme.org@[10.129.196.73]>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<relaytest%nmap.scanme.org@InFreight>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<"relaytest@nmap.scanme.org">
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<"relaytest%nmap.scanme.org">
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<relaytest@nmap.scanme.org@[10.129.196.73]>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<"relaytest@nmap.scanme.org"@[10.129.196.73]>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<relaytest@nmap.scanme.org@InFreight>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<@[10.129.196.73]:relaytest@nmap.scanme.org>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<@InFreight:relaytest@nmap.scanme.org>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<nmap.scanme.org!relaytest>
|  MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<nmap.scanme.org!relaytest@[10.129.196.73]>
|_ MAIL FROM:<antispam@[10.129.196.73]> -> RCPT TO:<nmap.scanme.org!relaytest@InFreight>

NSE: Script Post-scanning.
Initiating NSE at 02:04
Completed NSE at 02:04, 0.00s elapsed
Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 17.11 seconds
           Raw packets sent: 5 (196B) | Rcvd: 2 (72B)
```

