1. Start your development environment. In this example we refer to the [LXC setup](https://github.com/coopdevs/timeoverflow/wiki/Build-development-environment-with-LXC-for-GNU-Linux)

   ```shell
   $ sudo lxc-start timeoverflow
   ```

2. Access your development environment

   ```shell
   $ ssh timeoverflow@local.timeoverflow.org -A
   timeoverflow:/opt/timeoverflow$ cd /opt/timeoverflow
   ```

3. Check out the git branch you want to test

   ```shell
   timeoverflow:/opt/timeoverflow$ git checkout feature/branch-to-test
   ```

4. Deploy to staging

   ```shell
   timeoverflow:/opt/timeoverflow$ bundle exec cap staging deploy
   ```

5. Access the staging server via SSH

   ```shell
   timeoverflow:/opt/timeoverflow$ ssh timeoverflow@staging.timeoverflow.org
   ```

6. Restart Timeoverflow and Sidekiq

   ```shell
   timeoverflow:/opt/timeoverflow$ sudo systemctl restart timeoverflow
   timeoverflow:/opt/timeoverflow$ sudo systemctl restart sidekiq
   ```