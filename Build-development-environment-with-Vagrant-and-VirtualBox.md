## Install dependencies 

1. Before diving into your first project, please [install the latest version of Vagrant](https://www.vagrantup.com/docs/installation/). 
2. And because we will be using [VirtualBox](https://www.virtualbox.org/) as our provider for the getting started guide, please install that as well. 
3. Install [Ansible](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-on-mac-osx) >= 2.1
 
## Setup 

1. [Git](https://help.ubuntu.com/lts/serverguide/git.html#git-installation) clone repo TimeOverflow Provisioning in your development directory:

        > git clone https://github.com/coopdevs/timeoverflow-provisioning.git
        > cd timeoverflow-provisioning
        > git submodule update --init --recursive

2. Create new box from the provisioning directory (`timeoverflow-provisioning`) and start vagrant
        
        > SET_UBUNTU_PASSWORD=1 vagrant up 

NOTE: You will be prompted twice. First for sudo password: **`ubuntu`** and after for vault password: **`1234test`**

### Backend application setup (Ruby on Rails)
1. Enter through SSH:

        > vagrant ssh
        > git clone https://github.com/coopdevs/timeoverflow.git
        > cd timeoverflow

2. Enter the `backend` directory and install the application dependencies:

        > bundle install --path vendor/bundle

3. Setup database
      
        > bundle exec rake db:setup

3. Run the application:

        > bundle exec rails s --binding 0.0.0.0

4. Open a browser and visit the following URL:

        localhost:3000

5. Log in as 
    
     * Admin: 
         
         username: `admin@timeoverflow.org`

         password: `1234test`
     
     * User:
       
        username: `user@timeoverflow.org`

        password: `1234test`