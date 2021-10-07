On fog01

## Installation

* Cloned FOG repo

```
git clone https://github.com/FOGProject/fogproject.git
```

* Change SELinux to permissive mode to allow FOG functionality

```
sudo setenforce 0
getenforce
```

* Run installfog.sh
  * Located in: ~/fogproject/bin/installfog.sh

* Proceed with fog installation, tailor fog to your specific use case
  * The configurations for this fog installation shown below

![FOGinstall01](https://user-images.githubusercontent.com/54921212/136298847-fa2ffdbe-c0a1-481c-b6a6-e4a8dd4a44d5.png)

* Allow key services through local firewall:
  * dhcpv6-client, ftp, https, mountd, mysql, nfs, proxy-dhcp, rpc-bind, ssh, tftp

```
sudo firewall-cmd --add-service=[service | ftp] --permanent
sudo firewall-cmd --list-all
```

* Allow fogproject group write permission to /images directory

```
sudo chgrp fogproject /images/
sudo chmod 775 /images/
```

* Finalize and complete FOG installation

## Configurations

* Changed FOG password
  * Located in: Dashboard > Users > List All Users > fog > Change Password

* Create DNS Scope Options relavant to options 066 & 067, seen below

![foginstall02](https://user-images.githubusercontent.com/54921212/136302367-069c6b73-518c-490d-9fc1-bee377560e7c.png)

* Create new image on FOG. Name and configure relevant settings
  * Located in: Dashboard > Images > Create New Image
  * For image type "Multiple Partition Image - Single Disk (Not Resizable) - (2)" works

* Capture host using the steps below
  * Force BIOS of selected VM on boot
  * Configure network boot
  * Select "Quick Registration and Inventory"
  * Power off VM before hard drive boot
 
* Capture image using the steps below
  * Navigate to: Host Management > List All Hosts
  * Select desired host and click orange "Capture" button
  * Choose relevant image
  * Update profile
  * Activate task in: Tasks > List All Hosts
  * Select desired host and click orange "Capture" button
  * Boot selected VM again
  * Capture will automatically take place

* Deploy VM using FOG
  * Create a VM, but without ISO media
  * Boot from network
  * Select "Deploy Image" from FOG menu
  * Select relevant image
  * FOG will automatically upload the image to your VM


  