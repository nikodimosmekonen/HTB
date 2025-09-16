#### Banner Grabbing

```bash
nmap -sV --script=banner <target>

```

```shell-session
nc -nv <target> <ip>
```

#### SMB

```shell-session
nmap --script smb-os-discovery.nse -p445 10.10.10.40
```

-N suppresses the password prompt.
-L ist of available shares on the remote host
```shell-session
smbclient -N -L \\\\<ip>
```