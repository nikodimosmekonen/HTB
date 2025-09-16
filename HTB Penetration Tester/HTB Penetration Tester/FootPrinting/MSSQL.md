### `Enumerate the target using the concepts taught in this section. List the hostname of MSSQL server.`

`ILF-SQL-01`


```shell
nmap --script ms-sql-info,ms-sql-empty-password,ms-sql-xp-cmdshell,ms-sql-config,ms-sql-ntlm-info,ms-sql-tables,ms-sql-hasdbaccess,ms-sql-dac,ms-sql-dump-hashes --script-args mssql.instance-port=1433,mssql.username=sa,mssql.password=,mssql.instance-name=MSSQLSERVER -sV -p 1433 10.129.252.62

Bug in ms-sql-hasdbaccess: no string output.
PORT     STATE SERVICE  VERSION
1433/tcp open  ms-sql-s Microsoft SQL Server 2019 15.00.2000.00; RTM
| ms-sql-empty-password: 
|_  10.129.252.62\MSSQLSERVER: 
| ms-sql-dac: 
|   10.129.252.62\MSSQLSERVER: 
|     port: 1434
|     state: closed
|_    error: ERROR
| ms-sql-ntlm-info: 
|   10.129.252.62\MSSQLSERVER: 
|     Target_Name: ILF-SQL-01
|     NetBIOS_Domain_Name: ILF-SQL-01
|     NetBIOS_Computer_Name: ILF-SQL-01
|     DNS_Domain_Name: ILF-SQL-01
|     DNS_Computer_Name: ILF-SQL-01
|_    Product_Version: 10.0.17763
| ms-sql-dump-hashes: 
|_  10.129.252.62\MSSQLSERVER: ERROR: Bad username or password
| ms-sql-config: 
|   10.129.252.62\MSSQLSERVER: 
|_  ERROR: Bad username or password
| ms-sql-tables: 
|   10.129.252.62\MSSQLSERVER: 
|_[10.129.252.62\MSSQLSERVER]
| ms-sql-xp-cmdshell: 
|_  (Use --script-args=ms-sql-xp-cmdshell.cmd='<CMD>' to change command.)
| ms-sql-info: 
|   10.129.252.62\MSSQLSERVER: 
|     Instance name: MSSQLSERVER
|     Version: 
|       name: Microsoft SQL Server 2019 RTM
|       number: 15.00.2000.00
|       Product: Microsoft SQL Server 2019
|       Service pack level: RTM
|       Post-SP patches applied: false
|     TCP port: 1433
|     Named pipe: \\10.129.252.62\pipe\sql\query
|_    Clustered: false


```

### ` Connect to the MSSQL instance running on the target using the account (backdoor:Password1), then list the non-default database present on the server.`


```shell
impacket-mssqlclient backdoor:Password1@10.129.252.62 -windows-auth
SQL (ILF-SQL-01\backdoor  dbo@master)> enum_db
name        is_trustworthy_on   
---------   -----------------   
master                      0   

tempdb                      0   

model                       0   

msdb                        1   

Employees                   0   

SQL (ILF-SQL-01\backdoor  dbo@master)> 
	
```