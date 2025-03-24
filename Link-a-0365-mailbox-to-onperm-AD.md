How to Link and Existing Office365 Mailbox to a New AD Account

1.	Make sure to stop the ADConnect from syncing to the cloud before the new Account is created in Active Directory 

2.	Run the below command for the user you want to get the ImmutableID for and copy the ObjectGUID

Get-ADUser -Identity username

 
3.	Next run the below command to convert it to a 64 String. Copy the objectGUID to the highlighted part

[Convert]::ToBase64String([guid]::New("eh39asd4-9181-29321-sea-fsjeida23167").ToByteArray())

 

This will convert and give an ImmutableID like C9FmJ2Oflo/aotmmzzk2==
Make sure to copy this ImmutableID


4.	Connect to Office365 from Powershell

Run the below command first and press “Y”

Set-ExecutionPolicy RemoteSigned

 

Run the below command next and press “Y”

Install-Module -Name ExchangeOnlineManagement

 

Press “Y” on the next prompt

 

Press “Y” on the next prompt

 

Run the below command to connect to O365 PowerShell. This will bring a login prompt. Enter admin credentials

Connect-ExchangeOnline

 


5.	Install MSOnline module

Enter below command and press “Y” on the prompt

Install-Module MSOnline

 
6.	Run the below command to connect to the Microsoft Online Service
This will bring a login prompt. Enter O365 Global Admin credentials

Connect-MsolService

 

7.	Run the below command adding the email address and notice the ImmutableID is different. Copy this ID

Get-MsolUser -UserPrincipalName admin@domain.com | FL

 

8.	Run the below command adding the email address to remove the ImmutableID from O365 side

Set-MsolUser -UserPrincipalName admin@domain.com -ImmutableId $null

 

9.	Run the below command to change the ImmutableID from O365 side for the user. Add the ImmutableID we got earlier from the Active Directory and the User Principal Name

Set-MsolUser -UserPrincipalName "admin@domain.com" -immutableID C9FmJ2Oflo/aotmmzzk2==


 
