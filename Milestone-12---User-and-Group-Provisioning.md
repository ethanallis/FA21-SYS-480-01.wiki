## 12/16/21

* Created 5 groups base on elements in [groups.txt](https://github.com/ethanallis/FA21-SYS-480-01/blob/main/allis-480-utils/ansible/files/windows/groups.txt)

* Created unique users in a CSV file (not uploaded), and associated them with groups

* Updated [windows inventory file](https://github.com/ethanallis/FA21-SYS-480-01/blob/main/allis-480-utils/ansible/inventories/windows.yaml) to contain additional useful variables 

* Created [domain-groups-and-users playbook](https://github.com/ethanallis/FA21-SYS-480-01/blob/main/allis-480-utils/ansible/domain-groups-and-users.yml) to create groups, create users, and assign those users to groups.

* Tested playbook functionality using `Get-ADComputer...` commands

* Created [file-shares playbook](https://github.com/ethanallis/FA21-SYS-480-01/blob/main/allis-480-utils/ansible/file-shares.yml) to create smb shares and assign them to only specific user groups

* Tested playbook functionality by logging in as a generated user and testing access to respective group share

* Completed testing

* Completed documentation