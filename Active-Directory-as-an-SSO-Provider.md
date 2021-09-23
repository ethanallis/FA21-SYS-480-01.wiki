On vSphere

## Configuration

* Navigate to SSO configuration
  * Menu > Administration > Single Sign On > Configuration

* Join AD Domain, enter credentials, restart vCenter machine
  * Can be reached at [vCenter web address]:5480

* Add new Identity Source, should be pre populated with domain info, set as default

* Navigate to Users and Groups
  * Single Sign On > Users and Groups

* Within groups, select vSphere Administrator role and add member
  * Select AD Domain
  * Add Domain Admins and Enterprise Admins groups

* Configuration complete, login using domain user now possible



