# Welcome to the awesome-nabaztag wiki!

Here you can found some How-to and tips...

## Restart nabd

`sudo systemctl restart nabd`

## Use ssh key to connect your Nabaztag

`cat ~/.ssh/id_rsa.pub | ssh pi@nabaztag.local 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'`

`ssh-copy-id -i ~/.ssh/id_rsa pi@nabaztag.local`

## [Debug](https://www.tagtagtag.fr/forum/showthread.php?tid=137&pid=1135#pid1135)

`journalctl -f`

## Determine system boot-up performance statistics

`systemd-analyze`

`systemd-analyze blame`

`systemd-analyze critical-chain`

## Improve boot

You could start with `initial_turbo=30` in `/boot/config.txt`

It runs the processor's at full speed for the first N seconds. It helps boot times - slightly.
