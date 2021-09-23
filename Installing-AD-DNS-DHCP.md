On dc01

## Configuration

### ADDS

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

* Added A and PTR records to forward and reverse lookup zones

```
Add-DnsServerResourceRecordA -Name [client name | xubuntu-wan] -ZoneName [zone name | allis.local] -AllowUpdateAny -IPv4Address [network address | 10.0.17.100]
```