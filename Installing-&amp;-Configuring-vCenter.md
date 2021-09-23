On xubuntu-wan

## Installation

* Upload VCSA iso file to datastore

* Mount VCSA iso file as a virtual media onto xubuntu-wan

* Navigate to the installer in file system or cli and run it
  * Located in: /media/[user | ethan]/VMware VCSA/vcsa-ui-installer/lin64

* Proceed through gui installation process
  * Accept default values unless otherwise noted

* On the deployment target screen enter the ESXi hostname, and user and password for it as well

* Set the hostname and root password

* Deploy on largest datastore and enable thin disk mode

* Configure relevant networking for VCSA
  * * See [Current Working Inventory](https://github.com/ethanallis/FA21-SYS-480-01/wiki/Current-Working-Inventory) for details on machines

* Finish and deploy VCSA onto ESXi instance

* Create new SSO domain name and user

* Complete installation

## Configuration

