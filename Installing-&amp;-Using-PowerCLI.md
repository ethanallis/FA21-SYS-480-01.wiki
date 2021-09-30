On xubuntu-wan

## Installation

* Install the latest version of PowerShell

```
sudo snap install powershell --classic
```

* Enter PowerShell in the command line and install the PowerCLI module

```
pwsh
Install-Module VMware.PowerCLI -Scope CurrentUser
```

* To confirm that PowerCLI is installed run the following command:

```
Get-Module WMware.PowerCLI -ListAvailable 
```

* If your vCenter certificate is invalid/not configured fun the following command:

```
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
```

## Configuration & Use

* To connect to a vCenter instance use the following command

```
Connect-VIServer -Server [server FQDN | vcsa01.allis.local]
```

* Useful basic commands:

```
Get-VM
Get-VMHost
Get-Datastore
Get-NetworkAdapter
```

* Created linked clone deployment script

```
$base_vm = GET-VM -Name centos7-BASE
$snapshot = Get-Snapshot -VM $base_vm -Name "base"
$vmhost = Get-VMHost -Name super11.cyber.local
$dstore = Get-Datastore datastore2-super11
$newvm = New-VM -Name "fog01" -VM $base_vm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore
$newvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN -Confirm:$false
$newvm | Start-VM
```

* Save script in a .ps1 document, us ./[scirpt name] to use
