# Information
This main purpose of this script is for testing but it can also be used to automate the first setup of the OpenFLIXR VM on supported hypervisors. This will take care of importing the OVA, plus run through the [First Run](https://github.com/openflixr/Docs/wiki/Setup#first-run) and [Setup/Configure](https://github.com/openflixr/Docs/wiki/Setup#setupconfigure) steps found on the [Getting Setup](https://github.com/openflixr/Docs/wiki/Setup#setup-steps) page.

Currently supported hypervisors are:
* [Proxmox](https://github.com/openflixr/Docs/wiki/Hypervisor-instructions#proxmox)
* [VirtualBox on Ubuntu 18.04 host](https://github.com/openflixr/Docs/wiki/Hypervisor-instructions#virtualbox-on-ubuntu-1804-host)

What this script does:
* Looks for a supported OVA file in the home directory or in `OpenFLIXR/`
  * If the OVA file is in the home directory, it will move it to `OpenFLIXR/`
  * If the OVA file doesn't exist, it will attempt to download it for you!
* Detects if you are running a supported hypervisor
* Checks for an existing VM
  * If one is found, it will use it for following processes
    * If you opted to "refresh your VM" using `-r` it will stop and destroy your VM and re-import
  * If one isn't found, it will create a new VM for you
* Start the VM
* Get the IP address of the VM
  * If the script can't get the IP for your VM for some reason, you can run it with `-i <IP.Address>` or `--ip <IP.Address>` to provide it with the IP manually
* Run through configuring the VM using the [FirstRun process](https://github.com/openflixr/Docs/wiki/Setup#first-run)
  * If this process already ran, either partially or completely, it handles picking up where it left off.
    **NOTE**: Once the configuration process starts, it is not safe to abort it until you see "Waiting on status changes..." for the first time.
* If you provided `-t` to run tests, it will run through some checks.
  It currently only checks if various applications are running.
* Will tell you how long it for:
  * OpenFLIXR to be ready
  * How long it took for everything and tests to run, if you provided `-t`

What this script doesn't do:
* Give you constant indication that it is running   
   This was built as a test script but it is being released to hopefully make it easier for people to spin up the VM on supported platforms. 
   From the time that you see `Running 'run_me.sh' from master...` output will be infrequent but it is still running, especially when you see `Waiting on status changes...`   
   The full process can take 2+ hours, **so just be patient**
* Run the `setupopenflixr` script for configuring

# How to run
Run this on a supported platform using:
```bash
wget https://raw.githubusercontent.com/openflixr/OpenFLIXR2.FirstRun/master/run_openflixr_vm.sh -O run_openflixr_vm.sh
bash run_openflixr_vm.sh
```
Once completed, return to [Setup/Configure](https://github.com/openflixr/Docs/wiki/Setup#setupconfigure) and continue from there.

To see usage information, run:
```bash
bash run_openflixr_vm.sh -h
```