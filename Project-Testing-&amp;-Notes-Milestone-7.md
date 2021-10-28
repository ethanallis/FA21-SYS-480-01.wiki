Project testing was successfully achieved using means shown in the video linked below:

* Click [here](https://drive.google.com/file/d/1HeuGlNVRcXWn8Pqj1C2AXpJjLAbbyTMS/view?usp=sharing) to be taken to a video demonstration & code walk through hosted on google drive

## Reflections & Notes

This milestone went relatively smoothly, however completion of the project took slightly longer than anticipated. Because I am now pretty familiar with PowerCLI and am well practiced in PowerShell scripting, adding the additional functions to take care of the new deliverables was no problem. Grabbing the IP, as well as deploying a virtual switch and portgroup were of minimal issue. I ran into a minor hiccup with changing the network adapters relating to  PowerCLI not interpreting a string correctly, but it was quickly resolved. Unfortunately I had to also create a new base image with DHCP and SSH enabled for VYOS, and this took much of the extra time. Ansible was interesting, I had not used it in a very long time, and I surprisingly had no issues with it. The provided VYOS configuration file was of great help, and will serve to be a very useful asset in the future.

One additional note, I did have to remove the hardware IDs from the VYOS network adapters when I created a new base image. That can be achieved using the commands shown below:

```
delete interfaces ethernet [network adapter | eth0] hw-id
```

* The updated script and additional resources developed for this milestone can be found [here](https://github.com/ethanallis/FA21-SYS-480-01/tree/main/allis-480-utils)