
```shell
nmap -sV --script nfs* -p 111,2049  10.129.178.109 
Starting Nmap 7.95 ( https://nmap.org ) at 2025-08-04 16:30 EAT
Nmap scan report for 10.129.178.109
Host is up (0.14s latency).

PORT     STATE SERVICE VERSION
| nfs-ls: Volume /var/nfs
|   access: Read Lookup Modify Extend Delete NoExecute
| PERMISSION  UID    GID    SIZE  TIME                 FILENAME
| rwxr-xr-x   65534  65534  4096  2021-11-08T15:08:27  .
| ??????????  ?      ?      ?     ?                    ..
| rw-r--r--   65534  65534  39    2021-11-08T15:08:27  flag.txt
| 
| 
| Volume /mnt/nfsshare
|   access: Read Lookup Modify Extend Delete NoExecute
| PERMISSION  UID    GID    SIZE  TIME                 FILENAME
| rwxr-xr-x   65534  65534  4096  2021-11-08T14:06:40  .
| ??????????  ?      ?      ?     ?                    ..
| rw-r--r--   65534  65534  59    2021-11-08T14:06:40  flag.txt
|_
| nfs-showmount: 
|   /var/nfs 10.0.0.0/8
|_  /mnt/nfsshare 10.0.0.0/8
2049/tcp open  nfs     3-4 (RPC #100003)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 11.59 seconds

```

```shell
sudo mount -t nfs 10.129.178.109:/ ./nfs -o nolock     
┌──(kali㉿kali)-[~]
└─$ tree nfs                           
nfs
├── mnt
│   └── nfsshare
│       └── flag.txt
└── var
    └── nfs
        └── flag.txt

5 directories, 2 files


┌──(kali㉿kali)-[~/nfs/var/nfs]
└─$ cat flag.txt                  
HTB{hjglmvtkjhlkfuhgi734zthrie7rjmdze}
┌──(kali㉿kali)-[~]
└─$ cat nfs/mnt/nfsshare/flag.txt 
HTB{8o7435zhtuih7fztdrzuhdhkfjcn7ghi4357ndcthzuc7rtfghu34}
                                       
```
