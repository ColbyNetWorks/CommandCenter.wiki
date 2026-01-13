1) Export USER Mailbox Access to CSV (Exchange Online)

```powershell
$user = "EMAIL@DOMAIN.COM"
$timestamp = Get-Date -Format "yyyyMMdd-HHmmss"
$outFile = "C:\temp\UserMailboxAccess_ALL_$($user -replace '[^a-zA-Z0-9@._-]','_')_$timestamp.csv"

$userRecipient = Get-EXORecipient -Identity $user -ErrorAction Stop

# Include common mailbox types (User, Shared, Room, Equipment)
$mailboxes = Get-EXOMailbox -ResultSize Unlimited -RecipientTypeDetails UserMailbox,SharedMailbox,RoomMailbox,EquipmentMailbox `
    -Properties DisplayName, PrimarySmtpAddress, RecipientTypeDetails, GrantSendOnBehalfTo

$result = @()
$i = 0; $total = $mailboxes.Count

foreach ($mbx in $mailboxes) {
    $i++
    Write-Host "[$i/$total] Checking: $($mbx.DisplayName)" -ForegroundColor Cyan

    $mbxId   = $mbx.PrimarySmtpAddress
    $mbxName = $mbx.DisplayName
    $mbxType = $mbx.RecipientTypeDetails

    # FullAccess (server-side filter)
    $fa = Get-EXOMailboxPermission -Identity $mbxId -User $user -ErrorAction SilentlyContinue |
          Where-Object { -not $_.IsInherited -and $_.AccessRights -contains 'FullAccess' }
    foreach ($p in $fa) {
        $result += [pscustomobject]@{
            MailboxName      = $mbxName
            MailboxSMTP      = $mbxId
            MailboxType      = $mbxType
            PermissionType   = 'FullAccess'
            AccessRights     = ($p.AccessRights -join ';')
        }
    }

    # SendAs (server-side filter)
    $sa = Get-RecipientPermission -Identity $mbxId -Trustee $user -ErrorAction SilentlyContinue |
          Where-Object { $_.AccessRights -contains 'SendAs' }
    foreach ($p in $sa) {
        $result += [pscustomobject]@{
            MailboxName      = $mbxName
            MailboxSMTP      = $mbxId
            MailboxType      = $mbxType
            PermissionType   = 'SendAs'
            AccessRights     = ($p.AccessRights -join ';')
        }
    }

    # SendOnBehalf
    if ($mbx.GrantSendOnBehalfTo) {
        $sobMatch = $false
        foreach ($delegate in $mbx.GrantSendOnBehalfTo) {
            $delegateStr = [string]$delegate
            if ($delegateStr -ieq $userRecipient.PrimarySmtpAddress -or
                $delegateStr -ieq $userRecipient.DisplayName -or
                $delegateStr -ieq $userRecipient.Alias) {
                $sobMatch = $true
                break
            }
        }
        if ($sobMatch) {
            $result += [pscustomobject]@{
                MailboxName      = $mbxName
                MailboxSMTP      = $mbxId
                MailboxType      = $mbxType
                PermissionType   = 'SendOnBehalf'
                AccessRights     = 'SendOnBehalf'
            }
        }
    }
}

if ($result.Count -eq 0) {
    Write-Host "No delegated access found for $user." -ForegroundColor Yellow
} else {
    $result | Sort-Object MailboxType, MailboxName, PermissionType |
        Export-Csv -NoTypeInformation -Encoding UTF8 -Path $outFile
    Write-Host "Export complete: $outFile" -ForegroundColor Green
}
```