` After the configurations are transferred to the system, our client wants to know if it is possible to find out our target's DNS server version. Submit the DNS server version of the target as the answer.`


```shell

sudo nmap -sSU -p 53 --script dns-nsid 10.129.168.100

PORT   STATE         SERVICE
53/tcp filtered      domain
53/udp open|filtered domain
| dns-nsid: 
|_  bind.version: HTB{GoTtgUnyze9Psw4vGjcuMpHRp}

Nmap done: 1 IP address (1 host up) scanned in 10.08 seconds
```

# Hard Lab


```shell
nmap -sA -p 50000 -Pn -n --disable-arp-ping -sV 10.129.114.103 -D RND:5 --source-port 53 

PORT      STATE      SERVICE VERSION
50000/tcp unfiltered ibm-db2


nc -nv 10.129.114.103 50000 -p 53
(UNKNOWN) [10.129.114.103] 50000 (?) open

220 HTB{kjnsdf2n982n1827eh76238s98di1w6}
500 Invalid command: try being more creative
```
