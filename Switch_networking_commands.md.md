Ping path to an IP address
```powershell
pathping 192.168.104.42
```
SSH to a Linux box
```powershell
ssh -i "c:\users\username\sh\productionec2instances.pem" username@10.10.10.10 -p 404` 
```
Save route print to a file
```powershell
route print > C:\route_output.txt
```
Test DNS from a specific server
```powershell
nslookup somehost.sr.com 10.128.80.219
```


### Aruba Logging Config SMTP 

```powershell 

snmp-server vrf default
snmp-server trap-source interface vlan110 vrf default
snmp-server community CommunityName1
snmpv3 user Username1 auth sha auth-pass ciphertext thiswillbethecypherpassword priv aes priv-pass ciphertext thiswillbethecypherprivpassword 
snmp-server host 10.10.10.10 trap version v3 user Username1
snmpv3 context Viewname1  vrf default community CommunityName1
snmpv3 user Username1 context Viewname1

```
