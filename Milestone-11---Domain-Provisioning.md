## 11/18/2021

* Returned to previous milestone to complete prerequisite work

## 11/27/2021

* Deployed Windows Server Core as fs01 as a linked clone
* Started sysprep of Windows 10 Pro machines

## 12/16/2021

* Completed sysprep of Windows 10 Pro machines
* Assigned dhcp reservation via playbook to fs01
* Adjusted [windows-networking playbook](https://github.com/ethanallis/FA21-SYS-480-01/blob/main/allis-480-utils/ansible/windows-networking.yml) for fs01
* Tested windows-networking playbook functionality
* Deployed 2 Windows 10 Pro machines wks1 and wks2 as linked clones
* Created [domain-joiner playbook](https://github.com/ethanallis/FA21-SYS-480-01/blob/main/allis-480-utils/ansible/domain-joiner.yml) to join fs01 and wks1/2 to the blue11.local domain
* Tested domain-joiner playbook functionality by joining fs01, wks1, and wks2 to blue11.local
* Tested SSH and other domain features
* Created [windows-remote-access playbook](https://github.com/ethanallis/FA21-SYS-480-01/blob/main/allis-480-utils/ansible/windows-remote-access.yml) to enable remote desktop and enable the high performance power plan on wks1/2
* Tested windows-remote-access playbook by verifying RDP & power plan
* Created [windows-software playbook](https://github.com/ethanallis/FA21-SYS-480-01/blob/main/allis-480-utils/ansible/windows-software.yml) to install selected packages
* Verified package installation
* Completed documentation
* Completed testing