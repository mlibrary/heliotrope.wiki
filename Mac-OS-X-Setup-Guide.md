These are the steps I took to setup a heliotrope development environment on a MacBook Pro (Retina, 13-inch, Early 2015) running OS X El Capitan (Version 10.11.6) in August of 2016.    
   
This guide assumes you have Admin privileges on your MacBook Pro and no development tools installed.  For detail instructions on how to setup each individual tool I'll refer you to [Sourabh Bajaj](http://sourabhbajaj.com/) who wrote an excellent open source book [Mac OS X Setup Guide](http://sourabhbajaj.com/mac-setup/) that gives step by step instructions on setting up a developer environment on Mac OS.

_Disclaimer: There are more ways than one to skin a cat, so are there more ways than one to setup your development environment?  I have no interest in promoting one tool over another these are simply the tools I chose and the steps I took.  Feel free to substitute equivalent tools of your choice as you deem necessary._

_Note: You could install [Homebrew](http://brew.sh/) (or [MacPorts](https://www.macports.org/)) first and then use it to install everything else to manage multiple versions of all your tools!_
***
# [Xcode](https://developer.apple.com/xcode/)
I already had Xcode installed but in the past I've installed from the App Store.  [Sourabh](http://sourabhbajaj.com/mac-setup/Xcode/README.html) installs Xcode from the command line then immediately installs the Xcode command line tools.
***
# [Git](https://git-scm.com/)
When I attempted to use Git for the first time from the command line I was walked through installing the Xcode command line tools which includes Git.  [Sourabh](http://sourabhbajaj.com/mac-setup/Xcode/README.html) uses Homebrew to install Git. 
***
# [Homebrew](http://brew.sh/)
To install Homebrew I just cut and pasted the command as per instructions on the [website](http://brew.sh/).  [Sourabh](http://sourabhbajaj.com/mac-setup/Homebrew/README.html) seems to have done the same thing. 
***
# [Java](https://www.java.com/en/)
The first thing I did was install [jenv](http://www.jenv.be/) using Homebrew which is a lot like [rbenv](http://rbenv.org/).  Once jenv was installed I used the ` $ jenv add ` command to get the latest version of Java from Oracle.  [Sourabh](http://sourabhbajaj.com/mac-setup/Java/README.html) directly installs Java from Oracle.
***
# [Ruby](https://www.ruby-lang.org/en/)
The first thing I did was install [rbenv](http://rbenv.org/) using Homebrew.
```
$ brew update
$ brew install rbenv ruby-build rbenv-default-gems
```
Then I installed a version of ruby using rbenv.
```
# list all available versions:
$ rbenv install -l

# install a Ruby version:
$ rbenv install <ruby-version>
```   
After making the newly installed ruby my active ruby I installed the bundler gem.
```
# set active ruby version:
$ rbenv global <ruby-version>

# install bundler gem:
$ gem install bundler
```
[Sourabh](http://sourabhbajaj.com/mac-setup/Ruby/README.html) installs a few other things as well, including rails.
***
# [[Heliotrope|Home]]
I followed the instructions in the Heliotrope [README.md](https://github.com/mlibrary/heliotrope/blob/master/README.md) which failed on the bundle install step.
I then manually translated the steps inside of [bootstrap.sh](https://github.com/mlibrary/heliotrope/blob/master/bootstrap.sh), ignoring the cd /vagrant, to the following Homebrew commands:
```
$ brew update
$ brew install mysql
$ brew install clamav
$ brew install poppler
```
I attempted a bundle install for a second time and it still failed.  After some googling I came across this <http://patshaughnessy.net/2011/10/31/dont-be-terrified-of-building-native-extensions> and this <http://bundler.io/v1.12/man/bundle-config.1.html> which I translate to:
```
$ brew install openssl
$ bundle config build.clamav --with-opt-include=/usr/local/Cellar/openssl/1.0.2h_1/include
```
_(Moses notes: I had a similar issue and solved it with a slightly different incantation due to different Homebrew setup or version. Also, it is worth noting here that ClamAV is an open-source malware detector that contains malware signatures that may cause other antivirus software like SCEP running on your development machine to freak out.)_
```
bundle config build.clamav --with-opt-include=/usr/local/opt/openssl/include/ --with-clamav-include=/usr/local/include/
```
_(conorom notes 20181129: Post upgrade to Mojave on a filesystem that hasn't run heliotrope in a while I needed a workaround to resolve nokogiri and nokogumbo install issues (in addition to reinstalling Homebrew and its packages where problems were encountered (like ImageMagick... see final edit). Search for "Unable to find libraries on macOS Mojave" here https://www.nokogiri.org/tutorials/installing_nokogiri.html#install_with_system_libraries)
edit: in fact, the same Apple developer library solution is needed to get ImageMagick back working, otherwise one of our system specs fails, see: https://glucode.com/blog/installing-rmagick-gem-with-imagemagick-and-homebrew-on-macos-10-14-mojave_
```
# For me, installing this seems to get bundle install to complete on Mojave:
open /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg
```

_Saturday, April 13, 2019 
Mojave bundle install error_
```
linking shared-object mysql2/mysql2.bundle
ld: library not found for -lssl
clang: error: linker command failed with exit code 1 (use -v to see invocation)
make: *** [mysql2.bundle] Error 1

make failed, exit code 2
```
_Solution to link error_
[https://github.com/brianmario/mysql2/issues/1005](https://github.com/brianmario/mysql2/issues/1005)
```
$ bundle config --local build.mysql2 "--with-ldflags=-L/usr/local/opt/openssl/lib --with-cppflags=-I/usr/local/opt/openssl/include"
```
My third attempt at
```
$ bundle install
```
was successful and the rest, as they say, is history...
