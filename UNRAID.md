# Set up AirDC++ Web Client on UNRAID

1. Go to the Docker tab and click Add Container
0. Name: `airdcpp`
0. Repository: `gangefors/airdcpp-webclient`
0. Click `Add another Path, Port, Variable, Label or Device` for each item below
   1. Path

          Name: config
          Container Path: /.airdcpp
          Host Path: /mnt/user/appdata/airdcpp/
   0. Path

          Name: share
          Container Path: /Share
          Host Path: /mnt/user/<your_share>/
   0. Path

          Name: config
          Container Path: /Downloads
          Host Path: /mnt/user/<your_downloads>/
   0. Port

          Name: http
          Container Port: 5600
          Host Port: <any_available_port_eg_8080>
   0. Port

          Name: tcp
          Container Port: 21248
          Host Port: 21248
   0. Port

          Name: udp
          Container Port: 21248
          Host Port: 21248
          Connection Type: UDP
   0. Port

          Name: tls
          Container Port: 21249
          Host Port: 21249
