On xubuntu-wan

## Installation

* Make an ansible directory

```
mkdir ansible
```

* Navigate to the ansbile directory and install Ansible

```
sudo apt install ansible sshpass python3-paramiko
```

## Configuration

* Create the file ansible.cfg in the new directory and add the following to it:

```
sudo nano ansible.cfg
```
```
[defaults]
host_key_checking=false
```

* Make an [any host name | inventories] directory

```
mkdir [any host name | inventories]
```

* Navigate to the [any host name | inventories] directory

* Create the file [anything.text | vyos01.txt] in the new directory and edit the file so it is similar to the screenshot below:

```
sudo nano vyos1.txt
```
![ansible vyos config](https://user-images.githubusercontent.com/54921212/139188804-83ba7f21-2c6f-4e9c-9e39-5be9e29a180f.jpg)

* Ping [your chosen device | blue-fw11] with the following command:

```
sudo ansible vyos -m ping -i inventories/vyos01.txt --user vyos --ask-pass
```

## Deploying VYOS

* Create the file [anything.yml | vyos-config.yml] in the ansbile directory and edit the file so it is similar to the screenshot below:

```
sudo nano vyos-config.yml
```





