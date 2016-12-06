The nhomestead is a fork of the laravel homestead, that is changed a bit to fit our environment.

If you already have the ndev-php7 machine, you will still have the same codebase, but all databases are gone, so remember to make a backup :-)
To attach database and apache to your existing code base run "Fix project" from the nodes command

#### First ensure that you have the following software installed

Vagrant 1.8.x+ and Virtualbox 4.3+

**NOTE: Don't use Vagrant 1.8.7, it is currently bugged with laravel homestead**

# Install

Clone our fork of homestead

```bash
git clone git@github.com:nodes-cloud/homestead.git ~/nhomestead-71

cd ~/nhomestead-71

git checkout php7.1
```

**If you already have installed nhomestead 7.0 ignore the next step**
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
wget http://nodesmanager.io/bin/nodes-homestead71
chmod +x nodes-homestead71
./nodes-homestead71
```

Then run the nodes command as usual

```bash
nodes
```

**if you already have nhomestead 7.0 run the following command, and ignore the rest of the guide**
```bash
nodes -> select "Fix project" -> Input project name for projects your want to use on nhomestead 7.1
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