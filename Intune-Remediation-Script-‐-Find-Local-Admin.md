### this is under Devices >> Scripts and Remediation >> Select Policy >> Monitor
```powershell
$admins = Get-LocalGroupMember -Group "Administrators" | ForEach-Object {
    [PSCustomObject]@{
        Name            = $_.Name
        ObjectClass     = $_.ObjectClass
        PrincipalSource = $_.PrincipalSource
        SID             = $_.SID.Value
        Type            = if ($_.Name -like "AzureAD\*") { "Azure AD User" } else { "Local or Other" }
    }
}

$adminsOutput = $admins | ForEach-Object {
    "$($_.Name) | $($_.ObjectClass) | $($_.PrincipalSource) | $($_.SID) | $($_.Type)"
}

Write-Output "Local Admins:`n$($adminsOutput -join "`n")"
```
