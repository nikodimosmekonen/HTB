### Wafw00f


#### `Determine the Apache version running on app.inlanefreight.local on the target system. (Format: 0.0.0)`

#### `On which operating system is the dev.inlanefreight.local webserver running in the target system? Respond with the name only, e.g., Debian.`



```shell
nmap -sC -sV 10.129.80.176  -Pn
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 3f:4c:8f:10:f1:ae:be:cd:31:24:7c:a1:4e:ab:84:6d (RSA)
|   256 7b:30:37:67:50:b9:ad:91:c0:8f:f7:02:78:3b:7c:02 (ECDSA)
|_  256 88:9e:0e:07:fe:ca:d0:5c:60:ab:cf:10:99:cd:6c:a7 (ED25519)
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
| http-methods: 
|_  Supported Methods: GET POST OPTIONS HEAD
|_http-server-header: Apache/2.4.41 (Ubuntu)
|_http-title: Testing Default Vhosts
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

```


```shell
whatweb 10.129.80.176 -v
WhatWeb report for http://10.129.80.176
Status    : 200 OK
Title     : Testing Default Vhosts
IP        : 10.129.80.176
Country   : RESERVED, ZZ

Summary   : Apache[2.4.41], HTML5, HTTPServer[Ubuntu Linux][Apache/2.4.41 (Ubuntu)]

Detected Plugins:
[ Apache ]
	The Apache HTTP Server Project is an effort to develop and 
	maintain an open-source HTTP server for modern operating 
	systems including UNIX and Windows NT. The goal of this 
	project is to provide a secure, efficient and extensible 
	server that provides HTTP services in sync with the current 
	HTTP standards. 

	Version      : 2.4.41 (from HTTP Server Header)
	Google Dorks: (3)
	Website     : http://httpd.apache.org/

[ HTML5 ]
	HTML version 5, detected by the doctype declaration 


[ HTTPServer ]
	HTTP server header string. This plugin also attempts to 
	identify the operating system from the server header. 

	OS           : Ubuntu Linux
	String       : Apache/2.4.41 (Ubuntu) (from server string)

HTTP Headers:
	HTTP/1.1 200 OK
	Date: Fri, 08 Aug 2025 09:53:10 GMT
	Server: Apache/2.4.41 (Ubuntu)
	Last-Modified: Mon, 16 Aug 2021 18:15:18 GMT
	ETag: "b8-5c9b12f02857c-gzip"
	Accept-Ranges: bytes
	Vary: Accept-Encoding
	Content-Encoding: gzip
	Content-Length: 141
	Connection: close
	Content-Type: text/html
```

#### `Which CMS is used on app.inlanefreight.local on the target system? Respond with the name only, e.g., WordPress.`


- after adding 
	- `sudo echo "10.129.80.176 dev.inlanefreight.local app.inlanefreight.local" >> /etc/hosts`
	

```shell
whatweb http://dev.inlanefreight.local/ -v -a3
WhatWeb report for http://dev.inlanefreight.local/
Status    : 200 OK
Title     : Home
IP        : 10.129.80.176
Country   : RESERVED, ZZ

Summary   : Apache[2.4.41], Bootstrap, Cookies[02a93f6429c54209e06c64b77be2180d], HTML5, HTTPServer[Ubuntu Linux][Apache/2.4.41 (Ubuntu)], HttpOnly[02a93f6429c54209e06c64b77be2180d], JQuery, MetaGenerator[Joomla! - Open Source Content Management], OpenSearch[http://dev.inlanefreight.local/index.php/component/search/?layout=blog&amp;id=9&amp;Itemid=101&amp;format=opensearch], Script

Detected Plugins:
[ Apache ]
	The Apache HTTP Server Project is an effort to develop and 
	maintain an open-source HTTP server for modern operating 
	systems including UNIX and Windows NT. The goal of this 
	project is to provide a secure, efficient and extensible 
	server that provides HTTP services in sync with the current 
	HTTP standards. 

	Version      : 2.4.41 (from HTTP Server Header)
	Google Dorks: (3)
	Website     : http://httpd.apache.org/

[ Bootstrap ]
	Bootstrap is an open source toolkit for developing with 
	HTML, CSS, and JS. 

	Website     : https://getbootstrap.com/

[ Cookies ]
	Display the names of cookies in the HTTP headers. The 
	values are not returned to save on space. 

	String       : 02a93f6429c54209e06c64b77be2180d

[ HTML5 ]
	HTML version 5, detected by the doctype declaration 


[ HTTPServer ]
	HTTP server header string. This plugin also attempts to 
	identify the operating system from the server header. 

	OS           : Ubuntu Linux
	String       : Apache/2.4.41 (Ubuntu) (from server string)

[ HttpOnly ]
	If the HttpOnly flag is included in the HTTP set-cookie 
	response header and the browser supports it then the cookie 
	cannot be accessed through client side script - More Info: 
	http://en.wikipedia.org/wiki/HTTP_cookie 

	String       : 02a93f6429c54209e06c64b77be2180d

[ JQuery ]
	A fast, concise, JavaScript that simplifies how to traverse 
	HTML documents, handle events, perform animations, and add 
	AJAX. 

	Website     : http://jquery.com/

[ MetaGenerator ]
	This plugin identifies meta generator tags and extracts its 
	value. 

	String       : Joomla! - Open Source Content Management

[ OpenSearch ]
	This plugin identifies open search and extracts the URL. 
	OpenSearch is a collection of simple formats for the 
	sharing of search results. 

	String       : http://dev.inlanefreight.local/index.php/component/search/?layout=blog&amp;id=9&amp;Itemid=101&amp;format=opensearch

[ Script ]
	This plugin detects instances of script HTML elements and 
	returns the script language/type. 


HTTP Headers:
	HTTP/1.1 200 OK
	Date: Fri, 08 Aug 2025 10:00:42 GMT
	Server: Apache/2.4.41 (Ubuntu)
	Set-Cookie: 02a93f6429c54209e06c64b77be2180d=bcu5qfiumlo3ljv7lfk57982d5; path=/; HttpOnly
	Expires: Wed, 17 Aug 2005 00:00:00 GMT
	Last-Modified: Fri, 08 Aug 2025 10:00:42 GMT
	Cache-Control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0
	Pragma: no-cache
	Vary: Accept-Encoding
	Content-Encoding: gzip
	Content-Length: 4010
	Connection: close
	Content-Type: text/html; charset=utf-8

```