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


Teams / Sharepoint permissions per user

may need to install module: Install-Module MicrosoftTeams -Scope CurrentUser
```powershell

# =========================
# Teams & Channels Access
# =========================

# Requires: MicrosoftTeams module
# Install-Module MicrosoftTeams -Scope CurrentUser
Import-Module MicrosoftTeams
Connect-MicrosoftTeams

$user = "user@domain.com"
$timestamp = Get-Date -Format "yyyyMMdd-HHmmss"
$teamsOut     = "C:\Temp\Teams_Access_$($user -replace '[^a-zA-Z0-9@._-]','_')_$timestamp.csv"
$channelsOut  = "C:\Temp\Teams_Channel_Access_$($user -replace '[^a-zA-Z0-9@._-]','_')_$timestamp.csv"

$teamsResult    = @()
$channelsResult = @()

# 1) Teams where the user is a member/owner/guest (fast)
$userTeams = Get-Team -User $user -ErrorAction SilentlyContinue

$i = 0; $total = $userTeams.Count
foreach ($t in $userTeams) {
    $i++
    Write-Host "[$i/$total] Processing team (member): $($t.DisplayName)" -ForegroundColor Cyan

    $membership = Get-TeamUser -GroupId $t.GroupId -ErrorAction SilentlyContinue | Where-Object { $_.User -ieq $user }
    $role = if ($membership) { $membership.Role } else { 'Member' }  # fallback

    $teamsResult += [pscustomobject]@{
        TeamName     = $t.DisplayName
        TeamGroupId  = $t.GroupId
        TeamVisibility = $t.Visibility
        User         = $user
        UserRole     = $role
        Source       = 'TeamMembership'
    }

    # Channels in this team
    $channels = Get-TeamChannel -GroupId $t.GroupId -ErrorAction SilentlyContinue
    foreach ($ch in $channels) {
        $hasAccess = $true
        $accessVia = 'InheritedFromTeam'
        if ($ch.MembershipType -in @('Private','Shared')) {
            $mem = Get-TeamChannelUser -GroupId $t.GroupId -ChannelId $ch.Id -ErrorAction SilentlyContinue |
                   Where-Object { $_.User -ieq $user }
            if ($mem) { $accessVia = 'ChannelMembership' } else { $hasAccess = $false; $accessVia = 'NotMember' }
        }
        if ($hasAccess) {
            $channelsResult += [pscustomobject]@{
                TeamName     = $t.DisplayName
                TeamGroupId  = $t.GroupId
                ChannelId    = $ch.Id
                ChannelName  = $ch.DisplayName
                ChannelType  = $ch.MembershipType   # Standard / Private / Shared
                User         = $user
                AccessVia    = $accessVia
            }
        }
    }
}

# 2) Also detect private/shared channels in OTHER teams where user is a channel member (but not a team member)
$allTeams = Get-Team -Archived:$false -ErrorAction SilentlyContinue
$otherTeams = $allTeams | Where-Object { $userTeams.GroupId -notcontains $_.GroupId }

$j = 0; $total2 = $otherTeams.Count
foreach ($t in $otherTeams) {
    $j++
    Write-Host "[$j/$total2] Scanning channels (non-member team): $($t.DisplayName)" -ForegroundColor DarkCyan

    $channels = Get-TeamChannel -GroupId $t.GroupId -ErrorAction SilentlyContinue |
                Where-Object { $_.MembershipType -in @('Private','Shared') }

    foreach ($ch in $channels) {
        $mem = Get-TeamChannelUser -GroupId $t.GroupId -ChannelId $ch.Id -ErrorAction SilentlyContinue |
               Where-Object { $_.User -ieq $user }
        if ($mem) {
            # Add a team record to indicate access via channel only
            $teamsResult += [pscustomobject]@{
                TeamName     = $t.DisplayName
                TeamGroupId  = $t.GroupId
                TeamVisibility = $t.Visibility
                User         = $user
                UserRole     = 'N/A'
                Source       = 'Shared/PrivateChannelOnly'
            }
            # And the channel record
            $channelsResult += [pscustomobject]@{
                TeamName     = $t.DisplayName
                TeamGroupId  = $t.GroupId
                ChannelId    = $ch.Id
                ChannelName  = $ch.DisplayName
                ChannelType  = $ch.MembershipType
                User         = $user
                AccessVia    = 'ChannelMembership'
            }
        }
    }
}

# Export
$teamsResult    | Sort-Object TeamName, Source, UserRole | Export-Csv -NoTypeInformation -Encoding UTF8 -Path $teamsOut
$channelsResult | Sort-Object TeamName, ChannelType, ChannelName | Export-Csv -NoTypeInformation -Encoding UTF8 -Path $channelsOut

Write-Host "Teams list saved to:     $teamsOut" -ForegroundColor Green
Write-Host "Channel access saved to: $channelsOut" -ForegroundColor Green

Disconnect-MicrosoftTeams
```