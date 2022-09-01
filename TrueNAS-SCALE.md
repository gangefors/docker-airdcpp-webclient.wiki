# Set up AirDC++ Web Client on TrueNAS SCALE

1. Go to `Apps > Available Applications` and click `Launch Docker Image` in the top right corner.
2. Go through the wizard and input the following when prompted.

   2. `Container Images`

      **Image repository:** docker.io/gangefors/airdcpp-webclient

   4. `Container Environment Variables`

      - **PUID:** Numeric ID of the user that should own the files
      - **PGID:** Numeric ID of the group that should own the files

   6. `Port Forwarding`

      - 21248:21248/tcp (TCP_PORT)
      - 21248:21248/udp (UDP_PORT)
      - 21249:21249/tcp (TLS_PORT)
      - 5600:15600/tcp (HTTP)
      - 5601:15601/tcp (HTTPS, optional)

   7. `Storage`

      Configure Host Path Volumes as you see fit.

   9. `Scaling/Upgrade Policy`

      Kill existing pods before creating new ones

3. Finish the wizard and the application should launch.
