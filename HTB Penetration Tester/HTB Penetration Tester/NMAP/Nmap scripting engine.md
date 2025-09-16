	

```shell
nmap -sV  -p 80 -v --script vuln -Pn 10.129.52.82 
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.29 ((Ubuntu))
|_http-dombased-xss: Couldn't find any DOM based XSS.
|_http-csrf: Couldn't find any CSRF vulnerabilities.
|_http-stored-xss: Couldn't find any stored XSS vulnerabilities.
|_http-server-header: Apache/2.4.29 (Ubuntu)
| http-enum: 
|_  /robots.txt: Robots file

```
![[Pasted image 20250729181242.png]]