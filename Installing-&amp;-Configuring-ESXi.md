On IPMI

## Configuration

* Navigate and login to IMPI web portal
  * Example: super-ipmi11.cyber.local/

* Navigate to CD-ROM Image interface to mount ESXi hypervisor
  * Located: Virtual Media > CD-ROM Image

* Enter relevant information relating to Share Host, Path to Image, was well as User and Password if desired.

* Click _Save_ and then _Mount_ in that order to successfully mount instillation media.

* Launch IKVM/HTML5 window to proceed with instillation
  * Located: Remote Control > IKVM/HTML5

* Upon seeing the second Supermicro screen, press f11 to initiate instillation

* Choose UEFI: ATEN Virtual CDROM YSOJ for boot device

* Accept and continue to instillation

* Format or choose instillation drive
  * Best practice to choose the fastest drive

* Install ESXi, overwrite VMFS datastore

* Select Language and then reboot to complete installation

* After reboot is complete and you have arrived on the ESXI cli screen, press f2 to customize system

* Configure networking to desired parameters and then navigate to the listed web address to access the ESXi web portal


On ESXi

## Configuration

* Login to ESXi web portal and navigate to Storage

* Delete and reformat existing datastores if needed
  * Creating folders for future VM ISOs is also a good idea

* Upload VM ISO's to datastore. This may take a while so start it early

* Navigate to Networking

* Create a new virtual switch and configure to desired parameters
  * Located: Networking > Virtual Switches > Add standard virtual switch

* Add and begin customizing VMs to complete ESXi installation

