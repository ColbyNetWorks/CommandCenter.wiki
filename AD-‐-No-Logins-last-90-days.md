Run this to get a report of devices that haven't logged in within the last 90 days or change the days, you can also have powershell auto delete them and create exceptions too but maybe a report is good enough. You probably have this already but:
```powershell
# Set the threshold for inactivity in days (e.g., 90 days)
$daysInactive = 90
$time = (Get-Date).AddDays(-$daysInactive)
 
# Get computers that have not logged in within the past 90 days
$inactiveComputers = Get-ADComputer -Filter {LastLogonTimestamp -lt $time -and Enabled -eq $true} -Property Name, LastLogonTimestamp
 
# Set the path for the report
$reportPath = "C:\Temp\InactiveComputersReport.csv"
 
# Create a custom object and export to CSV
$report = $inactiveComputers | Select-Object Name, @{Name="LastLogonDate";Expression={[DateTime]::FromFileTime($_.LastLogonTimestamp)}}
$report | Export-Csv -Path $reportPath -NoTypeInformation -Encoding UTF8
 
Write-Output "Report generated at $reportPath"
```
\



Option 2 (used 2025-07-24) find users without logins
```powershell
$DaysInactive = 400
$Time = (Get-Date).AddDays(-$DaysInactive)

Get-ADUser -Filter {Enabled -eq $true -and LastLogonDate -lt $Time} `
  -Properties LastLogonDate |
  Select-Object Name, SamAccountName, LastLogonDate |
  Export-Csv -Path "C:\Reports\InactiveADUsers.csv" -NoTypeInformation
```