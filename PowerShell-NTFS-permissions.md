(Get-Item 'C:\source1\accounting').GetAccessControl("Access") | Set-Acl -Path 'C:\source1 - current live\accounting'

- This should replace the NTFS permissions with source to destination