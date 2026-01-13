1) Export Shared Mailbox Access to CSV (Exchange Online)

```powershell
# ----- Connect to Exchange Online -----
# Requires Exchange Online PowerShell V2 module (EXO V2)
# Install-Module ExchangeOnlineManagement -Scope CurrentUser
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline

# ----- Output file -----
$timestamp = Get-Date -Format "yyyyMMdd-HHmmss"
$outFile = "c:\temp\SharedMailbox_Access_$timestamp.csv"

# Initialize array
$result = @()

# Get all shared mailboxes
$sharedMailboxes = Get-EXOMailbox -ResultSize Unlimited -RecipientTypeDetails SharedMailbox `
    -Properties DisplayName,PrimarySmtpAddress,GrantSendOnBehalfTo

foreach ($mbx in $sharedMailboxes) {
    $mbxId   = $mbx.PrimarySmtpAddress
    $mbxName = $mbx.DisplayName

    # 1) Full Access permissions (excluding NT AUTHORITY\SYSTEM and SELF)
    $fullAccess = Get-EXOMailboxPermission -Identity $mbxId -ResultSize Unlimited |
        Where-Object { -not $_.IsInherited -and $_.User -notmatch 'NT AUTHORITY\\SYSTEM|S-1-5-.*|SELF' }

    foreach ($perm in $fullAccess) {
        $result += [pscustomobject]@{
            SharedMailbox          = $mbxName
            SharedMailboxSMTP      = $mbxId
            PermissionType         = 'FullAccess'
            GrantedTo              = $perm.User
            AccessRights           = ($perm.AccessRights -join ';')
            Inherited              = $perm.IsInherited
            Notes                  = ''
        }
    }

    # 2) Send As (recipient permissions)
    $sendAs = Get-RecipientPermission -Identity $mbxId -ResultSize Unlimited -ErrorAction SilentlyContinue |
        Where-Object { $_.AccessRights -contains 'SendAs' -and $_.Trustee -notmatch 'NT AUTHORITY\\SELF|S-1-5-.*' }

    foreach ($sa in $sendAs) {
        $result += [pscustomobject]@{
            SharedMailbox          = $mbxName
            SharedMailboxSMTP      = $mbxId
            PermissionType         = 'SendAs'
            GrantedTo              = $sa.Trustee
            AccessRights           = ($sa.AccessRights -join ';')
            Inherited              = $false
            Notes                  = ''
        }
    }

    # 3) Send on Behalf (property on mailbox)
    if ($mbx.GrantSendOnBehalfTo -and $mbx.GrantSendOnBehalfTo.Count -gt 0) {
        foreach ($delegate in $mbx.GrantSendOnBehalfTo) {
            $result += [pscustomobject]@{
                SharedMailbox      = $mbxName
                SharedMailboxSMTP  = $mbxId
                PermissionType     = 'SendOnBehalf'
                GrantedTo          = $delegate
                AccessRights       = 'SendOnBehalf'
                Inherited          = $false
                Notes              = ''
            }
        }
    }
}

# Export to CSV
$result | Sort-Object SharedMailbox, PermissionType, GrantedTo | Export-Csv -NoTypeInformation -Encoding UTF8 -Path $outFile

Write-Host "Export complete: $outFile" -ForegroundColor Green

```

All Shared mailboxes a single user has
```powershell

# Connect to Exchange Online
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline

# Define the user
$user = "twalia@abcouncil.ab.ca"

# Output file
$timestamp = Get-Date -Format "yyyyMMdd-HHmmss"
$outFile = "C:\Temp\Mailboxes_$($user)_Access_$timestamp.csv"

# Initialize array
$result = @()

# Get all mailboxes (UserMailbox, SharedMailbox, etc.)
$mailboxes = Get-EXOMailbox -ResultSize Unlimited -Properties DisplayName,PrimarySmtpAddress,GrantSendOnBehalfTo

foreach ($mbx in $mailboxes) {
    $mbxId   = $mbx.PrimarySmtpAddress
    $mbxName = $mbx.DisplayName

    # Check FullAccess
    $fullAccess = Get-EXOMailboxPermission -Identity $mbxId -ResultSize Unlimited |
        Where-Object { $_.User -eq $user -and -not $_.IsInherited }

    foreach ($perm in $fullAccess) {
        $result += [pscustomobject]@{
            MailboxName      = $mbxName
            MailboxSMTP      = $mbxId
            PermissionType   = 'FullAccess'
            AccessRights     = ($perm.AccessRights -join ';')
        }
    }

    # Check SendAs
    $sendAs = Get-RecipientPermission -Identity $mbxId -ResultSize Unlimited -ErrorAction SilentlyContinue |
        Where-Object { $_.Trustee -eq $user -and $_.AccessRights -contains 'SendAs' }

    foreach ($sa in $sendAs) {
        $result += [pscustomobject]@{
            MailboxName      = $mbxName
            MailboxSMTP      = $mbxId
            PermissionType   = 'SendAs'
            AccessRights     = ($sa.AccessRights -join ';')
        }
    }

    # Check SendOnBehalf
    if ($mbx.GrantSendOnBehalfTo -contains $user) {
        $result += [pscustomobject]@{
            MailboxName      = $mbxName
            MailboxSMTP      = $mbxId
            PermissionType   = 'SendOnBehalf'
            AccessRights     = 'SendOnBehalf'
        }
    }
}

# Export to CSV
$result | Sort-Object MailboxName, PermissionType | Export-Csv -NoTypeInformation -Encoding UTF8 -Path $outFile

Write-Host "Export complete: $outFile" -ForegroundColor Green

# Disconnect
Disconnect-ExchangeOnline -Confirm:$false
```