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