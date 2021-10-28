|    System   |   Network  |        IP       |       Notes      |
| ----------- | ---------- | --------------- | ---------------- |
|     IPMI    | CYBER.LOCAL| 192.168.3.36/24 | Physical Machine |
|     ESXi    | CYBER.LOCAL| 192.168.3.21/24 |    Hypervisor    |
|   480fw-11  | CYBER.LOCAL <br /> 480-WAN <br />  | 192.168.3.51/24 <br /> 10.0.17.2/24 <br /> | |
| xubuntu-wan |   480-WAN  | 10.0.17.100/24  |                  |
|     dc01    |   480-WAN  |  10.0.17.4/24   |    AD/DNS/DHCP   |
|    vcsa01   |   480-WAN  |  10.0.17.3/24   |      vCenter     |
|    fog01    |   480-WAN  |  10.0.17.5/24   |        FOG       |
|  blue-fw11  | W80-WAN <br /> blue11-LAN <br /> | 10.0.17.200/24 <br /> 10.0.5.2/24 <br /> | |