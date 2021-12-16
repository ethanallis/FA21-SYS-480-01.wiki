|    System   |   Network  |        IP       |       Notes      |
| ----------- | ---------- | --------------- | ---------------- |
|     IPMI    | CYBER.LOCAL| 192.168.3.36/24 | Physical Machine |
|     ESXi    | CYBER.LOCAL| 192.168.3.21/24 |    Hypervisor    |
|   480-fw11  | CYBER.LOCAL <br /> 480-WAN <br />  | 192.168.3.51/24 <br /> 10.0.17.2/24 <br /> | |
| xubuntu-wan |   480-WAN  | 10.0.17.100/24  |                  |
|     dc01    |   480-WAN  |  10.0.17.4/24   |    AD/DNS/DHCP   |
|    vcsa01   |   480-WAN  |  10.0.17.3/24   |      vCenter     |
|    fog01    |   480-WAN  |  10.0.17.5/24   |        FOG       |
|  blue-fw11  | W80-WAN <br /> blue11-LAN <br /> | 10.0.17.200/24 <br /> 10.0.5.2/24 <br /> | |
|   dc-blue11  | blue11-LAN |   10.0.5.5/24   |    AD/DNS/DHCP   |
|     fs01    | blue11-LAN |   10.0.5.6/24   |    File Server   |
|   centos-1  | blue11-LAN |  10.0.5.10/24   | Complex Linux Service |
|   centos-2  | blue11-LAN |  10.0.5.11/24   | Complex Linux Service |
|   centos-3  | blue11-LAN |  10.0.5.12/24   | Complex Linux Service |
|   ubuntu-1  | blue11-LAN |  10.0.5.13/24   |                  |
|   ubuntu-2  | blue11-LAN |  10.0.5.14/24   |                  |
|     wks1    | blue11-LAN |  DHCP | | Currently: 10.0.5.89/24  |
|     wks1    | blue11-LAN |  DHCP | | Currently: 10.0.5.90/24  |
