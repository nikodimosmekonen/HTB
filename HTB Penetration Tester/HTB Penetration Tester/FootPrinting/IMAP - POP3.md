### `Figure out the exact organization name from the IMAP/POP3 service and submit it as the answer.`

- `InlaneFreight Ltd`

```shell
nmap 10.129.196.73 -sV -p 110,995,993,143 -sC      
Starting Nmap 7.95 ( https://nmap.org ) at 2025-08-06 02:21 EAT
Nmap scan report for 10.129.196.73
Host is up (0.17s latency).

PORT    STATE SERVICE  VERSION
110/tcp open  pop3     Dovecot pop3d
| ssl-cert: Subject: commonName=dev.inlanefreight.htb/organizationName=InlaneFreight Ltd/stateOrProvinceName=London/countryName=UK
| Not valid before: 2021-11-08T23:10:05
|_Not valid after:  2295-08-23T23:10:05
143/tcp open  imap     Dovecot imapd
993/tcp open  ssl/imap Dovecot imapd
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=dev.inlanefreight.htb/organizationName=InlaneFreight Ltd/stateOrProvinceName=London/countryName=UK
| Not valid before: 2021-11-08T23:10:05
|_Not valid after:  2295-08-23T23:10:05
995/tcp open  ssl/pop3 Dovecot pop3d
| ssl-cert: Subject: commonName=dev.inlanefreight.htb/organizationName=InlaneFreight Ltd/stateOrProvinceName=London/countryName=UK
| Not valid before: 2021-11-08T23:10:05
|_Not valid after:  2295-08-23T23:10:05
|_ssl-date: TLS randomness does not represent time

```

### `What is the FQDN that the IMAP and POP3 servers are assigned to?`

- `dev.inlanefreight.htb`



```shell
openssl s_client -connect 10.129.196.73:imaps
Connecting to 10.129.196.73
CONNECTED(00000003)
Can\'t use SSL_get_servername
depth=0 C=UK, ST=London, L=London, O=InlaneFreight Ltd, OU=DevOps DepÃartment, CN=dev.inlanefreight.htb, emailAddress=cto.dev@dev.inlanefreight.htb
verify error:num=18:self-signed certificate
verify return:1
depth=0 C=UK, ST=London, L=London, O=InlaneFreight Ltd, OU=DevOps DepÃartment, CN=dev.inlanefreight.htb, emailAddress=cto.dev@dev.inlanefreight.htb
verify return:1
---
Certificate chain
 0 s:C=UK, ST=London, L=London, O=InlaneFreight Ltd, OU=DevOps DepÃartment, CN=dev.inlanefreight.htb, emailAddress=cto.dev@dev.inlanefreight.htb
   i:C=UK, ST=London, L=London, O=InlaneFreight Ltd, OU=DevOps DepÃartment, CN=dev.inlanefreight.htb, emailAddress=cto.dev@dev.inlanefreight.htb
   a:PKEY: RSA, 2048 (bit); sigalg: sha256WithRSAEncryption
   v:NotBefore: Nov  8 23:10:05 2021 GMT; NotAfter: Aug 23 23:10:05 2295 GMT
....
<snip>

read R BLOCK
* OK [CAPABILITY IMAP4rev1 SASL-IR LOGIN-REFERRALS ID ENABLE IDLE LITERAL+ AUTH=PLAIN] HTB{roncfbw7iszerd7shni7jr2343zhrj}

```

### ` What is the customized version of the POP3 server?`

```shell
openssl s_client -connect 10.129.196.73:pop3s

....SNIP....

read R BLOCK
+OK InFreight POP3 v9.188
```

### ` What is the admin email address?`

```shell
? LOGIN robin robin
? OK [CAPABILITY IMAP4rev1 SASL-IR LOGIN-REFERRALS ID ENABLE IDLE SORT SORT=DISPLAY THREAD=REFERENCES THREAD=REFS THREAD=ORDEREDSUBJECT MULTIAPPEND URL-PARTIAL CATENATE UNSELECT CHILDREN NAMESPACE UIDPLUS LIST-EXTENDED I18NLEVEL=1 CONDSTORE QRESYNC ESEARCH ESORT SEARCHRES WITHIN CONTEXT=SEARCH LIST-STATUS BINARY MOVE SNIPPET=FUZZY PREVIEW=FUZZY LITERAL+ NOTIFY SPECIAL-USE] Logged in
? list "" "*"
* LIST (\Noselect \HasChildren) "." DEV
* LIST (\Noselect \HasChildren) "." DEV.DEPARTMENT
* LIST (\HasNoChildren) "." DEV.DEPARTMENT.INT
* LIST (\HasNoChildren) "." INBOX
? OK List completed (0.001 + 0.000 secs).
? select dev.department.int
? NO Mailbox doesnt exist: dev.department.int (0.001 + 0.000 secs).
? select DEV.DEPARTMENT.INT
* FLAGS (\Answered \Flagged \Deleted \Seen \Draft)
* OK [PERMANENTFLAGS (\Answered \Flagged \Deleted \Seen \Draft \*)] Flags permitted.
* 1 EXISTS
* 0 RECENT
* OK [UIDVALIDITY 1636414279] UIDs valid
* OK [UIDNEXT 2] Predicted next UID
? OK [READ-WRITE] Select completed (0.001 + 0.000 secs).
? STATUS INBOX (MESSAGES)         
* STATUS INBOX (MESSAGES 0)
? OK Status completed (0.001 + 0.000 secs).
? STATUS DEV.DEPARTMENT.INT (MESSAGES)
* STATUS DEV.DEPARTMENT.INT (MESSAGES 1)
? OK [CLIENTBUG] Status on selected mailbox completed (0.001 + 0.000 secs).
? FETCH 1:1 (BODY{HEADER])          
? BAD Error in IMAP command FETCH: Invalid characters in atom (0.001 + 0.000 secs).
? FETCH 1:1 (BODY[HEADER])
* 1 FETCH (BODY[HEADER] {133}
Subject: Flag
To: Robin <robin@inlanefreight.htb>
From: CTO <devadmin@inlanefreight.htb>
Date: Wed, 03 Nov 2021 16:13:27 +0200

)
? OK Fetch completed (0.005 + 0.000 + 0.004 secs).
```

### `Try to access the emails on the IMAP server and submit the flag as the answer. (Format: HTB{...})`


```shell
? FETCH 1 (BODY)
* 1 FETCH (BODY ("text" "plain" ("charset" "us-ascii") NIL NIL "7bit" 34 1))
? FETCH 1 (BODY[1])  
* 1 FETCH (BODY[1] {34}
HTB{983uzn8jmfgpd8jmof8c34n7zio}
)
? OK Fetch completed (0.001 + 0.000 secs).
```