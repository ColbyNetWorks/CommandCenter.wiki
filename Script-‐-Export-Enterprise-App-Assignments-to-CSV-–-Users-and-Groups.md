```powershell
Connect-MgGraph -Scopes "Application.Read.All","Directory.Read.All"

# Get all enterprise applications (service principals)
$ServicePrincipals = Get-MgServicePrincipal -All

# Preload all users and groups to avoid repeated calls
$AllUsers = Get-MgUser -All | Select-Object Id, UserPrincipalName
$AllGroups = Get-MgGroup -All | Select-Object Id, DisplayName

$Report = @() # Initialize array to store CSV lines

foreach ($App in $ServicePrincipals) {
    # Get assignments for this app (users and groups)
    $Assignments = Get-MgServicePrincipalAppRoleAssignedTo -ServicePrincipalId $App.Id -All | Where-Object { $_.PrincipalType -in @("User","Group") }
    
    foreach ($Assignment in $Assignments) {
        $PrincipalName = if ($Assignment.PrincipalType -eq "User") {
            ($AllUsers | Where-Object { $_.Id -eq $Assignment.PrincipalId }).UserPrincipalName
        } elseif ($Assignment.PrincipalType -eq "Group") {
            ($AllGroups | Where-Object { $_.Id -eq $Assignment.PrincipalId }).DisplayName
        } else {
            $Assignment.PrincipalId
        }

        $Report += [PSCustomObject]@{
            AppName       = $App.DisplayName
            AppId         = $App.AppId
            PrincipalType = $Assignment.PrincipalType
            PrincipalName = $PrincipalName
        }
    }
}

# Export to CSV
$CsvPath = "C:\Temp\EnterpriseAppAssignments1.csv"
$Report | Export-Csv -Path $CsvPath -NoTypeInformation

Write-Output "Export complete: $CsvPath"
```