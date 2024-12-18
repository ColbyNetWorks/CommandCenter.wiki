Microsoft-Win32-Content-Prep-Tool-master

----

```powershell
# Set PowerShell Execution Policy - depending on your Powershell settings, this may be required when testing the script
Set-ExecutionPolicy Bypass -Scope Process -Force


# Install SAML VPN Profile #
if((Test-Path -LiteralPath "HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME") -ne $true) {  New-Item "HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME" -force -ea SilentlyContinue };
Set-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME' -Name 'Description' -Value 'EMPLOYEES ONLY' -Type String -Force -ea SilentlyContinue;
Set-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME' -Name 'Server' -Value 'url.com:10443' -Type String -Force -ea SilentlyContinue;
Set-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME' -Name 'ServerCert' -Value '1' -Type String -Force -ea SilentlyContinue;
Set-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME' -Name 'promptusername' -Value '0' -Type DWord -Force -ea SilentlyContinue;
Set-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME' -Name 'promptcertificate' -Value '0' -Type DWord -Force -ea SilentlyContinue;
Set-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME' -Name 'sso_enabled' -Value '1' -Type DWord -Force -ea SilentlyContinue;
Set-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME' -Name 'use_external_browser' -Value '0' -Type DWord -Force -ea SilentlyContinue;
Set-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN-NAME' -Name 'azure_auto_login' -Value '0' -Type DWord -Force -ea SilentlyContinue;
```