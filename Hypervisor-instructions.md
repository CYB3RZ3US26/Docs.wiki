# Proxmox

## Automated import and setup
Note that while I have accounted for much in Proxmox (clusters, multiple network interfaces, etc.), due to the many different configurations options that are possible with Proxmox this may not work properly for you depending on your setup.

***
**WARNING:** This is still very much a WIP. It is recommended to skip this and do the manual import for now unless you are helping with testing.
***
See the [run_openflixr_vm.sh script](https://github.com/openflixr/Docs/wiki/run_openflixr_vm.sh-script) page for information and how to run it.
## Manual import
1. Download the VirtualBox / VMWare file
1. Upload it to your Proxmox server
   * Using SCP, SSH, etc. to your home directory (Recommended)
   * Via web interface
        1. Rename the file to OpenFLIXR_2.0_VMware_VirtualBox.iso
        3. Upload the file as you would any other ISO
1. Connect to Proxmox via SSH
1. If you uploaded the file as an ISO, run `mv /var/lib/vz/template/iso/OpenFLIXR_2.0_VMware_VirtualBox.iso OpenFLIXR_2.0_VMware_VirtualBox.ova`
1. Run `tar -xvf OpenFLIXR_2.0_VMware_VirtualBox.ova`
1. Run `qm importovf $(pvesh get /cluster/nextid) OpenFLIXR_2.0_VMware_VirtualBox.ovf local-lvm`
1. Consider changing the CPU and Memory settings via the web interface, especially if you can give it more than what the default is.
1. In the web interface, click on OpenFLIXR
1. Select "Hardware"
1. Select the Hard Disk and detach it
1. Click the unattached hard disk and edit it
1. Change "SCSI Controller" to "VirtIO SCSI" and save
1. Add a network interface
1. Select "Options"
1. Edit "Boot Order" to only have "Boot device 1" set to the disk, the rest should be "none"
1. Start via the web interface or by running `qm start $(qm list | grep "OpenFLIXR" | awk '{print $1}')`
1. Go to the console and you should see the OpenFLIXR banner with login prompt after a few minutes.
1. Return to the Setup Instructions and continue after "Power on your VM"

# VirtualBox on Ubuntu 18.04 host
## Automated import and setup
***
**WARNING:** This is still very much a WIP. It is recommended to skip this and do the manual import for now unless you are helping with testing.
***
See the [run_openflixr_vm.sh script](https://github.com/openflixr/Docs/wiki/run_openflixr_vm.sh-script) page for information and how to run it.
## Manual import and setup
Return to the [setup instructions](https://github.com/openflixr/Docs/wiki/Setup#setup-steps) and follow those.

# Issues & Troubleshooting
If you run into any issues, please report them to MattyLightCU on the Discord (preferably via the OpenFLIXR support channel, but DMs are welcome too).