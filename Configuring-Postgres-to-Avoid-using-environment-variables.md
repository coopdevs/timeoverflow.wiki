In development environment you can grant privileges to all users by updating pg_hba.conf and you will need to create a ROLE without password equal to the Linux user running rails

> That is fine for a development environment but should not be used for production where $DATABASE_URL environment variable should be used instead

Steps in a development/test environment (e.g Vagrant) follow:

## Search for pg_hba.conf

~~~sh
$ cd /
$ sudo find . -name "pg_hba.conf" -print
$ cd <path>
~~~

## Update pg_hba.conf

~~~sh
$ sudo nano pg_hba.conf
~~~

* replace **'postgres'** by **'all'**
* replace any **'peer'** by **'trust'**
* replace any **'md5'** by **'trust'**

## Switch to postgres user

~~~sh
 $ sudo -u postgres -i
~~~

## Run psql command

~~~sh
$ psql 
~~~

## Create new ROLE in psql 

With same name than Linux user that will run rails but without password

> In this example we are using user 'vagrant' but change it for your Linux user name 'john' or whatever it may be

~~~
-# CREATE USER vagrant WITH SUPERUSER CREATEROLE CREATEDB;
ROLE
~~~

## If previous database were created, grant this new user complete privileges 

~~~
-# GRANT ALL PRIVILEGES ON DATABASE timeoverflow_development to vagrant;
-# GRANT ALL PRIVILEGES ON DATABASE timeoverflow_test to vagrant;
-# GRANT ALL PRIVILEGES ON DATABASE timeoverflow_production to vagrant;
~~~

## You are done!

**et voilà...** when you do now:

~~~
rake db:migrate
~~~

you are using now the current user with all privileges and without password, so no need for environment variables 