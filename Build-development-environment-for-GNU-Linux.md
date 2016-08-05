### LXC Setup
1. Install [LXC](https://linuxcontainers.org/lxc/introduction/) tools for your GNU/Linux distribution and setup network configuration. For [Ubuntu](https://help.ubuntu.com/lts/serverguide/lxc.html), LXC version >= 2 is recommended:

        > sudo apt-get install lxc

2. [Git](https://help.ubuntu.com/lts/serverguide/git.html#git-installation) clone repos TimeOverflow and TimeOverflow Provisioning in your development directory:

        > git clone https://github.com/coopdevs/timeoverflow.git
        > git clone https://username@bitbucket.org/rewritten/timeoverflow-provisioning.git

3. Modify the shared filesystem part of the timeoverflow-provisioning `timeoverflow-provisioning/lxc/config/ubuntu.timeoverflow.conf` file to reflect the actual path of #Shared directories. First directory is timeoverflow repo path and second directory is for the future container (be sure that first part of path "/var/lib/lxc" points to your lxc directory). For Ubuntu you shoud change too `lxc.network.link = lxcbr0`

4. From the provisioning directory (`timeoverflow-provisioning`) run:

        > sudo lxc-create --name timeoverflow-dev -f lxc/config/ubuntu.timeoverflow.conf -t /usr/share/lxc/templates/lxc-ubuntu -- --release wily
        > sudo lxc-start --name timeoverflow-dev -d
        > sudo lxc-ls --fancy

    The last command should show you the list of existing LXC containers in your machine, something like the following:

        NAME           STATE    IPV4        IPV6  GROUPS  AUTOSTART
        -----------------------------------------------------------
        timeoverflow-dev  RUNNING  10.0.3.106  -     -       NO

    Fix your network configuration if you don't get an IP address for your container.
5. Copy your [SSH key](https://help.ubuntu.com/community/SSH/OpenSSH/Keys#Generating_RSA_Keys) into the default container user:

        > ssh-copy-id ubuntu@10.0.3.106
   When prompted for a password use the container `ubuntu` user default password, which is `ubuntu`.

### Ansible setup
1. Install [Ansible](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-apt-ubuntu) >= 2.1 for your GNU/Linux distribution
2. Add the container IP to the list of Ansible's hosts:

        # /etc/ansible/hosts
        [timeoverflow-dev]
        10.0.3.106

3. Enter through SSH into the container:

        > ssh ubuntu@10.0.3.106

        > sudo lxc-attach -n timeoverflow-dev -- sudo apt install -y python2.7

4. From inside the container install Ansible's dependency Python 2.7 (remember that the default ubuntu password is `ubuntu`):

        > sudo apt-get install python2.7

5. Exit the container using CTRL^D and run the Ansible playbook from the timeoverflow-provisioning directory. It will ask for the ubuntu sudo password:
        > git submodule update --init --recursive
        > ansible-playbook development.yml -u ubuntu -K

NOTE: If you have a debian based distribution is possible that in your `/etc/ssh/ssh_config` you will find the following configuration: `SendEnv LANG LC_*`. You must comment out this line.

### Backend application setup (Ruby on Rails)
1. Enter through SSH into the container and enter in timeoverflow directory:

        > ssh ubuntu@10.0.3.106
        > cd timeoverflow

2. Enter the `backend` directory and install the application dependencies:

        > bundle install --path vendor/bundle

3. Setup database
      
        > bundle exec rake db:setup

3. Run the application:

        > bundle exec rails s --binding 10.0.3.106

4. Open a browser and visit the following URL:

        10.0.3.106:3000

In https://github.com/coopdevs/timeoverflow/blob/master/db/seeds.rb you have log in credentials as Admin `admin@example.com` `1234test` or as a User `user@example.com` `1234test`