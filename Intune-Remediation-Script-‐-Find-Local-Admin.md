```powershell

function Resolve-SID {
    param (
        [string]$sid
    )
    try {
        $objSID = New-Object System.Security.Principal.SecurityIdentifier($sid)
        $objUser = $objSID.Translate([System.Security.Principal.NTAccount])
        return $objUser.Value
    } catch {
        return $sid
    }
}

$admins = Get-LocalGroupMember -Group "Administrators" | ForEach-Object {
    if ($_.Name -match "^S-\d+-\d+") {
        Resolve-SID $_.SID.Value
    } else {
        $_.Name
    }
}

$admins = $admins | Sort-Object -Unique
Write-Output "Local Admins: $($admins -join ', ')"

```