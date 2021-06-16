1. Start your development environment. In this example we refer to the [LXC setup](https://github.com/coopdevs/timeoverflow/wiki/Build-development-environment-with-LXC-for-GNU-Linux)

   ```shell
   $ sudo lxc-start timeoverflow
   ```

2. Access your development environment

   ```shell
   $ ssh-add
   $ ssh timeoverflow@timeoverflow.local -A
   timeoverflow:~$ cd /var/www/timeoverflow
   ```

3. Check out the git branch you want to test and install the application dependencies:

   ```shell
   timeoverflow:/var/www/timeoverflow$ git checkout feature/branch-to-test
   timeoverflow:/var/www/timeoverflow$ bundle install --path vendor/bundle
   ```

4. Deploy to staging

   ```shell
   timeoverflow:/var/www/timeoverflow$ bundle exec cap staging deploy
   ```

5. Access the staging server via SSH

   ```shell
   timeoverflow:/var/www/timeoverflow$ ssh timeoverflow@staging.timeoverflow.org
   ```

6. Restart TimeOverflow and Sidekiq
   ```shell
   timeoverflow@staging:~$ sudo systemctl restart timeoverflow
   timeoverflow@staging:~$ sudo systemctl restart sidekiq
  ```
