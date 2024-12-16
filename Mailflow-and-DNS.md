is more specific to the DNS client configuration in Windows, which might be used for systems that participate in DNS dynamic updates.
```powershell
register-dnsclient 
```
is a more direct command to trigger a DNS refresh for all the DNS records, including PTR and A records, on Windows machines.
```powershell
ipconfig /registerdns
```


