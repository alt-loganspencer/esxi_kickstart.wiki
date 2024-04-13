## Currently supported versions
* vSphere ESXi 6.7 (and above)
* VCF 4.x (and above)
* Note: The bootloader for ESXi 8 appears to be broken.  To work around this, copy the BOOTX64.EFI from a 7.X version and place it in your ../EFI/BOOT/ directory for your ESXi install and overwrite the existing bootloader

## How do I use it?

* For the most basic situation, you must edit a Kickstart file for each host and place it within a new \KS\ folder on the root of the ESXi ISO. I recommend naming these files by the host which they are configured to represent. Due to to some unique case sensitivity issues, always use ALL CAPS for filenames (_HOSTNAME.CFG_). For more robust situations, it is possible to have a single, more intelligent process whereby hosts can name themselves or perform other programmatic logic as necessary.  For the sake of this wiki, I'll stick to the basics. For those of you interested in some more 'fun' stuff, please peruse the samples in the repo or feel free to reach out to me directly.
* Once you have edited the file, placed it in the \KS\ folder, saved your new ISO... you may either mount it as a CDROM via IPMI or image a USB drive for physical mounting. You may add as many KS config files to an ISO as you'd like, within the bounds of storage of course (which is a shit-ton of files, to be fair).
* Once the image is mounted, power on the server to boot from the chosen medium.  Once the ESXi Installer page loads (yellow + black color scheme), push SHIFT+O. NOTE: You will only have 8 seconds to do so.
* This will open the advanced boot command.  At this point, you will see "cdromBoot runweasel" on the bottom line.
* APPEND " ks=cdrom:/KS/HOSTNAME.CFG" OR " ks=usb:/KS/HOSTNAME.CFG" (depending on your chosen media) NOTE: For some hardware types, ks=file:/KS/HOSTNAME.CFG will need to be used as it will just used whatever file system is mounted to ignited.
* Press ENTER

[Official Documentation on Kickstart file options](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.esxi.upgrade.doc/GUID-61A14EBB-5CF3-43EE-87EF-DB8EC6D83698.html)

## Advanced Usage

* It is possible to use a modified ISOLINUX.CFG file (found in the root of the ISO) to provide a boot menu which allows selection of a kickstart file without manually typing in the ks= path.  I've provided an example in the 'kickstart' folder of the repo.  Note: the ISOLINUX.CFG file is only used for BIOS booting, not EFI.
* It is possible to hard code the ks file into the BOOT.CFG of the ISO to be completely touchless.
* It is possible to use HTTP or PXE boot to install over network.
* It is possible to boot more than one type/image of host with the same bootloader.  See official documentation around MBOOT.EFI.
* For more details, please review the following doc: [Installing or Upgrading Hosts by Using a Script](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.esxi.upgrade.doc/GUID-870A07BC-F8B4-47AF-9476-D542BA53F1F5.html)

## Nested ESXi

* See NESTBUILD.CFG file in the repo.
* Nested Kickstart is designed to work in an ISO file mounted by the CD-ROM drive.
* Nested Kickstart is currently configured to work on a BIOS booted VM. If UEFI is desired, see the Physical Host section.
* Nested ESXi hosts require the following setting to be configured on the physical hosts: _esxcli system settings advanced set -o /VSAN/FakeSCSIReservations -i 1_
* The following command must be run for each disk on the nested VM's to allow them to be 'seen' as physical SSDC: _esxcli storage nmp satp rule add -s VMW_SATP_LOCAL -d mpx.vmhba1:C0:T2:L0 -o enable_ssd_


## Physical Host
* See PHYSICALHOST.CFG file in the repo.
* Pre/Post script blocks will not run if UEFI SecureBoot is enabled on the host. Disable before booting to install.