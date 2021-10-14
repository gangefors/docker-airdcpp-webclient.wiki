# Set up AirDC++ Web Client on UNRAID

1. Create `/mnt/user/appdata/airdcpp/` directory.
0. Go to the `Docker` tab.
0. Click `Add Container` and then click on `BASIC VIEW` in the top right corner.
   Now it's time to configure the container.
0. Name: `airdcpp`
0. Repository: `gangefors/airdcpp-webclient`
0. Extra Parameters: `--user 99:100` or any other UID:GID you want to run the container as.
   If you don't see this Label you need to click `BASIC VIEW` in the top right corner.
0. Click `Add another Path, Port, Variable, Label or Device` for each subitem.
   Labels not listed below should use default value.
   1. Path

          Container Path: /.airdcpp
          Host Path: /mnt/user/appdata/airdcpp/
   0. Path

          Container Path: /Share
          Host Path: /mnt/user/<your_share>/
   0. Path

          Container Path: /Downloads
          Host Path: /mnt/user/<your_downloads>/
   0. Port

          Container Port: 5600
          Host Port: 5600
   0. Port

          Container Port: 5601
          Host Port: 5601
   0. Port

          Container Port: 21248
          Host Port: 21248
   0. Port

          Container Port: 21248
          Host Port: 21248
          Connection Type: UDP
   0. Port

          Container Port: 21249
          Host Port: 21249
0. Click `Apply` to save the settings and start the container.