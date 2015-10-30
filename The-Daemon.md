SiteMaster requires a background daemon process to handle the queue of pages to scan. There are some rare cases where the daemon might stop running, which means you will have to start it again.

## Working with the daemon:
This guide assumes that you are using the provided vagrant box and are ssh'd into the box.

### See the the daemon is running
`sudo status sitemaster`

### Start the daemon
`sudo start sitemaster`

### Stop the daemon
`sudo stop sitemaster`

### Restart the daemon
`sudo restart sitemaster`

## Installing the daemon
Different distributions of linux require different daemon configuration files, but they should all be fairly similar in that they just need to:

1. Run scripts/daemon.php
2. Auto-restart if the script fails (the script will trigger restarts itself to help with performance)

See the [upstart config](https://github.com/UNLSiteMaster/site_master/blob/master/scripts/example-upstart.conf) as an example.