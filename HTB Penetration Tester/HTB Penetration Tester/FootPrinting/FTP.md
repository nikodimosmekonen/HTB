
` Which version of the FTP server is running on the target system? Submit the entire banner as the answer.`

```shell
nc -nv 10.129.178.109 21
(UNKNOWN) [10.129.178.109] 21 (ftp) open
   




 220 InFreight FTP v1.1


nmap -sV -sC -p21 10.129.178.109                                                 

PORT   STATE SERVICE VERSION
21/tcp open  ftp     ProFTPD
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_-rw-r--r--   1 ftpuser  ftpuser        39 Nov  8  2021 flag.txt


```

` Enumerate the FTP server and find the flag.txt file. Submit the contents of it as the answer.`
```shell
ftp 10.129.178.109
Connected to 10.129.178.109.
220 InFreight FTP v1.1
Name (10.129.178.109:kali): anonymous
331 Anonymous login ok, send your complete email address as your password
Password: 
230 Anonymous access granted, restrictions apply
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> ls
229 Entering Extended Passive Mode (|||11198|)
150 Opening ASCII mode data connection for file list
-rw-r--r--   1 ftpuser  ftpuser        39 Nov  8  2021 flag.txt
226 Transfer complete
ftp> get flag.txt
local: flag.txt remote: flag.txt
229 Entering Extended Passive Mode (|||5212|)
150 Opening BINARY mode data connection for flag.txt (39 bytes)
    39      302.26 KiB/s 
226 Transfer complete
39 bytes received in 00:00 (0.27 KiB/s)
ftp> exit
221 Goodbye.
```

```shel
cat flag.txt                  
HTB{b7skjr4c76zhsds7fzhd4k3ujg7nhdjre}
```
