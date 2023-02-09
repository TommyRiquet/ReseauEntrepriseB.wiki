| VLAN | Nom | Mode |
| ------------- | ------------- | ------------- |
| VLAN101  | Management  | access |
| VLAN102  | IT  | access |
| VLAN102-7  | /  | trunk |
| VLAN103  | Admin  | access |
| VLAN104  | Direction  | access |
| VLAN105  | Invité  | access |
| VLAN106  | Web  | access |
| VLAN107  | Secrétariat  | access |


<details>
<summary>Config du Switch</summary>

```
SW01#sh run
Building configuration...

Current configuration : 2686 bytes
!
version 12.2
no service pad
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname SW01
!
boot-start-marker
boot-end-marker
!
!
no aaa new-model
switch 4 provision ws-c3750e-24td
system mtu routing 1500
ip subnet-zero
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
spanning-tree etherchannel guard misconfig
spanning-tree extend system-id
!
vlan internal allocation policy ascending
!
!
!
!
interface FastEthernet0
 no ip address
!
interface GigabitEthernet4/0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface GigabitEthernet4/0/2
!
interface GigabitEthernet4/0/3
 switchport access vlan 101
 switchport mode access
!
interface GigabitEthernet4/0/4
 switchport access vlan 101
 switchport mode access
!
interface GigabitEthernet4/0/5
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface GigabitEthernet4/0/6
 switchport access vlan 101
 switchport mode access
!
interface GigabitEthernet4/0/7
 switchport access vlan 102
 switchport mode access
!
interface GigabitEthernet4/0/8
 switchport access vlan 103
!
interface GigabitEthernet4/0/9
 switchport access vlan 104
!
interface GigabitEthernet4/0/10
 switchport access vlan 105
!
interface GigabitEthernet4/0/11
 switchport access vlan 106
!
interface GigabitEthernet4/0/12
 switchport access vlan 107
!
interface GigabitEthernet4/0/13
 switchport access vlan 201
 switchport mode access
!
interface GigabitEthernet4/0/14
 switchport access vlan 202
 switchport mode access
!
interface GigabitEthernet4/0/15
 switchport access vlan 203
 switchport mode access
!
interface GigabitEthernet4/0/16
 switchport access vlan 204
 switchport mode access
!
interface GigabitEthernet4/0/17
 switchport access vlan 205
 switchport mode access
!
interface GigabitEthernet4/0/18
 switchport access vlan 206
 switchport mode access
!
interface GigabitEthernet4/0/19
 switchport access vlan 207
 switchport mode access
!
interface GigabitEthernet4/0/20
!
interface GigabitEthernet4/0/21
 switchport mode access
!
interface GigabitEthernet4/0/22
 switchport mode access
!
interface GigabitEthernet4/0/23
 switchport mode access
!
interface GigabitEthernet4/0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface GigabitEthernet4/0/25
!
interface GigabitEthernet4/0/26
!
interface GigabitEthernet4/0/27
!
interface GigabitEthernet4/0/28
!
interface TenGigabitEthernet4/0/1
!
interface TenGigabitEthernet4/0/2
!
interface Vlan1
 no ip address
!
interface Vlan22
 no ip address
!
interface Vlan101
 no ip address
!
ip classless
ip http server
ip http secure-server
!
!
!
!
control-plane
!
!
line con 0
line vty 5 15
!
end
```
</details>