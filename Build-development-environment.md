### LXC Setup
1. Install [LXC](https://linuxcontainers.org/lxc/introduction/) tools for your GNU/Linux distribution and setup network configuration. For [Ubuntu](https://help.ubuntu.com/lts/serverguide/lxc.html) :

        >sudo apt-get install lxc

2. Clone repos TimeOverflow and TimeOverflow Provisioning:

        > git clone git@github:coopdevs/timeoverflow.git
        > git clone https://usersname@bitbucket.org/rewritten/timeoverflow-provisioning.git

3. Modify the shared filesystem part of the `provisioning/ubuntu.custom.conf` file to reflect the actual path of your directories
4. From the `provisioning` directory run:

        > sudo lxc-create --name project_1_dev -f ubuntu.custom.conf -t /usr/share/lxc/templates/lxc-ubuntu -- --release trusty
        > sudo lxc-start --name project_1_dev
        > sudo lxc-ls --fancy

    The last command should show you the list of existing LXC containers in your machine, something like the following:

        NAME           STATE    IPV4        IPV6  GROUPS  AUTOSTART
        -----------------------------------------------------------
        project_1_dev  RUNNING  10.0.3.106  -     -       NO

    Fix your network configuration if you don't get an IP address for your container.
5. Copy your SSH key into the default container user:

        > ssh-copy-id ubuntu@10.0.3.106