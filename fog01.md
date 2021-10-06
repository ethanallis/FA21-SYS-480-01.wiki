## Networking

* Configured through network manager

```
nmtui
```

 See [Current Working Inventory](https://github.com/ethanallis/FA21-SYS-480-01/wiki/Current-Working-Inventory) for additional network details

## General Configurations

* Configured hostname through network manager (see above)
* Changed user/password

```
sudo adduser [username | ethan]
sudo passwd [user | ethan] [password]
sudo gpasswd -a [user | ethan] wheel
```

* Partitioned & wrote secondary device hard drive
  * Select default values unless otherwise noted

```
fdisk -l
fdisk /dev/sdb
p
w
fdisk -l
mkfs.ext4 /dev/sdb1
```

* Mounted sdb1 to images directory by editing fstab file
  * Add the following line:

```
/dev/sdb1    /images ext4    defauls        0 0
```

* Finalized mounting with:

```
mount -a
```

* Installed git

```
sudo yum install git -y
```

## FOG

For configuration details on FOG see the [FOG](https://github.com/ethanallis/FA21-SYS-480-01/wiki/FOG) standalone documentation