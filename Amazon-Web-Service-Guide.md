Ubuntu-16_04-LTS, 512 MB RAM, 1 vCPU, 20 GB SSD, Ubuntu, Ohio, Zone A (us-east-2a)

```
#!/bin/bash
echo Updating and Upgrading Ubuntu...
sudo dpkg --configure -a
sudo -s -- <<EOF
apt-get update
DEBIAN_FRONTEND=noninteractive apt-get -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" upgrade
apt-get dist-upgrade -y
apt-get autoremove -y
apt-get autoclean -y
EOF
```

