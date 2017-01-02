To install [PHP7.1](php7.1)

The nhomestead is a fork of the laravel homestead, that is changed a bit to fit our environment.

If you already have the ndev-php7 machine, you will still have the same codebase, but all databases are gone, so remember to make a backup :-)
To attach database and apache to your existing code base run "Fix project" from the nodes command

#### First ensure that you have the following software installed

Vagrant 1.9.1+ and Virtualbox 5.1.10+

# Install

Clone our fork of homestead

```bash
git clone git@github.com:nodes-cloud/homestead.git ~/nhomestead
```

After this install the script

```bash
cd ~/nhomestead
bash init.sh
```

Start the vagrant machine, if you don't have homestead, it will be downloaded

```bash
vagrant up
```

Then login to your machine

```bash
vagrant ssh
```

Because homestead is setup in a way thats a lot different from our setup, we have a small script to switch our nginx for apache, and a lot of other stuff

```bash
wget http://nodesmanager.io/bin/nodes-homestead
chmod +x nodes-homestead
./nodes-homestead
```

Then run the nodes command as usual

```bash
nodes
```

(In the nodes command run Github Token and Console init) (Tip: You can find your current github token in ~/.ndev-php7/config.yaml)

Logout of the Virtualmachine again (CTRL+D)

Create folder nodes-projects

```
mkdir ~/nodes-projects
```

Change ~/.nhomestead/Homestead.yaml

From
```
#folders:
#    - map: ~/nodes-projects
#      to: /var/www
```
to
```
folders:
    - map: ~/nodes-projects
      to: /var/www
      type: nfs
```

After this:
```
vagrant reload
vagrant ssh
```

# Setup db
```
sudo su -
debconf-set-selections <<< "mysql-server-5.7 mysql-server/root_password password nodes09"
debconf-set-selections <<< "mysql-server-5.7 mysql-server/root_password_again password nodes09"
apt-get remove mysql-server
apt-get install mysql-server
dpkg-reconfigure mysql-server-5.7
CTRL+D

mkdir -p /var/nodes/templates && git clone git@github.com:nodes-cloud/templates.git /var/nodes/templates/
```

# Setup projects

When you have setup a project, you need to add it to your hosts file, edit it in your favorite editor e.g.:
```bash
sudo vim /etc/hosts
```

Set it up like

```bash
192.168.10.15 local-like.st
192.168.10.15 riide.local-like.st
192.168.10.15 baas.local-like.st
```

# [BETA] (optional) Installing Swift
Consult Operations before running!

```bash
vim install_swift.sh
```

Add the following to the file:

(Type "`<esc>` i" to insert)

```
#!/bin/bash

SWIFT_BRANCH=swift-3.0-release
SWIFT_BRANCH2=swift-3.0-RELEASE
SWIFT_PLATFORM=ubuntu14.04

# Install related packages and set LLVM 3.6 as the compiler
apt-get update && \
  apt-get install -y build-essential wget clang-3.6 libedit-dev python2.7 python2.7-dev libicu52 rsync libxml2 git libmysqlclient-dev curl && \
  update-alternatives --install /usr/bin/clang clang /usr/bin/clang-3.6 100 && \
  update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-3.6 100 && \
  apt-get clean

# Install Swift keys
wget -q -O - https://swift.org/keys/all-keys.asc | gpg --import - && \
  gpg --keyserver hkp://pool.sks-keyservers.net --refresh-keys Swift

# Install Swift Ubuntu 14.04 Release
SWIFT_ARCHIVE_NAME=$SWIFT_BRANCH2-$SWIFT_PLATFORM && \
  SWIFT_URL=https://swift.org/builds/$SWIFT_BRANCH/$(echo "$SWIFT_PLATFORM" | tr -d .)/$SWIFT_BRANCH2/$SWIFT_ARCHIVE_NAME.tar.gz && \
  wget $SWIFT_URL && \
  wget $SWIFT_URL.sig && \
  gpg --verify $SWIFT_ARCHIVE_NAME.tar.gz.sig && \
  tar -xvzf $SWIFT_ARCHIVE_NAME.tar.gz --directory / --strip-components=1 && \
  rm -r ./$SWIFT_ARCHIVE_NAME* 

# Vapor Install
#RUN /usr/bin/curl -sL toolbox.vapor.sh | bash

# Set Swift Path
PATH=/usr/bin:$PATH
```

(Type "`<esc>` :wq" to write and exit)

Run script:

```bash
sudo chmod u+x install_swift.sh && sudo ./install_swift.sh
```
