# Getting set up
## Requirements
   Default specs are 2vCPU, 3GB RAM and a 100GB disk. You can add more vCPU’s and RAM to your liking.
   For detailed hardware specs, [have a look here](http://www.openflixr.com/forum/discussion/81/hardware-specs-for-openflixr).
## Setup steps

***
**VERY VERY IMPORTANT:**
Prior instructions for the first-time setup did not provide a consistent upgrade process.
The following steps are updated for a version of the scripts and first-time install that are in testing; doing these steps before they are live **WILL** result in failure. If you want to test the new steps, please join the [OpenFLIXR Discord Server](https://discord.gg/PcCErTQ) and view this message: [https://discordapp.com/channels/505749119802015756/505749120271646734/613524454659850242](https://discordapp.com/channels/505749119802015756/505749120271646734/613524454659850242)

It is expected that the new version of the scripts and first-time install will be made live some time on August 23, 2019.
***

**NOTE**: Read all of these steps and any associated information before starting...
1. Install [VirtualBox](https://www.virtualbox.org/) or use your own favorite hypervisor
1. Download OpenFLIXR VM image/disk
   * For [VirtualBox / VMWare](https://drive.google.com/open?id=1Ooac-HFcSID4vSSy5Mmtu1c5dSsnlXtQ)
   * For [Parallels Desktop](https://drive.google.com/open?id=1JV6vA0wuVoOzjinEpwbnJW3yPpKXnGoh)
   * For [KVM / unRAID](https://drive.google.com/open?id=1_g-PWanfQEXGDZanVoG0X8TcfgF3axOS)
   * For [Hyper-V](https://drive.google.com/open?id=1vtwGEDE2jZa-gptlEGLzFbQMDevyJyOb)
1. Import it into your hypervisor
1. Power on your VM
1. In your terminal, whether through your VM console or SSH, run the following: 
   ```bash
   bash -c "$(curl -fsSL https://raw.githubusercontent.com/openflixr/OpenFLIXR2.FirstRun/master/run_me.sh)"
   ```  
   This will:
   * Make sure the  system has been running for 10 minutes
   * List the count of any running processes during the initial startup process and wait for the counts to all hit 0
   * Do some fixes
   * Do some basic DNS checking
   * Prepare for upgrade
   * Run the Upgrade
   * Do final fixes and clean-ups

   **IMPORTANT NOTES**
   1. Only certain parts of the script can be safely exited out of while running. These are the Uptime wait and Process check wait. If the script gets interrupted during anything else, you will need to start over.
   1. You may see some warnings or errors on-screen or in logs. In most cases these are handled gracefully and needed for the script to detect what it needs to fix. Unless the script stops with an ERROR or FATAL message, it should be fine.
   1. DO NOT get impatient. At times it will look like nothing is happening, especially when the upgrade process begins, but it is working. **Just wait.** In my testing this process from start to finish takes about 1 - 1.5 hours, but your time may differ depending on your system specs. **Just wait.** Go watch a movie, play a game, spend time with your family, whatever you need to do to keep yourself from being impatient.
   1. Your system will reboot automatically once the upgrade process is complete. Log in again and it should run the precheck script again automatically for you to do some final checks.
   1. Once completed, you will see a banner that says "OpenFLIXR should now be ready for use!!". Only then should you continue to the next step.
1. Go to http://x.x.x.x/setup where you should see the web-based terminal   
   **NOTE**: If you don't see the web-based terminal, **DO NOT** continue. Your system is not ready.
1. Start the setup by running `sudo setupopenflixr`
   * This script will walk you through steps to get you mostly up-and-running.
   *  ![GitHub last commit (branch)](https://img.shields.io/github/last-commit/openflixr/OpenFLIXR2.SetupScript/master.svg)  
      If you completed the "Update OpenFLIXIR" step before the above latest commit your setup may be out of date. If it doesn't prompt you to update, run `sudo setupopenflixr -u`
1. Once completed, come back here and complete the items in [Post-setup steps](https://github.com/openflixr/Docs/wiki/Setup#post-setup-steps) below.

## Post-setup steps
Once you have completed the setup, you will need to do the following:
* [Mount your media folders](https://github.com/openflixr/Docs/wiki/Media-Folders#mounting-folders)
* [Configure applications](https://github.com/openflixr/Docs/wiki/Applications#configuration)
  * **IMPORTANT NOTE:** Many applications have the option to turn on SSL. **DO NOT** enable SSL in any application unless you know what you are doing. Enabling SSL in an application can cause it to become inaccessible.
  * [Plex](https://github.com/openflixr/Docs/wiki/Applications#plex)

# Issues & Troubleshooting
### I try to run the setup and get "command not found"
Run the following and it should work again
```bash
sudo chmod +x /usr/local/bin/setupopenflixr
sudo chmod +x /usr/bin/setupopenflixr
```
If you have already completed the first setup, then do the following:
1. Run the setup
2. Select "Configuration"
3. Select "Various Fixes"
This will add commands to the post-update script to make sure it doesn't happen again.

### Setup fails when it tries to configure Let's Encrypt
This could be for a couple of reasons.  
Make sure that
* `{YOUR_DOMAIN}` and `www.{YOUR_DOMAIN}` are both A records pointing to your Public IP address
* Ports 80 and 443 are forwarded to OpenFLIXR

Once you have made sure that is done, do the following (this assumes you have completed the first setup):
1. Run the setup
2. Select "Configuration"
3. Select "Configure Access"  
If that fails for any reason, the setup will collect logs to help troubleshoot fixing the issue.

### I run the setup and get `jq: command not found`
jq didn't get installed like it was supposed to. To fix this run
```bash
sudo setupopenflixr -i
```
If that fails for some reason
1. Report it
1. Then run  
   ```bash
   sudo apt-get -y update
   apt-get -y install jq
   ```
Once jq is installed, run the setup again.

### I get "Unsupported Ubuntu Version."... when I run `sudo setupopenflixr`
If you are getting "Unsupported Ubuntu Version. This setup can only be run for OpenFLIXR running Ubuntu 18.04" when you run `sudo setupopenflixr`, make sure that you have followed the instructions above. If you have, then do the following:
1. Run  
   ```bash
   sudo bash /opt/update/updates/openflixr/updateto29manual.sh
   ```
1. Once that completes, run the setup again.

### Log submitting
If there are any issues with the script that cause it to error while running, it will let you know and ask to submit the logs for you or direct you to this section.

You can submit logs at any point by running
```bash
sudo setupopenflixr -l
```
*NOTE*: Logs can only be submitted once per version.

If the automatic submission doesn't work, you will need to manually provide logs for troubleshooting.
To do this, run the following then send `/tmp/setup_logs.tar.gz` to MattyLightCU on Discord so that he can look into the issue.
```bash
tar -czvf /tmp/setup_logs.tar.gz /var/log/openflixr_setup.*
```
