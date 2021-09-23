On dc01

## Configuration

### ADDS & DNS

* All configurations were done using powershell commands shown below

* Installed AD Domain Services with management tools

```
Install-windowsfeature -name AD-Domain-Services -IncludeManagementTools
Get-Command -Module ADDSDeployment
```

* Installed forest and named domain

```
Install-ADDSForest
```

Added new domain basic, administrator and enterprise administrator users

```
$password= ConvertTo-SecureString –AsPlainText -Force -String [password]
New-ADUser -Name "[username | ethan]" -Enabled $true -AccountPassword $password
Add-ADGroupMember -Identity "[user group | Domain Users]" -Member [username | ethan]
```

* DNS and its management tools is installed at the same time as ADDS

* Created reverse lookup zone
  * Forward lookup zone was created during installation

```
Add-DnsServerPrimaryZone -NetworkID "[Network ID/Subnet | 10.0.17.0/24" -ReplicationScope "Forest"
```

* Added A and PTR records to forward and reverse lookup zones

```
Add-DnsServerResourceRecordA -Name [client name | xubuntu-wan] -ZoneName [zone name | allis.local] -AllowUpdateAny -IPv4Address [network address | 10.0.17.100]
Add-DnsServerResourceRecordPtr -Name "[client ip last octet | 3]" -ZoneName "[zone name | 17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "[client host name + domain name | vcsa01.allis.local]"
```

## DHCP

* Installed DHCP with management tools

```
Install-windowsfeature DHCP -IncludeManagementTools
```

* Added netsh security group and restarted server

```
netsh dhcp add securitygroups
Restart-service dhcpserver
```

* Configured DHCP scope

```
Add-DHCPServerv4Scope -Name "[scope name | WAN-Scope]" -StartRange [IP start range | 10.0.17.101] -EndRange [IP end range | 10.0.17.150 -SubnetMask [subnet | 255.255.255.0] -State Active
```

* Set DHCP lease to 30 days

```
Set -DHCPServerv4Scope -ScopeID [network | 10.0.17.0] -LeaseDuration [time | 30.00:00:00]
```


* Authorized DHCP server

```
Set-DHCPServerv4OptionValue -ScopeID [network | 10.0.17.0] -DnsDomain [domain name | allis.local] -DnsServer [dns server address | 10.0.17.4] -Router [default gateway | 10.0.17.2]
```

* Added server to domain controller and restarted server

```
Add-DhcpServerInDC -DnsName [domain name | allis.local] -IpAddress [dns server address | 10.0.17.4]
Restart-service dhcpserver
```