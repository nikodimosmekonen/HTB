#### ` Download the file flag.txt from the web root using Python from the Pwnbox. Submit the contents of the file as your answer.`

```shell
wget 10.129.191.23/flag.txt                                                           
Prepended http:// to '10.129.191.23/flag.txt'
--2025-08-11 14:39:36--  http://10.129.191.23/flag.txt
Connecting to 10.129.191.23:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 33 [text/plain]
Saving to: ‘flag.txt’

flag.txt                                   100%[========================================================================================>]      33  --.-KB/s    in 0s      

2025-08-11 14:39:37 (1.53 MB/s) - ‘flag.txt’ saved [33/33]

cat flag.txt     
5d21cf3da9c0ccb94f709e2559f3ea50
```

#### ` Upload the attached file named upload_nix.zip to the target using the method of your choice. Once uploaded, SSH to the box, extract the file, and run "hasher <extracted file>" from the command line. Submit the generated hash as your answer.`



```shell
md5sum upload_nix.txt 
f8be351fabb45056c5efc951d0b13924  upload_nix.txt
cat upload_nix.txt | base64 -w 0;echo
MDQ4MDkwYmM3ZWQwNGY3NTg2NTg5NzVkZjhmODYyYzg=

htb-student@nix04:~$ echo -n "MDQ4MDkwYmM3ZWQwNGY3NTg2NTg5NzVkZjhmODYyYzg=" | base64 -d > n.txt
htb-student@nix04:~$ ls
n.txt
htb-student@nix04:~$ md5sum n.txt 
f8be351fabb45056c5efc951d0b13924  n.txt
htb-student@nix04:~$ hasher n.txt 
159cfe5c65054bbadb2761cfa359c8b0
```
