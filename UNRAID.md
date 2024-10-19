> If you have issues on unRAID, ask for help in the unRAID forum, I cant help you.
> https://forums.unraid.net/

# Set up AirDC++ Web Client on UNRAID

1. Create directory `/mnt/user/appdata/airdcpp/`.
0. Go to the `Docker` tab.
0. Click `Add Container` and select the `airdcpp` template from the dropdown list.
0. Customize any value to your own liking.
   1. Please note that the container is running as `nobody:users` (UID=99, GID=100) when using the default configuration.
      If you want to change this you need to switch from `Basic View` to `Advanced View` in the top right corner.
   0. You can now change the `--user <uid>:<gid>` option by updating the values in `Extra Parameters`.
0. Click `Apply` to save the settings and start the container.