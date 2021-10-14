# Set up AirDC++ Web Client on UNRAID

1. Create `/mnt/user/appdata/airdcpp/` directory.
0. Go to the `Docker` tab.
0. Add `https://github.com/gangefors/unraid-docker-templates/tree/main/` to `Template repositories` and click SAVE.
0. Click `Add Container` and select the `airdcpp-webclient` template from the dropdown list.
0. Customize any value to your own liking.
   0. Please note that the container is running as `nobody:users` (UID=99, GID=100) when using the default configuration.
      If you want to change this you need to switch from `Basic View` to `Advanced View` in the top right corner.
   0. You can now change the "PUID" and "PGID" by updating the numbers in `Extra Parameters`.
0. Click `Apply` to save the settings and start the container.