# Set up AirDC++ Web Client on UNRAID

0. Download the following files and put them in `/mnt/user/appdata/airdcpp/`.

       https://github.com/gangefors/docker-airdcpp-webclient/raw/master/.airdcpp/DCPlusPlus.xml
       https://github.com/gangefors/docker-airdcpp-webclient/raw/master/.airdcpp/WebServer.xml

0. Go to the Docker tab and click Add Container
0. Name: `airdcpp`
0. Repository: `gangefors/airdcpp-webclient`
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
          Host Port: 8080
   0. Port

          Container Port: 5601
          Host Port: 8081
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
   0. Variable

          Key: PUID
          Value: 1000
   0. Variable

          Key: GUID
          Value: 100
0. 