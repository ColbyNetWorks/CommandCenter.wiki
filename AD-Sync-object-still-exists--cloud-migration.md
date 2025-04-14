🛠️ Guide: Clearing OnPremisesImmutableId via Microsoft Graph to Fix Sync Errors
✅ Overview
This guide walks through how to resolve sync issues caused by stale or conflicting OnPremisesImmutableId attributes in Microsoft Entra ID (Azure AD), particularly after restoring cloud-only accounts or changing sync scopes.

🧩 Pre-requisites
PowerShell 7.5 or later

Azure AD Connect installed and configured

Administrative credentials for Entra ID

The Microsoft.Graph PowerShell module

🔧 Step-by-Step Instructions
🔹 1. Install PowerShell 7.5
If not already installed, download it from: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell

🔹 2. Install the Microsoft Graph PowerShell module
powershell
Copy
Edit
Install-Module Microsoft.Graph -Scope CurrentUser
If prompted to trust the repository, select Yes.

🔹 3. Connect to Microsoft Graph with required scopes
powershell
Copy
Edit
Connect-MgGraph -Scopes "User.ReadWrite.All", "Domain.ReadWrite.All", "Directory.AccessAsUser.All"
🔐 A login prompt will appear. Use an account with appropriate permissions (usually Global Admin or Hybrid Identity Administrator).

🔹 4. Check the current OnPremisesImmutableId of the affected user
Replace <user>@example.com with the target user's UPN:

powershell
Copy
Edit
Get-MgUser -UserId "<user>@example.com" -Property OnPremisesImmutableId,UserPrincipalName,Id | Format-List UserPrincipalName,OnPremisesImmutableId,Id
Take note of the current OnPremisesImmutableId value. If it exists, that’s likely the conflict causing sync errors.

🔹 5. Clear (nullify) the OnPremisesImmutableId
powershell
Copy
Edit
Invoke-MgGraphRequest -Method PATCH -Uri "https://graph.microsoft.com/v1.0/Users/<user>@example.com" -Body @{OnPremisesImmutableId = $null}
This disassociates the user object from any on-prem AD object, effectively converting it to cloud-only.

🔹 6. Confirm the change
Re-run the previous check:

powershell
Copy
Edit
Get-MgUser -UserId "<user>@example.com" -Property OnPremisesImmutableId | Format-List
The OnPremisesImmutableId value should now be blank.

🔹 7. Trigger a delta sync
From your Azure AD Connect server, open PowerShell and run:

powershell
Copy
Edit
Start-ADSyncSyncCycle -PolicyType Delta
📌 This tells Azure AD Connect to sync recent changes and clears the sync error for that object.