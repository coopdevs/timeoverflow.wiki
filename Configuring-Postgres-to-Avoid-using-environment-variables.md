In development environment you can grant privileges to all users by updating pg_hba.conf and you will need to create a ROLE without password equal to the Linux user running rails

NOTE: That is fine for a development environment but should not be used for production where $DATABASE_URL environment variable should be used

Steps in a development/test environment (e.g Vagrant)

0) Search for pg_hba.conf

~~~sh
$ cd /
$ sudo find . -name "pg_hba.conf" -print
$ cd <path>
$ sudo nano pg_hba.conf
~~~

1) Update pg_hba.conf

a) change 'postgres' by 'all' 
b) change any 'peer' by 'trust'

2) switch to postgres user

~~~sh
 $ sudo -u postgres -i
~~~

3) Run psql command

~~~sh
$ psql 
~~~

4) Create new ROLE in psql with same name than Linux user that will run rails but without password

~~~
-# CREATE USER vagrant WITH SUPERUSER CREATEROLE CREATEDB;
ROLE
~~~

5) If previous database were created, grant this new user complete privileges 

~~~
-# GRANT ALL PRIVILEGES ON DATABASE timeoverflow_development to vagrant;
-# GRANT ALL PRIVILEGES ON DATABASE timeoverflow_test to vagrant;
-# GRANT ALL PRIVILEGES ON DATABASE timeoverflow_production to vagrant;
~~~

6) et voilà... when you do now:

~~~
rake db:migrate
~~~

you are using now the current user with all privileges and without password, so no need for environment variables 

