# Overview

It's possible to use a Vagrant based VM to run a full Hydra development environment for the heliotrope repository.  You can build a vanilla VM and install all of the required decencies yourself, or you can start with the box that DCE maintains for Hydra Camp which has the following dependencies and tools pre-installed:
* git
* rvm
* Redis
* FITS
* FFMpeg
* ImageMagick
In development mode, heliotrope uses solr_wrapper and fcrepo_wrapper to install and run Solr and Fedora, so these don't need to be pre-installed.

# Setup

1. Install Vagrant & VirtualBox following the instructions on their websites.
2. Open a terminal window and clone the project repo  
    `git clone https://github.com/curationexperts/heliotrope.git`
3. Change directory to the project directory  
    `cd heliotrope`
4. Start Vagrant  
    `vagrant up`
5. Connect to your VM  
    `vagrant ssh`
6. Within your VM (at a prompt like `vagrant@hydra-devbox:~$`) change directory to the shared working directory  
    `cd /vagrant`
7. Edit .solr_wrapper and .fcrepo_wrapper to make changes necessary for running under a VM (see [NOTES](#notes)) for more detail)
    a. .solr_wrapper - should be fine???
8. Edit .fcrepo_wrapper to store data on a non-shared directory within the VM - add this line  
    `download_dir: /var/tmp`  
    `fcrepo_home_dir: /home/vagrant/fcrepo-data`
9. Follow the setup instruction in the README (you can skip redis setup since it's preinstalled)
10. You should be ready to run the server in development mode using `rake hydra:server`... but you may want to start your services separately - see [NOTES](#notes) below.

### NOTES
**SHARED DIRECTORY** Within your VM, the project directory is shared at /vagrant - you can edit files using a GUI text editor or IDE on your host system.

**SOLR & FEDORA**



