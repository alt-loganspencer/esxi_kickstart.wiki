How to perform HTTP boot over ESXi

First set up your HTTP server. We're using apache for this demo.

networkBootProtocol = httpv4
networkBootUri = http://sonya.altitudeautomations.com/esx_iso_http_45/EFI/BOOT/BOOTX64.EFI

After the HTTP is setup, make sure to create the necessary folder structure. Unzip each ESXi version to its own folder.  You will have to edit 4 files for the settings to work properly. Please ensure you are folowing the steps in order.

1) EDIT: /efi/boot/boot.cfg
2) Remove all slashes - kernel through modules
EDIT: kernelopt line - add ks=
EDIT: prefix= - root folder of esxi installation
NOTE: module block case must match root folder file case

