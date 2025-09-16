#### `The /lucky.php page has a button that appears to be disabled. Try to enable the button, and then click it to get the flag.`

HTB{d154bl3d_bu770n5_w0n7_570p_m3}

![[Screenshot_2025-08-15_01_39_33.png]]

#### `The /admin.php page uses a cookie that has been encoded multiple times. Try to decode the cookie until you get a value with 31-characters. Submit the value as the answer.`

ASCII hex-> base64
```ASCI-Hex-> base64
3dac93b8cd250aa8c1a36fffc79a17a
```

#### `Once you decode the cookie, you will notice that it is only 31 characters long, which appears to be an md5 hash missing its last character. So, try to fuzz the last character of the decoded md5 cookie with all alpha-numeric characters, while encoding each request with the encoding methods you identified above. (You may use the "alphanum-case.txt" wordlist from Seclist for the payload)`


![[Pasted image 20250815024651.png]]

![[Pasted image 20250815024806.png]]