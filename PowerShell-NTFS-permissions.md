for that NTFS permission issue that had on x folder, using this robocopy with security fix would check the source and fix the destination. 
 
```powershell
robocopy "\\source\acc" "\\dest\acc" /E /COPY:SOU /SECFIX /DCOPY:T /NODCOPY /R:1 /W:1 /LOG:"C:\permissions_restore_secfixed.log"
``` 
eg,
Source=backup with original ntfs
Dest=production fs with bad ntfs