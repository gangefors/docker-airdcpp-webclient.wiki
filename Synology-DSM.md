# Set up AirDC++ Web Client on a Synology NAS

1. Open Docker application
0. Go to Image tab
0. Add > Add From URL: https://hub.docker.com/r/gangefors/airdcpp-webclient/
0. Choose the tag you want to use
0. Wait for the image download to complete
0. Select the image in the list and click Launch

## General Settings
1. Give the container a name.
0. Optional: Set resource limitations.
0. Click `Advanced Settings`

### Advanced Settings (Optional)
1. Check `Enable auto-restart`
0. Check `Create shortcut on desktop`, select `Web page`, add `:5601` to the end of the URL.
   This number is the same as the HTTPS port below, default 5601.
   Or change to `http://` and `:5600` to use HTTP.

### Volume
1. Add Download folder and set `Mount path` to `/Downloads`
0. Add Share folder and set `Mount path` to `/Share`

   1. Or you can add multiple share folders and set `Mount path` to `/Share/<folder name>` for each

### Network
1. No changes needed

### Port Settings
1. `Add` rows until there are five.
0. Use the following configuration

| Local Port | Container Port | Type |
|-|-|-|
|21248|21248|UDP|
|21248|21248|TCP|
|21249|21249|TCP|
|5600|5600|TCP|
|5601|5601|TCP|

> See [README.md](https://github.com/gangefors/docker-airdcpp-webclient/blob/master/README.md) for more information on the ports.

### Links
1. No changes needed

### Environment
1. `Add` two new variables
0. `PUID` = [`<your user id>`](https://mariushosting.com/synology-how-to-find-uid-userid-and-gid-groupid/)
0. `PGID` = `100` This is the users group.

## Click Apply and Next

## Summary
1. Double check all the settings
0. Click `Done` and let the container start.

# Updating to newer version

1. Open Docker application
0. Go to the Container tab
0. Stop the current airdcpp container
0. Follow the guide above but name the container differently than before
0. When you have validated that the new container works you can delete the old container.