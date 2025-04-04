Find usb audio devices
```powershell
Get-WmiObject Win32_USBControllerDevice | 
    ForEach-Object {
        [wmi]($_.Dependent)
    } | Where-Object { $_.Name -like "*Headset*" -or $_.Name -like "*Audio*" }
```
