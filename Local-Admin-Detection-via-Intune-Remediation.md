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

# Administrators group SID
$adminGroupSID = "S-1-5-32-544"

# Get members of Administrators group via Directory Services
$group = [ADSI]"WinNT://./Administrators,group"
$rawMembers = $group.psbase.Invoke("Members")

$admins = foreach ($member in $rawMembers) {
    $path = $member.GetType().InvokeMember("ADsPath",'GetProperty',$null,$member,$null)
    $account = $path -replace "WinNT://","" -replace "/","\" 

    # Some accounts return as raw SIDs
    if ($account -match "^S-\d+-\d+") {
        Resolve-SID $account
    } else {
        $account
    }
}

$admins = $admins | Sort-Object -Unique
Write-Output "Local Admins: $($admins -join ', ')"

```