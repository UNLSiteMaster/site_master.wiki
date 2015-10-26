This guide will help you install SiteMaster for testing, development, and/or demo purposes. It is not recommended to run install SiteMaster in a production environment with this method.

## Step 1: Install required software

SiteMaster uses vagrant, a popular vitalization tool which makes it easy to install a guest virtual machine with SiteMaster ready to go.

* Install the latest version of [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* Install the latest version of [Vagrant](https://www.vagrantup.com/downloads.html)
* Install [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), you can also use [GitHub Desktop](https://desktop.github.com/), which might be simpler. 

## Step 2: Check out SiteMaster with Git

Run `git clone https://github.com/UNLSiteMaster/site_master.git` in your desired folder, or use Github Desktop to clone the repo.

## Step 2: Vagrant up

Once you have those tools installed, all you need to do is open a terminal, navigate to to the folder that SiteMaster is checked out in, and run `vagrant up`.  This process can take some time.

## Step 3: Make sure it works!

Your install should now be available at [http://localhost:8001/](http://localhost:8001/)

At this point, the SiteMaster should be functional, but authentication needs to be configured. By default, SiteMaster uses Google for its authentication, but you can configure it to use CAS or any other method.

## Step 3: Configure authentication

To configure the google authentication, follow the guide found here: [https://github.com/UNLSiteMaster/site_master/tree/master/plugins/auth_google](https://github.com/UNLSiteMaster/site_master/tree/master/plugins/auth_google)

Everything after this step is optional.

## Step 4: Set up an system admin (optional)

//TODO.