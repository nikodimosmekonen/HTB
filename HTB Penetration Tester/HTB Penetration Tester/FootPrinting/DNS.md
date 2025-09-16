## ` Interact with the target DNS using its IP address and enumerate the FQDN of it for the "inlanefreight.htb" domain.`

==ns.inlanefreight.htb==

```shell
dig ns inlanefreight.htb @10.129.146.23    

; <<>> DiG 9.20.9-1-Debian <<>> ns inlanefreight.htb @10.129.146.23
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 44295
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 2
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
; COOKIE: 84c397ccbcc3be11010000006891e51b39963098cf64b704 (good)
;; QUESTION SECTION:
;inlanefreight.htb.             IN      NS

;; ANSWER SECTION:
inlanefreight.htb.      604800  IN      NS      ns.inlanefreight.htb.

;; ADDITIONAL SECTION:
ns.inlanefreight.htb.   604800  IN      A       127.0.0.1

;; Query time: 164 msec
;; SERVER: 10.129.146.23#53(10.129.146.23) (UDP)
;; WHEN: Tue Aug 05 14:03:55 EAT 2025
;; MSG SIZE  rcvd: 107

```

## ` Identify if its possible to perform a zone transfer and submit the TXT record as the answer. (Format: HTB{...})`

```shell
 dig axfr internal.inlanefreight.htb @10.129.146.23

; <<>> DiG 9.20.9-1-Debian <<>> axfr internal.inlanefreight.htb @10.129.146.23
;; global options: +cmd
internal.inlanefreight.htb. 604800 IN   SOA     inlanefreight.htb. root.inlanefreight.htb. 2 604800 86400 2419200 604800
internal.inlanefreight.htb. 604800 IN   TXT     "MS=ms97310371"
internal.inlanefreight.htb. 604800 IN   TXT     "HTB{DN5_z0N3_7r4N5F3r_iskdufhcnlu34}"
internal.inlanefreight.htb. 604800 IN   TXT     "atlassian-domain-verification=t1rKCy68JFszSdCKVpw64A1QksWdXuYFUeSXKU"
internal.inlanefreight.htb. 604800 IN   TXT     "v=spf1 include:mailgun.org include:_spf.google.com include:spf.protection.outlook.com include:_spf.atlassian.net ip4:10.129.124.8 ip4:10.129.127.2 ip4:10.129.42.106 ~all"
internal.inlanefreight.htb. 604800 IN   NS      ns.inlanefreight.htb.
dc1.internal.inlanefreight.htb. 604800 IN A     10.129.34.16
dc2.internal.inlanefreight.htb. 604800 IN A     10.129.34.11
mail1.internal.inlanefreight.htb. 604800 IN A   10.129.18.200
ns.internal.inlanefreight.htb. 604800 IN A      127.0.0.1
vpn.internal.inlanefreight.htb. 604800 IN A     10.129.1.6
ws1.internal.inlanefreight.htb. 604800 IN A     10.129.1.34
ws2.internal.inlanefreight.htb. 604800 IN A     10.129.1.35
wsus.internal.inlanefreight.htb. 604800 IN A    10.129.18.2
internal.inlanefreight.htb. 604800 IN   SOA     inlanefreight.htb. root.inlanefreight.htb. 2 604800 86400 2419200 604800
;; Query time: 140 msec
;; SERVER: 10.129.146.23#53(10.129.146.23) (TCP)
;; WHEN: Tue Aug 05 14:05:56 EAT 2025
;; XFR size: 15 records (messages 1, bytes 677)

```

## `What is the IPv4 address of the hostname DC1?`

`dc1.internal.inlanefreight.htb. 604800 IN A     10.129.34.16`

## `What is the FQDN of the host where the last octet ends with "x.x.x.203"?`

```shell
dnsenum --dnsserver 10.129.196.73 --enum -p 0 -s 0 -f /usr/share/seclists/Discovery/DNS/fierce-hostlist.txt dev.inlanefreight.htb --threads 20

dnsenum VERSION:1.3.1

Brute forcing with /usr/share/seclists/Discovery/DNS/fierce-hostlist.txt:
_________________________________________________________________________        

dev1.dev.inlanefreight.htb.              604800   IN    A         10.12.3.6
ns.dev.inlanefreight.htb.                604800   IN    A         127.0.0.1
win2k.dev.inlanefreight.htb.             604800   IN    A        10.12.3.203

```

