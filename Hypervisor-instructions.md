# Proxmox
***
NOT COMPLETE
***
1. Download the VirtualBox / VMWare file
1. Upload it to your Proxmox server
   * Using SCP, SSH, etc. to your home directory (Recommended)
   * Via web interface
        1. Rename the file to OpenFLIXR_2.0_VMware_VirtualBox.iso
        3. Upload the file
1. Connect to Proxmox via SSH
1. If you uploaded the file as an ISO, run `mv /var/lib/vz/template/iso/OpenFLIXR_2.0_VMware_VirtualBox.iso OpenFLIXR_2.0_VMware_VirtualBox.ova`
1. Run `tar -xvf OpenFLIXR_2.0_VMware_VirtualBox.ova`
1. Run `qm importovf $(($(pvesh get /cluster/resources --type vm --noborder | tail -1 | awk '{print $1}' | awk -F'/' '{print $2}')+1)) OpenFLIXR_2.0_VMware_VirtualBox.ovf local-lvm`
1. Consider changing the CPU and Memory settings via the web interface  
   I set mine to 1 socket, 6 cores with 6144MBs of memory.
1. In the web interface, click on OpenFLIXR
1. Select "Hardware"
1. Detach the Hard Disk and detach it
1. Click the unattached hard disk and edit it
1. Change "SCSI Controller" to "VirtIO SCSI" and save
1. Add a network interface
1. Select "Options"
1. Edit "Boot Order" to only have "Boot device 1" set to the disk, the rest should be "none"
1. Start via the web interface or by running `qm start $(qm list | grep "OpenFLIXR" | awk '{print $1}')`
1. Go to the console and you should see the OpenFLIXR banner with login prompt after a few minutes.
1. Return to the Setup Instructions and continue after "Power on your VM"