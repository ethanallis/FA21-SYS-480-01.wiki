On 480-fw11

## Static Routes

* Assign a static route that links to blue11-LAN/blue-fw11

```
configure
set protocols static route [subnet | 10.0.5.0/24] next-hop [address | 10.0.17.200]
commit
save
```

On blue-fw11

## DHCP

* Navigate to the [anything | inventories] directory

* Create the file [anything.yaml | vyos02.yaml] in the directory and edit the file so it is similar to the screenshot below:

```
sudo nano vyos2.yaml
```

![ansible vyos config 3](https://user-images.githubusercontent.com/54921212/140244895-459f29a6-27e9-4fcf-8b35-799bd69107d2.jpg)

* Navigate to the ansible directory

* Make use of a preexisting VYOS playbook and create the file [anything.yml | vyos-blue.yml] in the directory and edit the file so it is similar to the screenshot below:

```
sudo nano vyos2.yaml
```

![ansible vyos config 4](https://user-images.githubusercontent.com/54921212/140244905-d55c7177-c7ce-436f-b6e3-ee335a78aebd.jpg)

* To run the new ansible playbook issue the following command:

```
ansible-playbook -i inventories/vyos --ask-pass vyos-blue.yml
```