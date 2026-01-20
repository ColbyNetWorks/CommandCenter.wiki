Voice VLAN 16 Configuration Process (FortiGate, FortiSwitch, Windows DHCP, Avaya)
1. FortiGate Firewall – Create VLAN Interface >> Log in to the FortiGate.

Go to Network → Interfaces. Create a new interface:
Type: VLAN
Name: VLAN16
VLAN ID: 16

Interface: Physical interface (e.g. Interface4)
Assign IP settings: IP Address: 10.16.16.1/24

2. FortiGate Firewall – Configure DHCP on VLAN
On the VLAN16 interface, enable DHCP Server.

Configure DHCP range:
Start: 10.16.16.20
End: 10.16.16.60


Under Additional DHCP Options, add:
Option Code: 242
Type: String
Value:MCIPADD=10.16.16.5,MCPORT=1719,HTTPSRVR=10.16.16.5
3. Windows DHCP Server – Define Avaya Option 242
Open DHCP Manager on the Windows DHCP server.

Right-click IPv4 → Set Predefined Options.
Select Add and create:
Name: Avaya 242
Data Type: String
Code: 242
Description: Avaya Voice VLAN
Set the string value:

L2Q=1,L2QVLAN=16
4. Windows DHCP Server – Apply Option to Scope
Expand the correct DHCP Scope.
Right-click Scope Options → Configure Options.
Check Option 242 – Avaya.
Confirm and apply.



5. FortiSwitch – VLAN Assignment
Assign VLAN 16 as an allowed VLAN on required access ports.
Configure VoIP workstation ports:
Set Native VLAN to the data VLAN. - default VSW.Fortilink
Allow VLAN 16 (Voice VLAN) on the same ports (Allowed VLANS 16, eg port port 2)
(e.g. Ports 41–42). USED BY CIP devices 



6. Verification
Phones receive:

IP address from 10.16.16.0/24
DHCP Option 242 values
Phones register to Avaya server at 10.16.16.5
Data devices remain on native (data) VLAN