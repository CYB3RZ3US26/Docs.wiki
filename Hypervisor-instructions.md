# Proxmox
1. Download the VirtualBox / VMWare file
1. Upload it to your Proxmox server
   * Using SCP, SSH, etc. to your home directory (Recommended)
   * Via web interface
        1. Rename the file to OpenFLIXR_2.0_VMware_VirtualBox.iso
        3. Upload the file as you would any other ISO
1. Connect to Proxmox via SSH
1. Continue with one of the options below
## Automated setup
This will take care of all the steps in **Manual Setup** below, plus run through the [First Run](https://github.com/openflixr/Docs/wiki/Setup#first-run) and [Setup/Configure](https://github.com/openflixr/Docs/wiki/Setup#setupconfigure) steps found on the [last page](https://github.com/openflixr/Docs/wiki/Setup#setup-steps).

Note that while I have accounted for much in Proxmox (clusters, multiple network interfaces, etc.), due to the many different configurations options that are possible with Proxmox this may not work properly for you depending on your setup.
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/openflixr/OpenFLIXR2.FirstRun/master/run_openflixr_vm.sh)"
```
## Manual setup
1. If you uploaded the file as an ISO, run `mv /var/lib/vz/template/iso/OpenFLIXR_2.0_VMware_VirtualBox.iso OpenFLIXR_2.0_VMware_VirtualBox.ova`
1. Run `tar -xvf OpenFLIXR_2.0_VMware_VirtualBox.ova`
1. Run `qm importovf $(pvesh get /cluster/nextid) OpenFLIXR_2.0_VMware_VirtualBox.ovf local-lvm`
1. Consider changing the CPU and Memory settings via the web interface  
   I set mine to 1 socket, 6 cores with 6144MBs of memory.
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
1. Download the VirtualBox / VMWare file
1. Upload it to your host running VirtualBox
1. Continue with **Automated setup** below
## Automated setup
This will take care of importing the OVA, plus run through the [First Run](https://github.com/openflixr/Docs/wiki/Setup#first-run) and [Setup/Configure](https://github.com/openflixr/Docs/wiki/Setup#setupconfigure) steps found on the [last page](https://github.com/openflixr/Docs/wiki/Setup#setup-steps).
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/openflixr/OpenFLIXR2.FirstRun/master/run_openflixr_vm.sh)"
```

# Issues & Troubleshooting
If you run into any issues, please report them to MattyLightCU on the Discord (preferably via the OpenFLIXR support channel, but DMs are welcome too).