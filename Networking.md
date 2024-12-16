# Common IT Commands

<details>
<summary>Click to expand the command table</summary>

| Command | Purpose |
|---------|---------|
| 🔗 [`nltest /dclist:domain.com`](#details) | ```powershell
# Purpose: Lists DNS servers in use
nltest /dclist:domain.com
``` |
| 🔗 [`ipconfig /all`](#details) | ```powershell
# Purpose: Displays all current TCP/IP network configuration values
ipconfig /all
``` |
| 🔗 [`ping domain.com`](#details) | ```powershell
# Purpose: Tests the reachability of a domain or IP address
ping domain.com
``` |

</details>






| **Command Name**        | **Purpose/Other**                                                                                       |
|-------------------------|-------------------------------------------------------------------------------------------------------|
| `Connect-ExchangeOnline` | Install-Module ExchangeOnlineManagement <br> Connect-MicrosoftTeams <br> Hidden from Exchange <br> [Set-UnifiedGroup](https://docs.microsoft.com/en-us/powershell/module/exchange/set-unifiedgroup?view=exchange-ps) -HiddenFromExchangeClientsEnabled:<br>$false & |
| `Connect-MicrosoftTeams` | Connect to Microsoft Teams |
| `Set-UnifiedGroup groupname -HiddenFromExchangeClientsEnabled:$false` | Unhide a Unified Group from Exchange Clients |
| `Microsoft Deployment Toolkit (MDT)` | Download MDT |
| `register-dnsclient` | Configures DNS client for dynamic updates |
| `ipconfig /registerdns` | Refreshes DNS records |
| `wmic product where "name like 'Forti%%'"` | Uninstalls Forti software (reboots PC) |
| `ssh -i "c:\users\username\sh\productionec2instances.pem" `<br>` username@10.10.10.10 -p 404` | SSH to a Linux box |
| `route print > C:\route_output.txt` | Save route print to a file |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Clean up Windows image |
| `dism /Online /Add-Capability`<br>`/CapabilityName:Print.Fax.Scan~~~~0.0.1.0` | Add fax and scan capabilities to Windows |
| `gpresult /user DOMAIN\username /h c:\Temp\rep.html` | Get Group Policy result for a user |
| `pathping 192.168.104.42` | Ping path to an IP address |
| `Add-AppxPackage -Path C:\Users\Username\MSTeams-x64.msix` | Install Teams MSXI via PowerShell |
| `nslookup somehost.sr.com 10.128.80.219` | Test DNS from a specific server |
| `start-adsyncsynccycle -policytype delta` | Run a delta sync for AD synchronization |
| `Start-ADSyncSyncCycle -PolicyType Initial` | Run an initial sync for AD synchronization |
| `nltest /dsgetdc:yourdomain.com` | Test connectivity to the domain controller |
| `https://graph.microsoft.com/beta/deviceManagement`<br>`/deviceManagementScripts/abd2-f36cd2762326` | Use to download script from Intune |
| `manage-bde -status` | Get BitLocker status |
| `manage-bde -protectors -delete C: -Type TPMAndPIN` | Remove BitLocker TPM and PIN protector |
| `manage-bde -protectors -add C: -TPM` | Add BitLocker TPM protector |
| `Net localgroup Administrators /add "AzureAD<users office 365 email address>"` | Add Azure AD user to local administrators |
| `FG CLI: Config User Samk ///// show full` | Show SAML config (VPN SSO) |
| `Get-Recipient` | Select DisplayName, RecipientType, EmailAddresses |
| `dsregcmd.exe /debug /leave` | Leave Azure AD when local admin doesn’t work |
| `Win + R msinfo32` | Open system information utility |
| `Change user /install` | Install an application via command |
| `change user /execute` | Execute an application on RSH server |
| `Chkdsk /f c` | Check disk for errors |
| `route print` | Print routing table |
| `Net Use (see list)` | View or map network drives |
| `net use G: /delete` | Remove mapped drive G: |
| `net use G: "\domain.com\Data\" /persistent:yes` | Map network drive to DFS share |
| `Remove-PSDrive -Name G -ErrorAction SilentlyContinue` | Remove mapped drive G |
| `New-PSDrive -Name G -PSProvider FileSystem -Root "\domain.local\data" -Persist` | Map network drive G via PowerShell |
| `Install-Module PSWindowsUpdate` | Install the Windows Update module for PowerShell |
| `Get-WindowsUpdates` | Get a list of available Windows updates |
| `Install-WindowsUpdates` | Install available Windows updates |
| `robocopy "C:\Users\username\Downloads" "C:\Users\username\dest" /MIR` | Sync files between directories |
| `tasklist /svc` | Display running services |
| `whoami` | Display the current user |
| `Robo copy` | Copy directories using RoboCopy |
| `CTRL SHIFT L (list on excel) Filter` | Excel command to list/filter |
| `javaws jviewer.jnlp` | Launch Java Web Start file |
| `printui /s /t2` | Open printer properties menu |
| `inetcpl.cpl` | Open Internet settings utility |
| `Net share` | Display network shares |
| `New-Object System.Net.Sockets.TcpClient("10.16.23.78", 135)` | Check open ports (e.g., port 135) |
| `Rename-Computer NAME` | Rename a computer |
| `ipconfig /all` | Display all IP configuration |
| `ipconfig /flushdns` | Flush DNS cache |
| `ipconfig /renew` | Renew IP address |
| `Tracert (IP/Host)` | Trace route to a specific IP or host |





###  Aruba Logging Config SMTP 


```powershell 

snmp-server vrf default
snmp-server trap-source interface vlan110 vrf default
snmp-server community CommunityName1
snmpv3 user Username1 auth sha auth-pass ciphertext thiswillbethecypherpassword priv aes priv-pass ciphertext thiswillbethecypherprivpassword 
snmp-server host 10.10.10.10 trap version v3 user Username1
snmpv3 context Viewname1  vrf default community CommunityName1
snmpv3 user Username1 context Viewname1

```


## Cisco logging Config SMTP

```powershell 

logging host 10.10.10.10
!	
logging host 10.10.10.11	
!	
ip access-list standard 10	
10 permit 10.10.10.10	
20 permit 10.10.10.11		
	
snmp-server view Username1 iso included	
snmp-server group Groupname1 v3 priv read Viewname1 access 10	
snmp-server user Username1 Groupname1 v3 auth sha NameAuth1 priv aes 128 PrivPass1	
snmp-server host 10.10.10.10 version 3 priv Username1	
snmp-server host 10.10.10.11 version 3 priv Username1

```




Generic Aruba Switch Template CoreSwitch


```powershell
!
!Version ArubaOS-CX LL.10
!export-password: default
hostname Hostname1
banner motd !
**Warning**
!
user admin group administrators password ciphertext password1
user srladmin group administrators password ciphertext password1
clock timezone us/mountain
profile aggregation-leaf
vrf KA
ntp server 10.10.10.99
ntp server 10.10.10.100
ntp server 10.10.10.101
ntp server 10.10.10.102
!
                                                      
ssh server vrf mgmt
vlan 1
vlan 2
    name VSX_TRANSIT
    vsx-sync
    description VSX_TRANSIT
vlan 18
    name vlan18area
    vsx-sync
vlan 110
    name vlan110linktoanotherswitch
    vsx-sync
vlan 83
    name SHAW
    vsx-sync
    description SHAW
spanning-tree
spanning-tree trap topology-change instance 0
interface mgmt
    no shutdown
    ip static 10.10.10.1/24
    default-gateway 10.10.10.1
    nameserver 10.10.10.200 10.10.10.201
qos trust dscp
interface lag 18 multi-chassis
    description LinkTo18
    no shutdown
    no routing
    vlan trunk native 1
    vlan trunk allowed 18,30,40,44,48,70,118,200               
    lacp mode active
    spanning-tree root-guard

interface lag 110 multi-chassis
    description Linkto-DH_VSX_AG
    no shutdown
    no routing
    vlan trunk native 1
    vlan trunk allowed all                                     
    lacp mode active

interface 1/1/1
    description Switch18
    no shutdown
    mtu 9100
    lag 18
interface 1/1/10
    description Free
interface 1/1/14
    description LinktoDH
    no shutdown
    lag 110
interface 1/1/15
    description ShawMPLS
    ip address 10.0.4.66/27
    ip ospf 1 area 0.0.0.0
    no ip ospf passive
    ip ospf cost 70
interface 1/1/16
    description VSX-stayalive
    no shutdown
    vrf attach KA
    ip address 169.254.0.0/31
interface 1/1/17
    description ISL-physical-link
    no shutdown
    mtu 9198
    lag 256
interface 1/1/18
    description ISL-physical-link
    no shutdown
    mtu 9198
    lag 256
interface loopback 0
    description Host01
    ip address 10.200.254.1/32(MGMT)
    ip ospf 1 area 0.0.0.0
interface vlan 2
    description VSXTransitVlan
    ip address 10.200.255.1/30
    ip ospf 1 area 0.0.0.0
    no ip ospf passive
    ip ospf cost 85
    ip ospf network point-to-point
    ip ospf authentication message-digest
    ip ospf message-digest-key 1 md5 ciphertext Password8128391=
interface vlan 18
    description Data_18th
    vsx-sync active-gateways
    ip mtu 9100
    ip address 10.18.18.2/24
    active-gateway ip mac 12:01:00:00:01:01
    active-gateway ip 10.18.18.1
    ip helper-address 10.18.18.5
    ip helper-address 10.18.18.5
    ip ospf 1 area 0.0.0.0
interface vlan 70
    description mgmt
    vsx-sync active-gateways
    ip mtu 9100
    ip address 10.10.70.2/24
    active-gateway ip mac 12:01:00:00:01:01
    active-gateway ip 10.10.70.1
    ip helper-address 10.10.10.5
    ip helper-address 10.10.10.6                       
    ip ospf 1 area 0.0.0.0
interface vlan 110
    description LinktoDatacenter_VSX_AG
    ip address 192.168.110.251/24
    ip ospf 1 area 0.0.0.0
    no ip ospf passive
    ip ospf cost 50
	
	
snmp-server vrf default
snmp-server trap-source interface vlan110 vrf default
snmp-server community CommunityName1
snmpv3 user Username1 auth sha auth-pass ciphertext thiswillbethecypherpassword priv aes priv-pass ciphertext thiswillbethecypherprivpassword 
snmp-server host 10.10.10.10 trap version v3 user Username1
snmpv3 context Viewname1  vrf default community CommunityName1
snmpv3 user Username1 context Viewname1


    system-mac 02:01:00:00:01:01
    inter-switch-link lag 256
    role primary
    keepalive peer 169.254.0.1 source 169.254.0.0 vrf KA
    vsx-sync aaa acl-log-timer bfd-global bgp copp-policy dhcp-relay dhcp-server dhcp-snooping dns icmp-tcp lldp loop-protect-global mac-lockout mclag-interfaces neighbor ospf qos-global route-map sflow-global snmp ssh stp-global time vsx-global
!
!
!
!
!
router ospf 1
    router-id 10.16.254.1                                      
    max-metric router-lsa on-startup
    passive-interface default
    graceful-restart restart-interval 300
    trap-enable
    area 0.0.0.0
  https-server vrf mgmt

```