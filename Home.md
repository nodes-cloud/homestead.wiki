To install [PHP7.1](php7.1)

To install [Swift3.0](swift3.0)

The nhomestead is a fork of the laravel homestead, that is changed a bit to fit our environment.

If you already have the ndev-php7 machine, you will still have the same codebase, but all databases are gone, so remember to make a backup :-)
To attach database and apache to your existing code base run "Fix project" from the nodes command

#### First ensure that you have the following software installed

Vagrant 1.9.1+ and Virtualbox 5.1.10+

#### You can find them here:

https://releases.hashicorp.com/vagrant/

https://www.virtualbox.org/wiki/Downloads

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

# Install PHPMyAdmin
```
cd /var/www/ && sudo wget https://files.phpmyadmin.net/phpMyAdmin/4.6.6/phpMyAdmin-4.6.6-all-languages.zip -O pma.zip && sudo unzip pma.zip && sudo mkdir phpmyadmin && sudo mv ./phpMyAdmin-4.6.6-all-languages/* ./phpmyadmin/ && sudo rm -r pma.zip phpMyAdmin-4.6.6-all-languages && sudo chown www-data:www-data -R /var/www/phpmyadmin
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
