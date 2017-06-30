```
167:~ gkostin$ brew upgrade mysql
==> Upgrading 1 outdated package, with result:
mysql 5.7.18_1
==> Upgrading mysql
==> Downloading https://homebrew.bintray.com/bottles/mysql-5.7.18_1.el_capitan.b
######################################################################## 100.0%
==> Pouring mysql-5.7.18_1.el_capitan.bottle.tar.gz
==> Using the sandbox
==> Caveats
We've installed your MySQL database without a root password. To secure it run:
    mysql_secure_installation

MySQL is configured to only allow connections from localhost by default

To connect run:
    mysql -uroot

To have launchd start mysql now and restart at login:
  brew services start mysql
Or, if you don't want/need a background service you can just run:
  mysql.server start
==> Summary
```