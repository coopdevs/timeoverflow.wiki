TimeOverflow New Developer Contributor - Getting Started Guide
==============================================================

_by @danielmacho72 and other contributors_

Welcome to the TimeOverflow Open Source application development team!
 
This guide intends to be a quick guide to set everything up to get you ready to start developing and contributing to TimeOverflow as soon as possible. 

Preparation steps
-----------------

TimeOverflow is based (among others) in following components
* Ruby 2.1.x. 
* Ruby-on-Rails 4.1.1
* Thin 1.6.2 Webserver
* Bootstrap 3.1.0 - See [this video](http://railscasts.com/episodes/328-twitter-bootstrap-basics?autoplay=true) to get started with bootstrap
* AngularJS 1.2.16
* Haml 4.0.5 for Views
* RSpec 2.14.x for testing
* Devise 3.2.4 for authentication
* PostgreSQL 9.2 database 
* Inherited Resources 1.4.1 - See [this video](http://railscasts.com/episodes/230-inherited-resources) about it
 
> NOTE: Inherited Resources will be removed shortly from TimeOverflow and we will be just using has_scope functionality from related gem

* Capybara 2.4.4 for front-end regression testing (only in few test cases so far)

> If you see any errors in Mac OSX Mavericks when doing bundle install related with Capybara or dependent Nokogiri gem perform following steps

~~~sh
$ sudo brew install libxml2 libxslt
$ sudo brew link --force libxml2 libxslt
$ gem install nokogiri -- --use-system-libraries --with-xml2-include=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk/usr/include/libxml2
$ gem install capybara
$ bundle install
~~~

See all gem files and version used here

### Haven't got Mac OSX or Linux? Just have Windows!!!?

mmmm... You will then have problems setting up the right development environment in Windows. 
We are testing in parallel and finding a lot of problems. We are documenting our journey though. 

So far we have managed to get a new pg gem version that corrects a problem when using ruby 2.1.3.

> See last comments at https://bitbucket.org/ged/ruby-pg/issue/62/attempt-to-install-pg-following

However there is another problem using eventmachine gem (dependency)

Note for Windows Users

> At this moment (2014-10-28), we are working at the same time to setup a Vagrant VM so we have a base for development to start developing with all components as in production and ready since day one. This Vagrant VMs can be run in Windows too. We will inform as soon as we have that ready. More about Vagrant: http://www.vagrantup.com http://railscasts.com/episodes/292-virtual-machines-with-vagrant?autoplay=true
 
Step-by-step guide to get ready for development
-----------------------------------------------

### One-off tasks
 
* Install Ruby and Rails

  > New to Ruby? Try this free interactive tutorial called [TryRuby](https://www.codeschool.com/courses/try-ruby)

  > New to Rails? Try this free interactive tutorial called [Rails for Zombies](http://railsforzombies.org/)

* Install PostgreSQL

  > New to PostgreSQL? You won't need to play with the DB directly as ActiveRecord will take care on your behalf. However if still interested, try [SQLZoo interactive tutorial](http://sqlzoo.net/wiki/Main_Page) (select engine = PostgreSQL) or this more typical and [static tutorial](http://www.postgresqltutorial.com/) about PostgreSQL

* Install GIT

  > Haven't used GIT? Look at this free 30 minutes interactive tutorial called [TryGIT](https://www.codeschool.com/courses/try-git). 

  > Look also at this interactive cheatsheet on how different GIT commands affect per each repository area: http://www.ndpsoftware.com/git-cheatsheet.html .
  
  > You can also practise GIT commands following this tutorial http://gitimmersion.com 

  > Take also a look at http://gitready.com/ where based on your level of GIT knowledge (begginner, intermediate, advanced) you will find patterns to typical situations in GIT and how to resolve them

* Create an account at github (free) and make a fork (<https://help.github.com/articles/fork-a-repo/>) of the main repository for TimeOverflow.

* Clone your fork repository in a folder on your system.

  You can also clone directly the main repository but then you won't have the rights to push on the original remote, so at some point you'd want to make your fork and push to it.


~~~sh
$ mkdir railsprojects
$ cd railsprojects
$ git clone https://github.com/yourgithubuser/timeoverflow.git
$ git pull origin master
~~~

This will create the timeoverflow folder under railsprojects folder.

Even if you use `rvm` to run a local ruby version, it is not recommended to use a gemset for each project. Instead, the `bundler` gem (required by rails and recommended for any ruby project) allows to use any installed gem that's compatible with the Gemfile. Most of these features will be integreated in next version of rubygems, so you won't even need `bundler`, as long as you have a Gemfile, then a specific set of gems (the ones defined in the Gemfile) will be available.

So, install the `bundler` and  `rubygems-bundler` (read <https://github.com/mpapis/rubygems-bundler> for more information), and then run `bundle install` to download and install all the gems declared in the Gemfile.

~~~sh
$ gem install bundler 
$ gem install rubygems-bundler 
$ bundle install
~~~

> Don't do a full bundle update. The gemfile specifies the versions on a best-effort basis, and it may happen that new, incompatible versions come out for some gems. If you really want to update a gem to a newer major version, update your gemfile with a stricter version requirement (`gem "rails", ">= 5.0"`) and try to install and run the app. Only then, submit a reasoned pull request for it. If the application does not run with the new version, it's very welcome to submit a change to the Gemfile, with a "minor update" version specification (`gem "rails, "~> 4.1"`) so the newer version won't be installed even in the case of an accidental update.

Timeoverflow relies on environment variables for configuration. This follows the advice of <http://12factor.net> of not putting anything env-related into the repository. If you really really need to change a configuration file (some people have had problems with the `database.yml` for instance) then change it and tell `git` to ignore your changes, so it's never uploaded: `git update-index --assume-unchanged config/database.yml`. In any case, the optimal set up would allow you to use the local posgresql server as administrator without any password, so you are able to create and manage any database without supplying any credential (this is called a `ident` authentication mechanism in pg; you can check if you are admin by just entering the `psql` console, without any credential, and executing `create database xxx;`). The database user must be admin in any case, because some of the features of activerecord need to install postgresql extensions, and you have to be admin for that.

>See article [[Configuring Postgres to Avoid using environment variables]] to avoid configuring environment variables for development and test environments.

> Email sending is disabled in rails in development mode, you can see the emails body in the log file. 

Create and initialize the database with `bin/rake db:setup`.

> NOTE: If you were forced to use DATABASE_URL instead of individual environment variables you should change the DATABASE_URL accordingly to point to the right DB (e.g timeoverflow_test) for each of the last two sentences.
Run db:seed in all environments

Create a local link named upstream to the original source, to get updates or rebase your local master from main repository

~~~sh
$ git remote add upstream https://github.com/coopdevs/timeoverflow.git
~~~

> See How to update github forked repository <http://stackoverflow.com/questions/7244321/how-to-update-github-forked-repository> and <https://help.github.com/articles/syncing-a-fork/>

Recurrent tasks (per every new feature)
---------------------------------------
Go to your local master branch and get updated with recent changes

~~~
$ cd railsprojects/timeoverflow
$ git checkout master
$ git pull upstream master
$ bundle install
$ bin/rake db:migrate
~~~

Create a branch locally for a new feature or bug fix

~~~
$ git checkout -b newfeature
~~~

Work on it and make any commits as you are moving forward.
 
> You can use Atom as your RoR IDE. It is very similar to Sublime but open source, free and has many plug-ins. If you want a typical IDE you could try RubyMine, that is very expensive and bloated.

~~~
$ git add .
$ git commit -a -m 'Message for the change'
~~~

> If possible, use BDD or TDD and create RSpec tests first based on requirements. This is particularly useful for bugfixes, because a spec that fails before a fix and succeeds after a fix will somehow guarantee that the fix won't go away.

Push your change to your forked repository

~~~sh
$ git push origin newfeature 
~~~

Go to github and make a Pull Request (a.k.a "PR") by pressing the button in your branch (in the example 'new feature') so 
* it gets reviewed 
* it gets pushed to preproduction
* it gets validated (UAT)

Should your change have bugs you will be asked to correct them (Go back to point "Work on it and make any commits")

> Important - You do not need to create a new PR every time you add a change. A pull request will follow all the commits you will do on a specific branch until it's closed, so you just need to push them on your github repository and they will appear in the pull request. The pull request is the place to discuss and analyze the code and the feature, so the conversation should stay focused.

Should your changes be successfully validated (no errors or minor errors) you will get your PR merged into the original repository master branch

Once you receive email confirmation that your PR has been merged, you can pull all changes from remote master in your local master

~~~  
$ git checkout master
$ git pull upstream master
~~~

then rebase other branches you were working on while you were waiting for the merge
 
~~~ 
$ git checkout new_feature_I_was_working_while_waiting_for_the_merge
$ git rebase master
$ git push origin master
~~~
Beware: NEVER EVER EVER rebase something you have already pushed, even in your own remote. It will make the universe twist and explode. If you have already pushed things from your branch, just do a normal merge: `git merge master` instead of  `git rebase master`.

> You may need to solve conflicts at this time if somebody else changed code you were changing in your new branch
 
Delete your branch in your local and remote (origin) repository

~~~
$ git checkout master
$ git pull origin master
$ git push origin :remote_branch  # Delete remote branch
$ git branch -d remote_branch     # Delete local branch
~~~