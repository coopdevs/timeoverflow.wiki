If you want to avoid the burden of setting up the development environment for the first time you can use Vagrant instead.

Starting on Dec 5th 2014 you can get a Development Environment for TimeOverflow automatically generated for you using Vagrant. 

# Steps to follow

## Get latest source code

Using GIT get latest source code from your forked copy of coopdevs/timeoverflow 

## Download and install Vagrant

Go to [Vagrant](https://www.vagrantup.com) and follow the guide to download it for your OS system.
Note so far we only support 64bit workstations. We will soon support 32bits too.

## Download and install VirtualBox

Although this is an step mentioned in Vagrant installation go to [VirtualBox](https://www.virtualbox.org) and download and install for your OS.

## Run Vagrant to provision the development environment

At this point just go to the TimeOverflow root folder and run 

    vagrant up 

The first time you run this command will take approximately 45 minutes as it has to download the Linux Ubuntu image from [Vagrant Cloud](https://vagrantcloud.com) and automatically install all dependencies for your development environment to work (RVM, Ruby 2.1.4 , PostgreSQL, all needed Gems, create databases, migrations and seeds in all environments)

NOTE: If for any reason the process would stop, next time you run that command it will not continue the provisioning. You have to specify that explicitly by entering 

    vagrant provision

## What is next?

So once provisioning is completed you will see some text explaining additional information but basically you are done. So next time you need to create a new branch to work on a feature just do 

    vagrant ssh

That will create a new session to the Ubuntu VM installed in your laptop/desktop.

The go to /vagrant folder

    cd /vagrant

There you can create a new branch and work on your feature. 

## But how do I edit my changes?

Just edit them from your preferred editor in your laptop/desktop. All changes will be automatically seen in the Vagrant image under folder /vagrant

## But how do I test the changes?

Even when you want to test your changes you can run rails server and access from your own browser (we are doing port forwarding to 3000)

    rails s

Then go to your browser and open http://localhost:3000 to see the changes in front of you 

NOTE: if that port is in use in your machine, that may be changed to another port number (review the new port when the image boots up after vagrant up command)

Once you are done you can commit your changes 

Enjoy!