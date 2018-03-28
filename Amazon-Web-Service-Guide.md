AMI ID ubuntu/images/hvm-ssd/ubuntu-xenial-16.04-amd64-server-20180306 (ami-4e79ed36)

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
echo "              Installing Services                  "
echo "---------------------------------------------------"
# sudo apt-get install --assume-yes mysql-server
echo "---------------------------------------------------"
echo "           Installing Dev Dependencies             "
echo "---------------------------------------------------"
sudo apt-get install --assume-yes git-core
sudo apt-get install --assume-yes default-jdk
sudo apt-get install --assume-yes ruby-full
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
# service mysql start
echo "---------------------------------------------------"
echo "                   Install Bundler                 "
echo "---------------------------------------------------"
gem install bundler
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

