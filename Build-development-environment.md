### LXC Setup
1. Install [LXC](https://linuxcontainers.org/lxc/introduction/) tools for your GNU/Linux distribution and setup network configuration. For [Ubuntu](https://help.ubuntu.com/lts/serverguide/lxc.html) :

        > sudo apt-get install lxc

2. [Git](https://help.ubuntu.com/lts/serverguide/git.html#git-installation) clone repos TimeOverflow and TimeOverflow Provisioning in your development directory:

        > git clone https://github.com/coopdevs/timeoverflow.git
        > git clone https://username@bitbucket.org/rewritten/timeoverflow-provisioning.git

3. Modify the shared filesystem part of the timeoverflow-provisioning `/lxc/config/ubuntu.timeoverflow.conf` file to reflect the actual path of #Shared directories. First directory is timeoverflow repo path and second directory is for the future container (be sure that first part of path "/var/lib/lxc" points to your lxc directory). Form Ubuntu you shoud change too `lxc.network.link = lxcbr0`

4. From the `provisioning` directory (~/timeoverflow-provisioning/lxc/config) run:

        > sudo lxc-create --name timeoverflow_dev -f ubuntu.timeoverflow.conf -t /usr/share/lxc/templates/lxc-ubuntu -- --release trusty
        > sudo lxc-start --name timeoverflow_dev
        > sudo lxc-ls --fancy

    The last command should show you the list of existing LXC containers in your machine, something like the following:

        NAME           STATE    IPV4        IPV6  GROUPS  AUTOSTART
        -----------------------------------------------------------
        timeoverflow_dev  RUNNING  10.0.3.2  -     -       NO

    Fix your network configuration if you don't get an IP address for your container.
5. Copy your [SSH key](https://help.ubuntu.com/community/SSH/OpenSSH/Keys#Generating_RSA_Keys) into the default container user:

        > ssh-copy-id ubuntu@10.0.3.2