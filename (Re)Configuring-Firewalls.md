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

SCREENSHOT

* Navigate to the ansible directory

* Make use of a preexisting VYOS playbook and create the file [anything.yml | vyos-blue.yml] in the directory and edit the file so it is similar to the screenshot below:

```
sudo nano vyos2.yaml
```

SCRENSHOT