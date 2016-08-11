## Vagrant & VirtualBox

1. Before diving into your first project, please [install the latest version of Vagrant](https://www.vagrantup.com/docs/installation/). And because we will be using [VirtualBox](https://www.virtualbox.org/) as our provider for the getting started guide, please install that as well.


2. [Git](https://help.ubuntu.com/lts/serverguide/git.html#git-installation) clone repos TimeOverflow and TimeOverflow Provisioning in your development directory:

        > git clone https://github.com/coopdevs/timeoverflow.git
        > git clone https://github.com/coopdevs/timeoverflow-provisioning.git

3. Create new box from the provisioning directory (`timeoverflow-provisioning`) and start vagrant (first time with SET_UBUNTU_PASSWORD=1 for define ubuntu user/password)

        > vagrant box add ubuntu/wily64
        > SET_UBUNTU_PASSWORD=1 vagrant up 

4. Copy your [SSH key](https://help.ubuntu.com/community/SSH/OpenSSH/Keys#Generating_RSA_Keys) into the default container user:

        > ssh-copy-id ubuntu@10.0.8.8
        > vagrant reload

When prompted for a password use the container `ubuntu` user default password, which is `ubuntu`.

### Ansible setup
1. Install [Ansible](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-on-mac-osx) >= 2.1
2. Add the container IP to the list of host aliases:

        # /etc/hosts
        ...
        10.0.8.8    local.timeoverflow.org
        ...
        
3. Edit hosts from the provisioning directory (`timeoverflow-provisioning`)

        #
        ...
        [timeoverflow-dev]
        local.timeoverflow.org:2222
        ...

3. Run the Ansible playbook from the `timeoverflow-provisioning` directory. It will ask for the `ubuntu` sudo password:

        > git submodule update --init --recursive
        > ansible-playbook development.yml -u ubuntu -i hosts --ask-sudo-pass --ask-vault-pass

NOTE: You will be prompted twice. First for sudo password: `ubunutu` and after for vault password: `1234test`

### Backend application setup (Ruby on Rails)
1. Enter through SSH into the container, clone timeoverflow and enter in timeoverflow directory:

        > ssh ubuntu@local.timeoverflow.org
        > git clone https://github.com/coopdevs/timeoverflow.git
        > cd timeoverflow

2. Enter the `backend` directory and install the application dependencies:

        > bundle install --path vendor/bundle

3. Setup database
      
        > bundle exec rake db:setup

3. Run the application:

        > bundle exec rails s --binding 10.0.8.8

4. Open a browser and visit the following URL:

        local.timeoverflow.org:3000

In https://github.com/coopdevs/timeoverflow/blob/master/db/seeds.rb you have log in credentials as Admin `admin@example.com` `1234test` or as a User `user@example.com` `1234test`