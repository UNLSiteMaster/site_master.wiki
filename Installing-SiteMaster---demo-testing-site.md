--
--
**IMPORTANT:** This method of installing is no longer maintained and may not work. Please do a [manual install](https://github.com/UNLSiteMaster/site_master/wiki/Manual-Install-Process) instead.
--
--



***


This guide will help you install SiteMaster for testing, development, and/or demo purposes. It is not recommended to run install SiteMaster in a production environment with this method.

## Step 1: Install required software

SiteMaster uses vagrant, a popular vitalization tool which makes it easy to install a guest virtual machine with SiteMaster ready to go.

* Install the latest version of [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* Install the latest version of [Vagrant](https://www.vagrantup.com/downloads.html)
* Install [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), you can also use [GitHub Desktop](https://desktop.github.com/), which might be simpler. 

## Step 2: Check out SiteMaster with Git

Run `git clone https://github.com/UNLSiteMaster/site_master.git` in your desired folder, or use Github Desktop to clone the repo.

## Step 2: Vagrant up

Once you have those tools installed, all you need to do is open a terminal, navigate to to the folder that SiteMaster is checked out in, go to the `vagrant/dev` subfolder, and run `vagrant up`.  This process can take some time.

## Step 3: Make sure it works!

Your install should now be available at [http://localhost:8001/](http://localhost:8001/)

At this point, the SiteMaster should be functional, but authentication needs to be configured. By default, SiteMaster uses Google for its authentication, but you can configure it to use CAS or any other method.

## Step 3: Configure authentication

To configure the google authentication, follow the guide found here: [https://github.com/UNLSiteMaster/site_master/tree/master/plugins/auth_google](https://github.com/UNLSiteMaster/site_master/tree/master/plugins/auth_google)

Everything after this step is optional.

## Step 4: Set up an system admin (optional)

There are two system roles for users.

* `USER` - can only manage the sites that they are members of
* `ADMIN` - can manage any site and skip verification workflows

To make some an admin, follow these steps:

_These steps assume that you are using a terminal and that the vagrant box is already running._

1. In the `vagrant/dev` directory, type `vagrant ssh` to ssh into the vagrant box
2. Type `cd /var/www/html` to move to the root directory of the project
3. Run `php scripts/edit_user.php list` to list all users so that you can correctly identify the `uid` and `provider` that you want to edit.
4. Run `php scripts/edit_user.php (UID) (PROVIDER) role ADMIN` to change a users role to admin.

example:
```
php scripts/edit_user.php 9999999999999999 Google role ADMIN
```

## Running tests
There are two levels of tests. The sitemaster project has its own test suite located in the `tests` directory, and all plugins should have their own tests located in the plugin's `tests` directory.

To run sitemaster tests:
```
php vendor/bin/phpunit --bootstrap tests/init.php tests
```

To run plugin tests
```
php vendor/bin/phpunit --bootstrap tests/init.php plugins/your_plugin/tests
```

Note: plugins and their tests depend on the sitemaster project, so sitemaster *must* be installed for a plugin's tests to run. The plugin should also be installed and configured so that database integration tests (if present) will also work.
