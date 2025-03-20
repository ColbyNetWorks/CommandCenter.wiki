webserversync.bat
```powershell
echo off
"C:\Program Files (x86)\WinSCP\winscp.com" /script=C:\Scripts\synclinuxfolders.txt
exit
```
---synclinuxfolders.txt
```powershell
echo off
# Automatically abort script on errors
option batch abort
# Disable overwrite confirmations that conflict with the previous
option confirm off
# Connect to SFTP server using a password
open sftp://root:password@192.168.1.200
# Synchronize file
synchronize remote -delete "D:\Data\Files" "/home/domain/user/public_html/pub/Files" 
keepuptodate "D:\Data\Intranet Staff Files" "/home/domain/user/public_html/pub/Files" 
Disconnect
close
Exit
```