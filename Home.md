# Welcome to the awesome-nabaztag wiki!

Here you can found some How-to and tips...

## Restart nabd

`sudo systemctl restart nabd`

## Use ssh key to connect your Nabaztag

`cat ~/.ssh/id_rsa.pub | ssh pi@nabaztag.local 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'`

`ssh-copy-id -i ~/.ssh/id_rsa pi@nabaztag.local`