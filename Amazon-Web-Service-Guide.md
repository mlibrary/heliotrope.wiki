[Amazon Lightsail](https://lightsail.aws.amazon.com)

Ubuntu-16_04-LTS, 512 MB RAM, 1 vCPU, 20 GB SSD, Ubuntu, Ohio, Zone A (us-east-2a)

```
#!/bin/bash

echo "---------------------------------------------------"
echo "                   Start as Root                   "
echo "---------------------------------------------------"
echo "---------------------------------------------------"
echo "                     Updating                      "
echo "---------------------------------------------------"
sudo apt-get update
echo "---------------------------------------------------"
echo "                     Upgrading                     "
echo "---------------------------------------------------"
sudo DEBIAN_FRONTEND=noninteractive apt-get --assume-yes --option Dpkg::Options::="--force-confdef" --option Dpkg::Options::="--force-confold" upgrade
echo "---------------------------------------------------"
echo "           Installing Dev Dependencies             "
echo "---------------------------------------------------"
sudo apt-get install --assume-yes mysql-server
sudo apt-get install --assume-yes git-core
sudo apt-get install --assume-yes ruby-bundler
echo "---------------------------------------------------"
echo "                    Done as Root                   "
echo "---------------------------------------------------"
echo "---------------------------------------------------"
echo "                   Start as Ubuntu                 "
echo "---------------------------------------------------"
echo "---------------------------------------------------"
echo "                   Start Services                  "
echo "---------------------------------------------------"
# mysql_secure_installation
service mysql start
echo "---------------------------------------------------"
echo "                   Clone Heliotrope                "
echo "---------------------------------------------------"
git clone https://github.com/mlibrary/heliotrope.git
echo "---------------------------------------------------"
echo "                   Setup Heliotrope                "
echo "---------------------------------------------------"
cd heliotrope
bundle install
./bin/bundle exec ./bin/setup
echo "---------------------------------------------------"
echo "                    Done as Ubuntu                 "
echo "---------------------------------------------------"

```

