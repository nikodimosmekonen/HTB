
#### `What is the IANA ID of the registrar of the inlanefreight.com domain?`

```shell
whois  inlanefreight.com
   Domain Name: INLANEFREIGHT.COM
   Registry Domain ID: 2420436757_DOMAIN_COM-VRSN
   Registrar WHOIS Server: whois.registrar.amazon
   Registrar URL: http://registrar.amazon.com
   Updated Date: 2025-07-01T22:45:43Z
   Creation Date: 2019-08-05T22:43:09Z
   Registry Expiry Date: 2026-08-05T22:43:09Z
   Registrar: Amazon Registrar, Inc.
   Registrar IANA ID: 468
   Registrar Abuse Contact Email: trustandsafety@support.aws.com
   Registrar Abuse Contact Phone: +1.2024422253
   Domain Status: clientDeleteProhibited https://icann.org/epp#clientDeleteProhibited
   Domain Status: clientTransferProhibited https://icann.org/epp#clientTransferProhibited
   Domain Status: clientUpdateProhibited https://icann.org/epp#clientUpdateProhibited
   Name Server: NS-1303.AWSDNS-34.ORG
   Name Server: NS-1580.AWSDNS-05.CO.UK
   Name Server: NS-161.AWSDNS-20.COM
   Name Server: NS-671.AWSDNS-19.NET
   DNSSEC: unsigned
   URL of the ICANN Whois Inaccuracy Complaint Form: https://www.icann.org/wicf/
>>> Last update of whois database: 2025-08-08T11:21:57Z <<<
```

#### `What http server software is powering the inlanefreight.htb site on the target system? Respond with the name of the software, not the version, e.g., Apache.`



```shell
whatweb 94.237.61.242:50189 -v
WhatWeb report for http://94.237.61.242:50189
Status    : 200 OK
Title     : inlanefreight
IP        : 94.237.61.242
Country   : FINLAND, FI

Summary   : HTML5, HTTPServer[nginx/1.26.1], nginx[1.26.1]

....SNIP.....

[ nginx ]
	Nginx (Engine-X) is a free, open-source, high-performance 
	HTTP server and reverse proxy, as well as an IMAP/POP3 
	proxy server. 

	Version      : 1.26.1
	Website     : http://nginx.net/
	
....SNIP.....


```

/etc/hosts
`94.237.61.242:50189		inlanefreight.htb`



```shell
gobuster vhost -u http://inlanefreight.htb:50189 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt --append-domain --domain inlanefreight.htb

===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:             http://inlanefreight.htb:50189
[+] Method:          GET
[+] Threads:         10
[+] Wordlist:        /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt
[+] User Agent:      gobuster/3.6
[+] Timeout:         10s
[+] Append Domain:   true
===============================================================
Starting gobuster in VHOST enumeration mode
===============================================================
Found: web1337.inlanefreight.htb Status: 200 [Size: 104]
Progress: 114441 / 114442 (100.00%)
===============================================================
Finished
===============================================================

```

/etc/hosts
`94.237.61.242:50189		inlanefreight.htb web1337.inlanefreight.htb`


```shell
ffuf -u http://web1337.inlanefreight.htb:50189/FUZZ -w /usr/share/wordlists/dirb/common.txt -t 50

        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       v2.1.0-dev
________________________________________________

 :: Method           : GET
 :: URL              : http://web1337.inlanefreight.htb:50189/FUZZ
 :: Wordlist         : FUZZ: /usr/share/wordlists/dirb/common.txt
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 50
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
________________________________________________

                        [Status: 200, Size: 104, Words: 4, Lines: 2, Duration: 2ms]
index.html              [Status: 200, Size: 104, Words: 4, Lines: 2, Duration: 3ms]
robots.txt              [Status: 200, Size: 99, Words: 6, Lines: 6, Duration: 8ms]
:: Progress: [4614/4614] :: Job [1/1] :: 0 req/sec :: Duration: [0:00:00] :: Errors: 0 ::

```


```shell
http://web1337.inlanefreight.htb:50189/robots.txt

User-agent: *
Allow: /index.html
Allow: /index-2.html
Allow: /index-3.html
Disallow: /admin_h1dd3n
```

#### `What is the API key in the hidden admin directory that you have discovered on the target system?`

```
http://web1337.inlanefreight.htb:50189/admin_h1dd3n/


Welcome to web1337 admin site
The admin panel is currently under maintenance, but the API is still accessible with the key e963d863ee0e82ba7080fbf558ca0d3f
```


#### ``
```shell
gobuster vhost -u http://web1337.inlanefreight.htb:50189 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt --append-domain
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:             http://web1337.inlanefreight.htb:50189
[+] Method:          GET
[+] Threads:         10
[+] Wordlist:        /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt
[+] User Agent:      gobuster/3.6
[+] Timeout:         10s
[+] Append Domain:   true
===============================================================
Starting gobuster in VHOST enumeration mode
===============================================================
Found: dev.web1337.inlanefreight.htb:50189 Status: 200 [Size: 123]
Progress: 114441 / 114442 (100.00%)
===============================================================
Finished
===============================================================
```


#### `After crawling the inlanefreight.htb domain on the target system, what is the email address you have found? Respond with the full email, e.g., mail@inlanefreight.htb. What is the API key the inlanefreight.htb developers will be changing too?`


/etc/hosts
`94.237.61.242:50189		inlanefreight.htb web1337.inlanefreight.htb dev.web1337.inlanefreight.htb:50189`


```shell
python ./ReconSpider.py http://dev.web1337.inlanefreight.htb:50189

cat results.json 
{
    "emails": [
        "1337testing@inlanefreight.htb"
    ],
    "links": [
        "http://dev.web1337.inlanefreight.htb:50189/index-291.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-615.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-815.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-329.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-458.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-949.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-114.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-574.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-799.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-895.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-202.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-555.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-334.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-80.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-247.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-795.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-302.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-769.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-577.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-465.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-226.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-728.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-561.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-785.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-760.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-403.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-687.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-977.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-379.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-326.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-989.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-988.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-567.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-755.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-335.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-734.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-472.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-531.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-332.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-203.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-585.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-737.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-342.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-631.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-938.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-944.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-220.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-384.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-727.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-105.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-933.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-300.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-641.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-862.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-798.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-189.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-948.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-525.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-888.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-204.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-733.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-789.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-504.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-459.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-134.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-408.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-364.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-292.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-918.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-224.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-807.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-660.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-24.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-909.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-626.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-635.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-437.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-643.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-77.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-947.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-244.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-748.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-166.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-165.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-385.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-939.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-254.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-1000.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-925.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-248.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-581.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-964.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-553.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-714.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-463.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-513.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-817.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-350.html",
        "http://dev.web1337.inlanefreight.htb:50189/index-431.html"
    ],
    "external_files": [],
    "js_files": [],
    "form_fields": [],
    "images": [],
    "videos": [],
    "audio": [],
    "comments": [
        "<!-- Remember to change the API key to ba988b835be4aa97d068941dc852ff33 -->"
    ]
}
```