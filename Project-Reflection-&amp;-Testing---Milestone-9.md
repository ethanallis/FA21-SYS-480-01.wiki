Project testing was successfully achieved using means shown in the video linked below:

* Click [here](https://drive.google.com/file/d/1gXn447JJNXlPxPyPoiT3xbQYbDlaTC5Z/view?usp=sharing) to be taken to a video demonstration & code walk through hosted on google drive

## Reflections & Notes

The project this week was nothing short of incredibly hard for me to accomplish. I have hit constant roadblocks and hours of troubleshooting are of no avail. Since I am working on completing a redundancy lab for Sec-440 currently, I thought focusing my efforts on something in that realm would not only prove useful, but also fun. Unfortunately many things went wrong. My intention was to create an Ansible playbook that allowed me to deploy an instance of MySQL/MariaDB onto as many servers as I had listed. The playbook would then configure these independent MySQL servers into a Galera cluster.

At the very end of my time working on this project in a surprising turn of events, my playbook started working. At my very wits end my tremendous amounts of troubleshooting paid off, and something I changed led to a full deployment of a Galera cluster with Ansible. Testing would prove that it has all the functionality of a normally configured system.

* The relevant playbooks and additional resources developed for this milestone can be found [here](https://github.com/ethanallis/FA21-SYS-480-01/tree/main/allis-480-utils/ansible)