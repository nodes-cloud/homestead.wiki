# Install

```bash
git clone git@github.com:nodes-cloud/homestead.git ~/nhomestead
```

```bash
cd ~/nhomestead
bash init.sh
```

```bash
vagrant up
```

```bash
vagrant ssh
```

```bash
wget http://nodesmanager.io/bin/nodes-homestead
chmod +x nodes-homestead
./nodes-homestead
```

```bash
nodes
```
(In the nodes command run Github Token and Console init)

Logout of the Virtualmachine again (CTRL+D)

Change ~/.homestead/Homestead.yaml

From
```
folders:
    - map: ~/Code
      to: /home/vagrant/Code
```
to
```
folders:
    - map: ~/nodes-projects
      to: /var/www
```

After this:
```
vagrant reload
vagrant ssh
```