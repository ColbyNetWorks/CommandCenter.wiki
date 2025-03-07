###  Aruba Logging Config SNMP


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