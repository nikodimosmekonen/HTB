# Nmap

```
sudo nmap -sn -oA tnet -iL hosts.lst

```

```
nmap <TARGET-IP> --initial-rtt-timeout 50ms --max-rtt-timeout 100ms
```

```
sudo nmap -sSU -p 53 --script dns-nsid 10.129.168.100
```

```
	nmap -sA -p 50000 -Pn -n --disable-arp-ping -sV 10.129.114.103 -D RND:5 --source-port 53 

```

|                          |                                                                          |
| ------------------------ | ------------------------------------------------------------------------ |
| `-sn`                    | Disables port scanning.                                                  |
| `-iL`                    | Performs defined scans against targets in provided 'hosts.lst' list.     |
| `-PE`                    | Performs the ping scan by using 'ICMP Echo requests' against the target. |
| <br>`--disable-arp-ping` |                                                                          |
| `-Pn`                    | Disable the ICMP echo requests                                           |
| `-n`                     | Disables DNS resolution                                                  |
| `-sT`                    | TCP three-way handshake scan                                             |
| `-sU`<br>                | UDP scan                                                                 |
| `-oA <FIle-name>`        | Saves the results in all formats,                                        |
| `--script vuln `         |                                                                          |
| `--max-retries`          |                                                                          |
| `-sA`                    | TCP ACK scan, send a TCP packet with only the `ACK` flag                 |
| `-D RND:< No.>`          | Decoy scanning, generate random IP addresses                             |
| `--source-port 53`       | Scan From DNS Port                                                       |


```shell
curl -s https://crt.sh/\?q\=inlanefreight.com\&output\=json | jq .


curl -s https://crt.sh/\?q\=inlanefreight.com\&output\=json | jq . | grep name | cut -d":" -f2 | grep -v "CN=" | cut -d'"' -f2 | awk '{gsub(/\\n/,"\n");}1;' | sort -u
```
# Cloud resources
## Google Search

|                                             |           |
| ------------------------------------------- | --------- |
| `intext:<site> inurl:amazonaws.com`         | for AWS   |
| `intext:<site> inurl:blob.core.windows.net` | for Azure |
## Domain.Glass
 Third-party provider [domain.glass](https://domain.glass/)  
## GrayHatWarfare

[grayhatwarfare](https://buckets.grayhatwarfare.com/) discover AWS, Azure, and GCP cloud storage, and even sort and filter by file format.

# FTP

```shell
openssl s_client -connect 10.129.14.136:21 -starttls ftp

```

# SMB

```shell
smbclient -N -L //10.129.14.128
```

| option | use                                             |
| ------ | ----------------------------------------------- |
| `-N`   | nopass                                          |
| `-L`   | look at what services are available on a server |

```shell
mbclient //<IP>/<SHARES>
```

```shell
rpcclient -U "" 10.129.14.128
```

| options                     | use              |
| --------------------------- | ---------------- |
| `rpcclient $> enumdomusers` | User Enumeration |

## Brute Forcing User RIDs
```shell
for i in $(seq 500 1100);do rpcclient -N -U "" 10.129.14.128 -c "queryuser 0x$(printf '%x\n' $i)" | grep "User Name\|user_rid\|group_rid" && echo "";done
```
## Impacket - Samrdump.py
```shell
samrdump.py <IP>
```

## Crackmapexec

```shell-session
crackmapexec smb 10.129.14.128 --shares -u '' -p ''
```
# NFS

## Show Available NFS Shares
```shell-session
showmount -e 10.129.14.128
```
## Mounting NFS

```shell-session
mkdir target-NFS
sudo mount -t nfs 10.129.14.128:/ ./target-NFS/ -o nolock
```
# DNS
```shell
dig soa www.inlanefreight.com

dig ns inlanefreight.htb @10.129.14.128

dig CH TXT version.bind 10.129.120.85

dig any inlanefreight.htb @10.129.14.128

dig axfr inlanefreight.htb @10.129.14.128 #Zone transfer

for sub in $(cat /opt/useful/seclists/Discovery/DNS/subdomains-top1million-110000.txt);do dig $sub.inlanefreight.htb @10.129.14.128 | grep -v ';\|SOA' | sed -r '/^\s*$/d' | grep $sub | tee -a subdomains.txt;done #Subdomain Brute Forcing

dnsenum --dnsserver 10.129.14.128 --enum -p 0 -s 0 -o subdomains.txt -f /opt/useful/seclists/Discovery/DNS/subdomains-top1million-110000.txt inlanefreight.htb

```

# SMTP

```shell
telnet 10.129.14.128 25

```
## Nmap - Open Relay

```shell
sudo nmap 10.129.14.128 -p25 --script smtp-open-relay -v
```
