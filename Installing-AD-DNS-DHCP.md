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
wmic useraccount WHERE "Name='[username | ethan]'"setPasswordExpires=FALSE
```

### DNS

```
Install-windowsfeature -name DNS -IncludeManagementTools
```