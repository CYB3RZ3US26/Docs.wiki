# General
Work in Progress

# Log submitting
If there are any issues with the script that cause it to error while running, it will let you know and ask to submit the logs for you or direct you to this section.

If the automatic submission doesn't work, you will need to manually provide logs for troubleshooting.
To do this, run the following then send `/tmp/setup_logs.tar.gz` to MattyLightCU on Discord so that he can look into the issue.
```bash
tar -czvf /tmp/setup_logs.tar.gz /var/log/openflixr_setup.*
```

You can submit logs at any point by running
```bash
sudo setupopenflixr -l
```

# Issues
## I try to run the setup and get "command not found"
Run the following and it should work again
```bash
sudo chmod +x /usr/local/bin/setupopenflixr
sudo chmod +x /usr/bin/setupopenflixr
```