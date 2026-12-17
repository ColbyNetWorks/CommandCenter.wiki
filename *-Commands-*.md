[Return: root](Home)
```powershell 
run > shell:startup
```
```powershell
DISM /Online /Cleanup-Image /RestoreHealth
```
```powershell
sfc /scannow
```
```powershell
wmic diskdrive get status
```
```powershell
pathping 192.168.1.1
````

```powershell
Connect-ExchangeOnline
```
```powershell
outlook.exe /resetnavpane
```
```powershell
Install-Module ExchangeOnlineManagement 
```
```powershell
Connect-MicrosoftTeams
```

```powershell
net use G: "\domain.com\Data\" /persistent:yes
```
Check what's shared
```powershell
Net share
```
test DNS server
```powershell
nslookup somehost.sr.com 10.1.1.5
```
```powershell
start-adsyncsynccycle -policytype delta
```
```powershell
Start-ADSyncSyncCycle -PolicyType Initial
```
make a symbolic link 
```powershell
mklink /H Link Target
```
Palo Alto search 
```powershell
( addr.src eq '24.84.20.206') and (receive_time geq '2025/02/28 08:00:00' and receive_time leq '2025/02/28 14:30:11')
```
```powershell
Net localgroup Administrators /add "AzureAD\<users office 365 email address>"
```
ssh to linux
```powershell
ssh -i "c:\users\username\sh\Aec2instances.pem" username[@10.10.10.10](mailto:device42@10.128.1.108)-p 404
```
check hybrid joined cmd
```powershell
dsregcmd /status
```
Computer Hash Autopilot
```powershell
Shift + F10
powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
Install-Script -Name Get-WindowsAutopilotInfo -Force
Get-WindowsAutopilotInfo.ps1 -OutputFile D:\HWID.csv
```
GPresult for a user
```powershell
gpresult /USER DOMAIN\USERNAME/R
```
gpresult from another workstation
```powershell
gpresult /user DOMAIN\username /h c:\Temp\rep.html
```
```powershell
route print
```
```powershell
Add-AppxPackage -Path C:\Users\Username\Downloads\MSTeams-x64.msix
```
Test connection to domain controller
```powershell
nltest /dsgetdc:yourdomain.com
```
```powershell
https://graph.microsoft.com/beta/deviceManagement/deviceManagementScripts/abd2-f36cd2762326
```
bitlocker status
```powershell
manage-bde -status
```

```powershell
manage-bde -protectors -add C: -TPM
```
```powershell
Chkdsk /f c
```
```powershell
printui /s /t2
```
```powershell
FG CLI: Config User Samk ///// show full
```
get list of all aliases
```powershell
Get-Recipient | Select DisplayName, RecipientType, EmailAddresses | Export-Csv EmailAddresses.csv
```
Add RSAT: AD domain services 
```powershell
Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0
```
```powershell
dsregcmd.exe /debug /leave
```
```powershell
Win + R msinfo32
```
RSH server
```powershell
Change user /install
```
```powershell
change user /execute
```
```powershell
New-PSDrive -Name G -PSProvider FileSystem -Root "\\domain.local\G_data" -Persist
```
```powershell
net use G: /delete
```
```powershell
Remove-PSDrive -Name G -ErrorAction SilentlyContinue
```
```powershell
New-PSDrive -Name G -PSProvider FileSystem -Root "\domain.local\data" -Persist
```

```powershell
robocopy "C:\Users\username\Downloads" "C:\Users\username\dest" /MIR
```
```powershell
tasklist /svc
```
```powershell
whoami
```
Copy specific files to another path
```powershell
robocopy "D:\" "C:\ExportD" *.doc *.docx *.xls *.xlsx *.pdf *.ppt /s /log:C:\ExportD\logfile.txt
```
```powershell
CTRL SHIFT L (list on excel) Filter
```
```powershell
javaws jviewer.jnlp
```
```powershell
inetcpl.cpl
```

Open port 135 on PC
```powershell
New-Object System.Net.Sockets.TcpClient("10.16.23.78", 135)
```
```powershell
Rename-Computer NAME
```
Compare Files eg. "C:\Program Files (x86)\example1.doc" "C:\Program Files (x86)\example2.doc"
```powershell
fc /l
```
Direct command to trigger dns refresh 
```powershell
ipconfig /registerdns
```
DNS client configuration in windows to participate in DNS dynamic updates
```powershell
register-dnsclient
```
```powershell
getmac
```
shutdown /s to see full options (r=reboot)
```powershell
shutdown /r
```
get Windows activation status
```powershell
slmgr /xpr
```
show up interfaces
```powershell
netsh interface show interface
```

Get list of members in a group on AD
```powershell
Get-ADGroupMember "Admin" | select name | Export-CSV "C:\Users\user\Desktop\1.csv" -NoTypeInformation
```

uninstall FortiClient - reboots machine
```powershell
wmic product where "name like 'Forti%%wmic product where "name like 'Forti%%'" call uninstall /nointeractive'" call uninstall /nointeractive
```

adds fax and scan
```powershell 
dism /Online /Add-Capability`<br>`/CapabilityName:Print.Fax.Scan~~~~0.0.1.0
```

Task Scheduler 
```powershell
Start a program: C:\Windows\System32\shutdown.exe Arguments: /r
```

UPDATES:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
```

(module allows you to manage Windows updates using PowerShell command)
```powershell
Install-Module PSWindowsUpdate
```
This command queries the system for any available updates 
```powershell
Get-WindowsUpdates
```
this command automatically installs the updates found by Get-WindowsUpdates
```powershell
Install-WindowsUpdates
```


Yellow
```powershell
Color E
```
Removes TPM and PIN protector from C drive 
```powershell
manage-bde -protectors -delete C: -Type TPMAndPIN
```
win license key
```powershell
(Get-WmiObject -query 'select * from SoftwareLicensingService').OA3xOriginalProductKey
```
hide from exchange list Global Access List 
```powershell
msExchHideFromAddressLists
```

Shutdown computer after 5 minutes
```powershelll
shutdown /s /f /t 300
```

```powershell
Turn on or off auto reply to external only:
Turn on:
Set-MailboxAutoReplyConfiguration -Identity "User@example.com" -AutoReplyState Enabled -ExternalMessage "Thank you for your email. I am currently out of the office and will respond to your message upon my return." -InternalMessage "" -ExternalAudience All
Turn off:
Set-MailboxAutoReplyConfiguration -Identity "User@example.com" -AutoReplyState Disabled -InternalMessage "" -ExternalMessage ""
```

Check what computer locked ad account
```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security';
    Id = 4740;
    StartTime = (Get-Date).AddDays(-1)
} | ForEach-Object {
    $event = [xml]$_.ToXml()
    [PSCustomObject]@{
        TimeCreated = $_.TimeCreated
        TargetAccount = $event.Event.EventData.Data[0].'#text'
        CallerComputerName = $event.Event.EventData.Data[1].'#text'
    }
} | Where-Object { $_.TargetAccount -like "*user-admin*" } | Sort-Object TimeCreated -Descending
```
Unlock ad account
```powershell
Unlock-ADAccount -Identity "username"
```

Export list of AD users that are active:
```powershell
Get-ADUser -Filter {Enabled -eq $true} -Properties DisplayName,SamAccountName,UserPrincipalName,EmailAddress |
Select-Object DisplayName,SamAccountName,UserPrincipalName,EmailAddress |
Export-Csv -Path "C:\ActiveUsers.csv" -NoTypeInformation
```

REMOTE DESKTOP AZUREAD RDP
```powershell
username:s:.\AzureAD\example@test.com
enablecredsspsupport:i:0
authentication level:i:2
enablerdsaadauth:i:1
```


Create local admin Powerhshell (will prompt to enter password)
```powershell
$Password = Read-Host "Enter password for LOCALADMIN" -AsSecureString
New-LocalUser -Name "LOCALADMIN" -Password $Password -FullName "Local Administrator" -Description "Local admin account"
Add-LocalGroupMember -Group "Administrators" -Member "LOCALADMIN"
```

repair trust relationship with DC
```powershell

Reset-ComputerMachinePassword -Server domainherverhostname -Credential domain.local\Administrator

This will reset the computer password and sync it with the Active Directory server. Next, we will need to test if the Trust Relationship is restored, to do this we can use the Test-ComputerSecureChannel cmdlet.

Test-ComputerSecureChannel
If the cmdlet returns False, then we can repair it using the following command. Again you will be prompted to enter the domain administrator password

Test-ComputerSecureChannel -Repair -Credential domain.local\Administrator

```

Local Admin - Windows 11 home 
```powershell
this: At the OOBE screen where it asks for an MS account, press Shift + F10 to open a Command Prompt.
Type OOBE\BYPASSNRO and press Enter. The system will reboot and restart OOBE with an option to create an offline/local accoun
```

Ping Log 5 days
```powershell
$Target = "8.8.8.8"
$LogFile = "C:\temp\pinglog.txt"
$EndTime = (Get-Date).AddDays(5)

while ((Get-Date) -lt $EndTime) {
    $Result = Test-Connection $Target -Count 1 -ErrorAction SilentlyContinue
    $TimeStamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    if ($Result) {
        "$TimeStamp - Reply from $($Result.Address): time=$($Result.ResponseTime)ms" |
            Out-File $LogFile -Append
    } else {
        "$TimeStamp - Request timed out" | Out-File $LogFile -Append
    }

    Start-Sleep -Seconds 5   # wait 5 seconds before next ping
}


```

Device manager 
```powershell
devmgmt.msc
```
update powershell (to start powershell 7.0 type: pwsh)

```powershell
winget install --id Microsoft.PowerShell --source winget
```

Disable Network Level Authentication for RDP
```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" -Name UserAuthentication -Value 0
Restart-Service TermService -Force
```

Power shell install location
```powershell
Start-Process -FilePath "*Installer.exe" -ArgumentList @(
    "/quiet",
    "/norestart",
    "/log", "C:\*Installer.txt"
) -Wait
```

Format USB
```powershell
Diskpart 
Select Disk #
Clean
```

AD User Groups / Permissions
```powershell
Get-ADPrincipalGroupMembership USERNAME | Select Name
```

Shared Mailbox Export Send As, Send on Behalf, and Full Permissions access
```powershell

$Results = @()

Get-Mailbox -RecipientTypeDetails SharedMailbox | ForEach-Object {

    $Mailbox = $_

    # Full Access
    $fullAccess = Get-MailboxPermission -Identity $Mailbox.PrimarySmtpAddress -ErrorAction SilentlyContinue |
    Where-Object {
        $_.AccessRights -contains "FullAccess" -and
        $_.User -ne "NT AUTHORITY\SELF" -and
        $_.IsInherited -eq $false
    } |
    ForEach-Object {
        [PSCustomObject]@{
            Mailbox    = $Mailbox.PrimarySmtpAddress
            Permission = "Full Access"
            User       = $_.User
        }
    }

    # Send As
    $sendAs = Get-RecipientPermission -Identity $Mailbox.PrimarySmtpAddress -ErrorAction SilentlyContinue |
    Where-Object {
        $_.Trustee -ne "NT AUTHORITY\SELF" -and
        $_.AccessRights -contains "SendAs"
    } |
    ForEach-Object {
        [PSCustomObject]@{
            Mailbox    = $Mailbox.PrimarySmtpAddress
            Permission = "Send As"
            User       = $_.Trustee
        }
    }

    # Send On Behalf
    $sendOnBehalf = foreach ($User in $Mailbox.GrantSendOnBehalfTo) {
        try {
            $ResolvedUser = (Get-Recipient $User -ErrorAction Stop).PrimarySmtpAddress
        }
        catch {
            $ResolvedUser = $User
        }

        [PSCustomObject]@{
            Mailbox    = $Mailbox.PrimarySmtpAddress
            Permission = "Send On Behalf"
            User       = $ResolvedUser
        }
    }

    # Safely add results
    $Results += @($fullAccess)
    $Results += @($sendAs)
    $Results += @($sendOnBehalf)

}

# Export only if data exists
if ($Results.Count -gt 0) {
    $Results | Export-Csv "C:\SharedMailboxPermissions.csv" -NoTypeInformation
    Write-Host "Export complete."
} else {
    Write-Host "No results found."
}
```

Windows activation
```powershell 
@echo off
cscript.exe //nologo %windir%\system32\slmgr.vbs /ipk XXXXX
cscript.exe //nologo %windir%\system32\slmgr.vbs /ato
```

AD Export All Users & get OU
```powershell
Import-Module ActiveDirectory

Get-ADUser -Filter * -Properties UserPrincipalName,EmailAddress,Enabled |
    Select-Object `
        Name,
        SamAccountName,
        UserPrincipalName,
        EmailAddress,
        Enabled,
        @{Name="Location";Expression={
            ($_.DistinguishedName -split ',') |
            Where-Object { $_ -like 'OU=*' } |
            Select-Object -First 1
        }} |
    Export-Csv "C:\Temp\AD_Users.csv" -NoTypeInformation -Encoding UTF8
```
Show mounted volumes \Volume{#######-#####-####-####-########}
```powershell
Get-CimInstance Win32_Volume | Select-Object DeviceID, DriveLetter, Label, Capacity
```
Search system logs for Volume
```powershell
$Volume = '#######-#####-####-####-########'

Get-WinEvent -FilterHashtable @{LogName='System'} |
    Where-Object { $_.Message -match $Volume } |
    Format-List TimeCreated, Id, ProviderName, LevelDisplayName, Message
```

Get AD Member of groups
```powershell
Get-ADPrincipalGroupMembership USERNAME | Select Name
```
Check the Volume Shadow Copy Service VSS writers for any errors or service related issue
```powershell
vssadmin list writers
```
check volume shadow copy service 
```powershell
vssadmin list shadows
```

List AD Users 
```powershell 
$ReviewDate = Get-Date -Format 'yyyyMMdd'
$OutputPath = "C:\Temp\AD_Users_$ReviewDate.csv"
Get-ADUser -Filter * -Properties DisplayName,Department,Enabled,LastLogonDate,Manager,whenCreated,PasswordLastSet,UserPrincipalName |
 Select-Object Name,SamAccountName,UserPrincipalName,DisplayName,Department,Enabled,LastLogonDate,whenCreated,PasswordLastSet,
  @{Name='Manager';Expression={if ($_.Manager) {(Get-ADUser $_.Manager -ErrorAction SilentlyContinue).Name}}} |
 Export-Csv -Path $OutputPath -NoTypeInformation -Encoding UTF8
```
0365 User Export MS Graph Powershell7
```powershell
Connect-MgGraph -Scopes 'User.Read.All','AuditLog.Read.All','Directory.Read.All'
$ReviewDate = Get-Date -Format 'yyyyMMdd'
$Properties = @('id','displayName','userPrincipalName','accountEnabled','userType','createdDateTime','employeeId','department','assignedLicenses','onPremisesSyncEnabled','signInActivity')
Get-MgUser -All -Property $Properties |
 Select-Object DisplayName,UserPrincipalName,AccountEnabled,UserType,CreatedDateTime,EmployeeId,Department,OnPremisesSyncEnabled,
  @{Name='LicenseCount';Expression={$_.AssignedLicenses.Count}},
  @{Name='LastSuccessfulSignIn';Expression={$_.SignInActivity.LastSuccessfulSignInDateTime}} |
 Export-Csv "C:\Temp\M365_Users_$ReviewDate.csv" -NoTypeInformation -Encoding UTF8
Disconnect-MgGraph
```
MFA Report MS Graph Powershell 7
```powershell
# Connect to Microsoft Graph
Connect-MgGraph -Scopes "User.Read.All","UserAuthenticationMethod.Read.All"

# Output location
$OutputPath = "C:\Temp\mfa report1.csv"

# Create output folder if it doesn't exist
New-Item -ItemType Directory -Path "C:\Temp" -Force | Out-Null

# Get all users
$users = Get-MgUser -All -Property Id,DisplayName,UserPrincipalName,AccountEnabled

# Build MFA report
$report = foreach ($user in $users) {

    try {
        $methods = @(Get-MgUserAuthenticationMethod -UserId $user.Id)

        # Exclude password and email authentication methods
        $mfaMethods = $methods | Where-Object {
            $_.AdditionalProperties.'@odata.type' -notin @(
                '#microsoft.graph.passwordAuthenticationMethod',
                '#microsoft.graph.emailAuthenticationMethod'
            )
        }

        [PSCustomObject]@{
            DisplayName       = $user.DisplayName
            UserPrincipalName = $user.UserPrincipalName
            AccountEnabled    = $user.AccountEnabled
            MFARegistered     = ($mfaMethods.Count -gt 0)
            MFAMethods        = ($mfaMethods | ForEach-Object {
                $_.AdditionalProperties.'@odata.type'
            }) -join '; '
        }
    }
    catch {
        [PSCustomObject]@{
            DisplayName       = $user.DisplayName
            UserPrincipalName = $user.UserPrincipalName
            AccountEnabled    = $user.AccountEnabled
            MFARegistered     = "ERROR"
            MFAMethods        = $_.Exception.Message
        }
    }
}

# Export to CSV
$report | Export-Csv $OutputPath -NoTypeInformation -Encoding UTF8

Write-Host ""
Write-Host "MFA report successfully exported to:"
Write-Host $OutputPath
Write-Host ""
Write-Host "Total users: $($report.Count)"
Write-Host "MFA registered: $(($report | Where-Object MFARegistered -eq $true).Count)"
Write-Host "MFA not registered: $(($report | Where-Object MFARegistered -eq $false).Count)"
```

Export AD Groups & Members
```powershell

# Output file
$OutputPath = "C:\Temp\AD_Group_Members1.csv"

# Create output directory if needed
$null = New-Item -Path (Split-Path $OutputPath) -ItemType Directory -Force

$Results = foreach ($Group in Get-ADGroup -Filter * -Properties GroupCategory, GroupScope) {

    try {
        # Direct members only
        $Members = @(Get-ADGroupMember -Identity $Group -ErrorAction Stop)

        # Uncomment for recursive membership:
        # $Members = @(Get-ADGroupMember -Identity $Group -Recursive -ErrorAction Stop)
    }
    catch {
        Write-Warning "Failed to get members for group '$($Group.Name)': $($_.Exception.Message)"
        continue
    }

    # Include empty groups
    if ($Members.Count -eq 0) {
        [PSCustomObject]@{
            GroupName     = $Group.Name
            GroupCategory = $Group.GroupCategory
            GroupScope    = $Group.GroupScope
            GroupDN       = $Group.DistinguishedName

            MemberType    = "Empty"
            MemberName    = $null
            MemberDN      = $null

            Username      = $null
            FirstName     = $null
            LastName      = $null
            Enabled       = $null
            Email         = $null
        }

        continue
    }

    foreach ($Member in $Members) {

        $Username  = $null
        $FirstName = $null
        $LastName  = $null
        $Enabled   = $null
        $Email     = $null

        if ($Member.ObjectClass -eq "user") {

            try {
                $User = Get-ADUser `
                    -Identity $Member.DistinguishedName `
                    -Properties GivenName,Surname,SamAccountName,Enabled,Mail `
                    -ErrorAction Stop

                $Username  = $User.SamAccountName
                $FirstName = $User.GivenName
                $LastName  = $User.Surname
                $Enabled   = $User.Enabled
                $Email     = $User.Mail
            }
            catch {
                Write-Warning "Failed to retrieve user details for '$($Member.Name)': $($_.Exception.Message)"
            }
        }

        [PSCustomObject]@{
            GroupName     = $Group.Name
            GroupCategory = $Group.GroupCategory
            GroupScope    = $Group.GroupScope
            GroupDN       = $Group.DistinguishedName

            MemberType    = $Member.ObjectClass
            MemberName    = $Member.Name
            MemberDN      = $Member.DistinguishedName

            Username      = $Username
            FirstName     = $FirstName
            LastName      = $LastName
            Enabled       = $Enabled
            Email         = $Email
        }
    }
}

# Export results
$Results |
    Sort-Object GroupName, MemberName |
    Export-Csv -Path $OutputPath -NoTypeInformation -Encoding UTF8

# Summary
Write-Host ""
Write-Host "====================================" -ForegroundColor Cyan
Write-Host "Export Complete" -ForegroundColor Green
Write-Host "Output File: $OutputPath"
Write-Host "Total Rows : $(@($Results).Count)"
Write-Host "====================================" -ForegroundColor Cyan
```

DKIM DMARC Resolve Check
```powerhshell
Resolve-DnsName selector1._domainkey.domainname.com -Type CNAME
Resolve-DnsName selector2._domainkey.domainname.com -Type CNAME
Resolve-DnsName _dmarc.domainname.com -Type TXT
```
Failed logins Powershell on AD 
```powershell
# Account to investigate
$Username = "enterusernamehere"

# Look back 7 days
$StartTime = (Get-Date).AddDays(-7)

Write-Host "Searching for failed login attempts for $Username..." -ForegroundColor Cyan

# Logon type descriptions
$LogonTypes = @{
    "2"  = "Interactive"
    "3"  = "Network"
    "4"  = "Batch"
    "5"  = "Service"
    "7"  = "Unlock"
    "8"  = "NetworkCleartext"
    "10" = "RemoteInteractive (RDP)"
    "11" = "CachedInteractive"
}

# Pull failed logon events
$Events = Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    ID        = 4625
    StartTime = $StartTime
} -ErrorAction SilentlyContinue

$Results = foreach ($Event in $Events) {

    $XML = [xml]$Event.ToXml()
    $Data = @{}

    foreach ($Item in $XML.Event.EventData.Data) {
        $Data[$Item.Name] = $Item.'#text'
    }

    if ($Data.TargetUserName -ieq $Username) {

        $LogonTypeText = $LogonTypes[$Data.LogonType]

        if (-not $LogonTypeText) {
            $LogonTypeText = $Data.LogonType
        }

        [PSCustomObject]@{
            DateTime      = $Event.TimeCreated
            Username      = $Data.TargetUserName
            Domain        = $Data.TargetDomainName
            LogonType     = $LogonTypeText
            SourceIP      = $Data.IpAddress
            Workstation   = $Data.WorkstationName
            Status        = $Data.Status
            SubStatus     = $Data.SubStatus
            FailureReason = $Data.FailureReason
            ProcessName   = $Data.ProcessName
        }
    }
}

if ($Results) {

    Write-Host "`nFailed Logins Found:" -ForegroundColor Green

    $Results |
        Sort-Object DateTime -Descending |
        Format-Table DateTime, Username, LogonType, SourceIP, Workstation, Status, SubStatus -AutoSize -Wrap

    Write-Host "`nSummary by Source IP:" -ForegroundColor Cyan

    $Results |
        Group-Object SourceIP |
        Sort-Object Count -Descending |
        Select-Object Count, Name |
        Format-Table -AutoSize
}
else {
    Write-Host "No failed login attempts found for $Username in the last 7 days." -ForegroundColor Yellow
}
```

File Server Folder Permissions
```powershell
$Path = \\SERVER\PATH\"
Get-Acl -Path $Path | Format-List Owner, AccessToString
```


```powershell

param(
  [Parameter(Mandatory=$true)]
  [string]$User,

  [string]$OutputPath = (Get-Location).Path
)

Import-Module ExchangeOnlineManagement -ErrorAction Stop

# Prompt for login (interactive/MFA friendly)
Connect-ExchangeOnline

# Resolve user identity once
$userRec = Get-Recipient -Identity $User -ErrorAction Stop
$userUpn = $userRec.PrimarySmtpAddress.ToString()
$userDn  = $userRec.DistinguishedName
$userSam = $userRec.Alias

Write-Host ("Reporting for: {0} <{1}>" -f $userRec.DisplayName, $userUpn) -ForegroundColor Cyan

if (-not (Test-Path $OutputPath)) { New-Item -ItemType Directory -Path $OutputPath | Out-Null }
$ts = Get-Date -Format "yyyyMMdd-HHmmss"

function Test-MatchUserString {
  param(
    [string]$Value,
    [string]$Upn,
    [string]$Dn,
    [string]$Sam
  )

  if ([string]::IsNullOrWhiteSpace($Value)) { return $false }

  $v   = $Value.ToLower()
  $upn = $Upn.ToLower()
  $dn  = $Dn.ToLower()
  $sam = $Sam.ToLower()

  # Match common formats: UPN/email, DN, DOMAIN\sam, or just sam
  return (
    $v -eq $upn -or
    $v -eq $dn  -or
    $v -match ("\\{0}$" -f [regex]::Escape($sam)) -or
    $v -eq $sam -or
    $v -like ("*{0}*" -f $upn)
  )
}

# Combined results container
$results = New-Object System.Collections.Generic.List[object]

# -------------------------
# 1) DL / mail-enabled group membership (direct)
# -------------------------
Write-Host "Scanning email-enabled groups (DLs + mail-enabled security)..." -ForegroundColor Cyan

$dgTypes = @("MailUniversalDistributionGroup","MailUniversalSecurityGroup","MailNonUniversalGroup")
$allDGs  = Get-Recipient -ResultSize Unlimited -RecipientTypeDetails $dgTypes

foreach ($g in $allDGs) {
  try {
    $members = Get-DistributionGroupMember -Identity $g.Identity -ResultSize Unlimited -ErrorAction Stop
    if ($members.PrimarySmtpAddress -contains $userUpn) {
      $results.Add([pscustomobject]@{
        User          = $userUpn
        RecordType    = "Group"
        Category      = "Distribution/MailEnabledSecurity"
        Name          = $g.DisplayName
        PrimarySmtp   = $g.PrimarySmtpAddress
        Details       = $g.RecipientTypeDetails
        FullAccess    = $null
        SendAs        = $null
        SendOnBehalf  = $null
      })
    }
  } catch { }
}

# -------------------------
# 2) Microsoft 365 Groups membership (best-effort)
# -------------------------
Write-Host "Scanning Microsoft 365 Groups (best-effort)..." -ForegroundColor Cyan

try {
  $allUnified = Get-UnifiedGroup -ResultSize Unlimited -ErrorAction Stop
  foreach ($ug in $allUnified) {
    try {
      $links = Get-UnifiedGroupLinks -Identity $ug.Identity -LinkType Members -ResultSize Unlimited -ErrorAction Stop
      if ($links.PrimarySmtpAddress -contains $userUpn) {
        $results.Add([pscustomobject]@{
          User          = $userUpn
          RecordType    = "Group"
          Category      = "Microsoft365Group"
          Name          = $ug.DisplayName
          PrimarySmtp   = $ug.PrimarySmtpAddress
          Details       = "Microsoft365Group"
          FullAccess    = $null
          SendAs        = $null
          SendOnBehalf  = $null
        })
      }
    } catch { }
  }
} catch {
  Write-Host "Unified group cmdlets not available in this session/tenant." -ForegroundColor Yellow
}

# -------------------------
# 3) Shared mailbox access (FullAccess, SendAs, SendOnBehalf)
# -------------------------
Write-Host "Scanning shared mailbox access (FullAccess/SendAs/SendOnBehalf)..." -ForegroundColor Cyan

$sharedMailboxes = Get-Mailbox -RecipientTypeDetails SharedMailbox -ResultSize Unlimited

foreach ($mbx in $sharedMailboxes) {

  # FullAccess
  $hasFull = $false
  try {
    $fullPerms = Get-MailboxPermission -Identity $mbx.Identity -ErrorAction Stop |
      Where-Object { $_.AccessRights -contains "FullAccess" -and $_.Deny -eq $false -and $_.IsInherited -eq $false }

    foreach ($p in $fullPerms) {
      if (Test-MatchUserString -Value $p.User.ToString() -Upn $userUpn -Dn $userDn -Sam $userSam) { $hasFull = $true; break }
    }
  } catch { }

  # SendAs
  $hasSendAs = $false
  try {
    $sendAsPerms = Get-RecipientPermission -Identity $mbx.Identity -ErrorAction Stop |
      Where-Object { $_.AccessRights -contains "SendAs" -and $_.Deny -eq $false }

    foreach ($p in $sendAsPerms) {
      if (Test-MatchUserString -Value $p.Trustee.ToString() -Upn $userUpn -Dn $userDn -Sam $userSam) { $hasSendAs = $true; break }
    }
  } catch { }

  # SendOnBehalf
  $hasSendOnBehalf = $false
  try {
    $sob = (Get-Mailbox -Identity $mbx.Identity -ErrorAction Stop).GrantSendOnBehalfTo
    if ($sob) {
      foreach ($entry in $sob) {
        if (Test-MatchUserString -Value $entry.ToString() -Upn $userUpn -Dn $userDn -Sam $userSam) { $hasSendOnBehalf = $true; break }
      }
    }
  } catch { }

  if ($hasFull -or $hasSendAs -or $hasSendOnBehalf) {
    $results.Add([pscustomobject]@{
      User          = $userUpn
      RecordType    = "SharedMailbox"
      Category      = "SharedMailboxAccess"
      Name          = $mbx.DisplayName
      PrimarySmtp   = $mbx.PrimarySmtpAddress
      Details       = $null
      FullAccess    = $hasFull
      SendAs        = $hasSendAs
      SendOnBehalf  = $hasSendOnBehalf
    })
  }
}

# -------------------------
# Export ONE combined CSV
# -------------------------
$outFile = Join-Path $OutputPath ("UserMailAccess_Combined_{0}.csv" -f $ts)

$results |
  Sort-Object RecordType, Category, Name |
  Export-Csv -NoTypeInformation -Path $outFile

Write-Host "Exported combined report:" -ForegroundColor Green
Write-Host ("  {0}" -f $outFile)

Disconnect-ExchangeOnline -Confirm:$false
```