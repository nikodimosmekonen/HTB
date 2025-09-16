#### `Download the file flag.txt from the web root using wget from the Pwnbox. Submit the contents of the file as your answer.`

```shell
wget 10.129.201.55/flag.txt
--2025-08-11 05:54:10--  http://10.129.201.55/flag.txt
Connecting to 10.129.201.55:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 32 [text/plain]
Saving to: ‘flag.txt’

flag.txt            100%[===================>]      32  --.-KB/s    in 0s      

2025-08-11 05:54:10 (8.03 MB/s) - ‘flag.txt’ saved [32/32]

cat flag.txt 
b1a4ca918282fcd96004565521944a3b
```

#### `Upload the attached file named upload_win.zip to the target using the method of your choice. Once uploaded, unzip the archive, and run "hasher upload_win.txt" from the command line. Submit the generated hash as your answer.`

```shell
sudo impacket-smbserver share -smb2support /home/kali/Downloads
```

```PowerShell
PS C:\Users\htb-student> copy \\10.10.14.205\share\upload_win.zip
PS C:\Users\htb-student> dir


    Directory: C:\Users\htb-student


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-r---         9/9/2020   1:55 PM                Contacts
d-r---         9/9/2020   1:56 PM                Desktop
d-r---         9/9/2020   1:55 PM                Documents
d-r---         9/9/2020   1:55 PM                Downloads
d-r---         9/9/2020   1:55 PM                Favorites
d-r---         9/9/2020   1:55 PM                Links
d-r---         9/9/2020   1:55 PM                Music
d-r---         9/9/2020   1:55 PM                Pictures
d-r---         9/9/2020   1:55 PM                Saved Games
d-r---         9/9/2020   1:55 PM                Searches
d-r---         9/9/2020   1:55 PM                Videos
-a----        8/11/2025   3:57 AM            194 upload_win.zip
PS C:\Users\htb-student> Expand-Archive -Path .\upload_win.zip
PS C:\Users\htb-student> cd .\upload_win\
PS C:\Users\htb-student\upload_win> ls


    Directory: C:\Users\htb-student\upload_win


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a----         9/9/2020   4:34 PM             32 upload_win.txt


PS C:\Users\htb-student\upload_win> hasher.exe .\upload_win.txt
f458303ea783c224c6b4e7ef7f17eb9d
PS C:\Users\htb-student\upload_win>

```