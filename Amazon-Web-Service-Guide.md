[Amazon Lightsail](https://lightsail.aws.amazon.com)

Ubuntu-16_04-LTS, 512 MB RAM, 1 vCPU, 20 GB SSD, Ubuntu, Ohio, Zone A (us-east-2a)

```

#!/bin/bash

update_upgrade_ubuntu() {
  echo Updating and Upgrading Ubuntu...
  sudo dpkg --configure -a
  sudo apt-get update
  DEBIAN_FRONTEND=noninteractive sudo apt-get -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" upgrade
  sudo apt-get autoremove -y
  sudo apt-get autoclean -y
}

setup_debconf_utils() {
  echo Installing Debain configuration utilities...
  sudo apt-get install -y debconf-utils
}

setup_mysql() {
  # echo Stopping MySQL...
  # service mysql stop
  echo Installing MySQL...
  sudo apt-get -y install mysql-server
  # echo Securing installation...
  # mysql_secure_installation
  # echo Restarting MySQL...
  # service mysql restart
}

setup_firewall() {
  echo Enabling Ubuntu Firewall...
  ufw enable
  echo allow SSH Port 22
  ufw allow 22
  echo allow MySQL Port 3306
  ufw allow 3306
}

# echo Exporting noninteractive mode...
# export DEBIAN_FRONTEND="noninteractive"

update_upgrade_ubuntu
setup_debconf_utils
setup_mysql
# setup_firewall

```

