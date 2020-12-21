### STEP 1: Create an LXC container

[LXC (Linux Containers)](https://linuxcontainers.org/) is an operating-system-level virtualization method for running multiple isolated Linux systems (containers) on a control host using a single Linux kernel.

The following steps will:
 - Create an LXC container named `timeoverflow`
 - Create the users `timeoverflow` and another with the same name of your system user
 - Copy your public [SSH key](https://help.ubuntu.com/community/SSH/OpenSSH/Keys#Generating_RSA_Keys) into the recently created users
 - Add the container IP to the list of host aliases for `timeoverflow.local`

1. Install [LXC](https://linuxcontainers.org/lxc/introduction/) tools for your GNU/Linux distribution and setup network configuration. For [Ubuntu](https://help.ubuntu.com/lts/serverguide/lxc.html), LXC version >= 2 is recommended:

        sudo apt-get install lxc

2. [Git](https://help.ubuntu.com/lts/serverguide/git.html#git-installation) clone repos TimeOverflow and TimeOverflow Provisioning in your development directory:

        git clone https://github.com/coopdevs/timeoverflow.git
        git clone https://github.com/coopdevs/timeoverflow-provisioning.git

3. Using this [`devenv`](https://github.com/coopdevs/devenv) tool, create the container runing `devenv` inside the provisioning directory (`timeoverflow-provisioning`):

        devenv

### STEP 2: Install dependencies
[Ansible](https://www.ansible.com/) is the simplest way to automate apps and IT infrastructure. Application Deployment + Configuration Management + Continuous Delivery.


1. Requirements

  We need python >=3.5

  ```
  $ apt update
  $ apt install python3-pip
  ```
  
  Install requeriments (mainly ansible)

  ```
  $ pip install -r requirements.txt
  ```

2. Enter `timeoverflow-provisioning` directory and install Ansible dependencies:

        ansible-galaxy install -r requirements.yml

3. Run the `sys_admins.yml` Ansible playbook form the `timeoverflow-provisioning` directory.

        ansible-playbook playbooks/sys_admins.yml --limit=dev -u root

4. Run the `provision.yml` Ansible playbook from the `timeoverflow-provisioning` directory.

        ansible-playbook playbooks/provision.yml --limit=dev

### STEP 3: Backend application setup (Ruby on Rails)
1. Enter through SSH into the container and enter in timeoverflow directory:

        ssh timeoverflow@timeoverflow.local
        cd /var/www/timeoverflow

2. Install the application dependencies:

        bundle install --path vendor/bundle

3. Restart Redis with your system user and reenter to container with timeoverflow user

       1. exit
       2. ssh your-system-user@timeoverflow.local
       3. sudo systemctl restart redis-server
       4. exit
       5. ssh timeoverflow@timeoverflow.local


4. Setup database
      
        cd /var/www/timeoverflow
        bundle exec rake db:setup db:seed

5. Run the application:

        bundle exec rails s --binding 0.0.0.0

6. Open a browser and visit the following URL:

        timeoverflow.local:3000

7. Log in as 
    
     * Admin: 
         
         username:`admin@timeoverflow.org`
         password: `1234test`
     
     * User:
       
        username:`user@timeoverflow.org`
        password`1234test`

### Next times: launch application

Next times, after reboot your computer lxc container will be stopped, you should execute: 

`sudo lxc-start timeoverflow`

And the application will be up at timeoverflow.local:3000

### Troubleshooting
If you have a debian based distribution is possible that in your `/etc/ssh/ssh_config` you will find the following configuration: `SendEnv LANG LC_*`. You must comment out this line.