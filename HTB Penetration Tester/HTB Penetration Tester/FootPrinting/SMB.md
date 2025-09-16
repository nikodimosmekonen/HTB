` What version of the SMB server is running on the target system? Submit the entire banner as the answer.`
==Samba smbd 4==

```shell
nmap -sV -sC -p 137-139,445 10.129.178.109
Starting Nmap 7.95 ( https://nmap.org ) at 2025-08-04 15:32 EAT
Nmap scan report for 10.129.178.109
Host is up (0.14s latency).

PORT    STATE  SERVICE     VERSION
137/tcp closed netbios-ns
138/tcp closed netbios-dgm
139/tcp open   netbios-ssn Samba smbd 4
445/tcp open   netbios-ssn Samba smbd 4

Host script results:
|_nbstat: NetBIOS name: DEVSMB, NetBIOS user: <unknown>, NetBIOS MAC: <unknown> (unknown)
|_clock-skew: 1d00h02m12s
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled but not required
| smb2-time: 
|   date: 2025-08-05T12:34:38
|_  start_date: N/A

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 19.75 seconds
```

` What is the name of the accessible share on the target?`
==sambashare==
```shell
 smbclient -U "" -N -L \\\\10.129.178.109

        Sharename       Type      Comment
        ---------       ----      -------
        print$          Disk      Printer Drivers
        sambashare      Disk      InFreight SMB v3.1
        IPC$            IPC       IPC Service (InlaneFreight SMB server (Samba, Ubuntu))
Reconnecting with SMB1 for workgroup listing.
smbXcli_negprot_smb1_done: No compatible protocol selected by server.
Protocol negotiation to server 10.129.178.109 (for a protocol between LANMAN1 and NT1) failed: NT_STATUS_INVALID_NETWORK_RESPONSE
Unable to connect with SMB1 -- no workgroup available

```

`Connect to the discovered share and find the flag.txt file. Submit the contents as the answer.`

```shell
smbclient -U "" //10.129.178.109/sambashare                                             
Password for [WORKGROUP\]:
Try "help" to get a list of possible commands.             !              
smb: \> ls
  .                                   D        0  Mon Nov  8 16:43:14 2021
  ..                                  D        0  Mon Nov  8 18:53:19 2021
  .profile                            H      807  Tue Feb 25 15:03:22 2020
  contents                            D        0  Mon Nov  8 16:43:45 2021
  .bash_logout                        H      220  Tue Feb 25 15:03:22 2020
  .bashrc                             H     3771  Tue Feb 25 15:03:22 2020

                4062912 blocks of size 1024. 506276 blocks available
smb: \> cd contents\
smb: \contents\> ls
  .                                   D        0  Mon Nov  8 16:43:45 2021
  ..                                  D        0  Mon Nov  8 16:43:14 2021
  flag.txt                            N       38  Mon Nov  8 16:43:45 2021

```

```shel
cat flag.txt                            
HTB{o873nz4xdo873n4zo873zn4fksuhldsf}
```

 `Find out which domain the server belongs to.`

```shell
┌──(.venv)─(kali㉿kali)-[~/tools/enum4linux-ng]
└─$ ./enum4linux-ng.py 10.129.178.109 -A
 =====================================================
|    Domain Information via RPC for 10.129.178.109    |
 =====================================================
[+] Domain: DEVOPS
[+] Domain SID: NULL SID
[+] Membership: workgroup member

```


` What is the full system path of that specific share? (format: "/directory/names")`

==/home/sambauser==

```shell
rpcclient -U "" 10.129.178.109                                                                                   
Password for [WORKGROUP\]:
rpcclient $> netshareenumall

netname: sambashare
        remark: InFreight SMB v3.1
        path:   C:\home\sambauser\
        password:

```


` Find additional information about the specific share we found previously and submit the customized version of that specific share as the answer.`
==InFreight SMB v3.1==


```shell
rpcclient $> netshareenumall
netname: print$
        remark: Printer Drivers
        path:   C:\var\lib\samba\printers
        password:
netname: sambashare
        remark: InFreight SMB v3.1
        path:   C:\home\sambauser\
        password:
netname: IPC$
        remark: IPC Service (InlaneFreight SMB server (Samba, Ubuntu))
        path:   C:\tmp
        password:
rpcclient $> 

```

