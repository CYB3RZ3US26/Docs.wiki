# General
You can customize the update process by using custom scripts that run at the end of the update. 

To use this, you will need to complete the `setupopenflixr` once as it will create the files and directories referenced below to be used.

Any user scripts you want to run should be executable shell scripts (.sh) located in `~/.openflixr/userscripts/`. These scripts run in the lexical sort order (according to the C/POSIX locale character collation rules) of their names.

By default, you will see one in there called `20_nginx.sh` (see below for more information about this file). Add any other scripts you want to run in this directory and they will run at the end of the updater. They can be named anything you want so long as they end with `.sh` and are executable.

Note that `~/.openflixr/userscripts.sh` or `~/.openflixr/userscripts/nginx.sh` will NOT be overwritten any time `setupopenflixr` is run and any changes made to them will be kept. If at any point either of these files get messed up from changes you made, you can delete the file and run the `setupopenflixr -f updater` to recreate the original file.

# Nginx
A good example of this is if you want to add additional applications and access them through the reverse proxy. You can do this by adding a `.block` file to the directory `~/.openflixr/userscripts/.nginx/`. The `nginx.sh` will find these block files and then have them added to the openflixr reverse proxy.

## Example block
This file would be located at `~/.openflixr/userscripts/.nginx/airsonic.block`

**Note the extra blank line at the end.**
```shell
location /airsonic {
    proxy_pass http://127.0.0.1:4040/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
   
```

# Running manually
If at any point you want to run these manually without running the updater, you can run either of the following commands depending on your needs:
- Run only the local custom scripts 
```bash
sudo bash ~/.openflixr/userscripts.sh
```
- Run the updater's userscript file, which will also run the above
```bash
sudo bash /opt/openflixr/userscript.sh
```