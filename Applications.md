| Application | URL | Config location |
| ------ | ------ | ------ |
| AutoSub | /autosub | TBC |
| ComicReader | /plex | TBC |
| Couchpotatoo | /couchpotato | /opt/CouchPotato/ |
| Grav | / | TBC |
| Home-Assistant | /hass | TBC |
| Headphones | /headphones | /opt/headphones/ |
| HTPC Manager| /htpc | /opt/HTPCManager/userdata/ |
| Jackett | /jackett | /root/.config/Jackett/ |
| LazyLibrarian | /librarian | /opt/LazyLibrarian/ |
| Netdata | /netdata | TBC |
| Lidarr | /lidarr | /home/openflixr/.config/Lidarr/ |
| Monit | /monit | TBC |
| Moped | / moped | TBC |
| Mopidy | / mopidy | /root/.config/mopidy-mopify/ |
| Mopify | / mopify | /root/.config/mopidy-mopify/ |
| Mylar | /mylar | /opt/Mylar/ |
| NZBget | /nzbget | TBC |
| NXBHydra2 | /nzbhydra | /opt/nzbhydra2/data/ |
| Ombi | /request | TBC |
| OpenFLIXR Landing Page | /openflixr | TBC |
| OpenFLIXR Wizard | /setup | /openflixr | /usr/share/nginx/html/setup/|
| Pi-hole | /pihole | /etc/pihole/ |
| Plex Media Server | /plex | /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/ |
| PlexRequestChannel | /plex | TBC |
| Portainer | /portainer | TBC |
| qBittorrent | /torrent | /root/.config/qBittorrent |
| Radarr | /radarr | /root/.config/Radarr/ |
| Rtail | /log | TBC |
| SABnzbd | /sabnzbd | /home/openflixr/.sabnzbd/ |
| SickChill | /sickrage | /opt/sickrage/ |
| Sonarr | /sonarr | /root/.config/NzbDrone/ |
| Spotweb | /spotweb | TBC |
| Sub-Zero | /plex | TBC |
| Syncthing | /syncthing | TBC |
| Tautulli | /plexpy | /opt/plexpy/ |
| Ubooquity | /comics | TBC |
| Webmin | /webmin | TBC |
| phpMyAdmin | /phpmyadmin | TBC |
| WebTools | :33400 | TBC |

# Configuration
While most of the configuration is handled by the setup script, there are still some things that need to be done manually. Any applications that have specific manual configurations that need to be done will be listed here.
## Plex
To claim and configure Plex, go to http://x.x.x.x:32400/web/ and Plex will guide you through the rest!

## Jackett
Jackett is a proxy for torrent searching. Configure your torrent sites there, then add the Torznab feed Jackett provides for each to Hydra.  
To access Jackett, go to http://x.x.x.x/jackett

## Hydra
While you can configure your indexers through each individual application, it is recommended that you use Hydra for a few reasons:
1) It makes the management of your indexers be all in one place!
2) It gives stats!
3) All the applications should already be looking at Hydra for searching indexers. (If you find anything that is not or is incorrect, please let us know.

To access Hydra, go to http://x.x.x.x/nzbhydra/  
You can then configure your NZB Indexers and Torrent sites configured in Jackett.

# Issues & Troubleshooting
TBC