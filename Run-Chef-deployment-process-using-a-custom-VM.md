This guide contains all the instructions to install the complete NFMS system using a Chef deployment script without using Vagrant.

The Chef script user is responsible for create a Linux VM and then execute the Chef script on that VM. No Vagrant steps are used to download any box. So all the Linux Distributions and all the virtualization software can be used.

**NOTE** that the NFMS system has been tested only on **CentOS** and **Ubuntu** distributions.

A said before, the first step to do is to create the Virtual Machine using your favorite Linux Distribution. The suggested one, since it is the most used by the users of this project, is **Ubuntu 12.04 LTS server 64bit** that is taken as reference for the following instructions. 

> The suggested minor release is the **12.04.5** but it needs for a fix after a fresh installation. [Follow these rules](https://github.com/slms4redd/chef-slms-portal/wiki/Ubuntu-12.04.5-required-fix) to fix it.

Install an **ssh server** and **vim** that is used as the editor in the following examples.

* **sudo apt-get install openssh-server**
* **sudo apt-get install vim**
* **sudo update-locale LC_ALL="en_US.UTF-8"**

### Install Chef-Solo 10.18.2

Run the following commands on bash::

```
sudo vim /etc/apt/sources.list
# Add  "deb http://apt.opscode.com/ precise-0.10 main"
# (Without the quotes) at the end of the cild /etc/apt/sources.list
gpg --keyserver keys.gnupg.net --recv-keys 83EF826A
gpg --export packages@opscode.com | sudo tee /etc/apt/trusted.gpg.d/opscode-keyring.gpg > /dev/null
sudo apt-get update
sudo apt-get install opscode-keyring
# During the next step you will be asked for a parameter that is not used, you can leave it blank.
sudo apt-get install chef
chef-solo -version
# You should get Chef: 10.18.2
```

**WARNING** in case of error message regarding LC_ALL ecc. see here: http://codetheory.in/fixing-locale-warnings-notices-issues-on-linux-server-or-desktop/

### Run Chef deployment process

Execute the following command:

	$ sudo mkdir /var/chef-solo

This will be the directory where all the chef files will be copied and the script will be launched.

Copy the **cookbooks** and the files **solo.rb** and **dna.json** in the directory we just created.

* **cookbooks** are stored in the root of the git this repo. Copy exactly all the directory with its content without modify the structure.

* **dna.json** is the file that contains Urls, usernames Passwords ecc... that can be customized. This file must be copied in /var/chef-solo directory and can be found into the *customVMfiles* directory in the root of the chef-nfms-portal repo. The file **dna-production.json** sets values for Java xms and xmx that are more suitable for a production environment.

* **solo.rb** contains some path specification used during the process.

The final result should be::

```
	/
	\- var
	    \- chef-solo
	        |- dna.json
	        |- solo.rb
	        \- cookbooks
	            |- apache2
	            |- apt
	            |- ark
	            |- build-essential
	            |- database
	            |- gis
	            |- java
	            |- logrotate
	            |- omnibus_updater
	            |- openssl
	            |- postgresql
	            |- tomcat
	            \- unredd-nfms-portal
```

Execute the following command from the directory /var/chef-solo::

```
$ sudo chef-solo -c solo.rb -j dna.json
```

**If the following error occurs**
```
================================================================================
Error executing action `install` on resource 'chef_gem[pg]'
================================================================================

Gem::InstallError
-----------------
pg requires Ruby version >= 1.9.3.
```
**Execute the following line and execute again the chef install command.**
```
sudo gem install pg -v 0.17.1
```
if you see an error related to some doc generation... don't care about it and go ahead :)

### Configure the deployment using solo.rb and dna.json

The most important lines in the **solo.rb** file are::

```
file_cache_path "/var/vagrant-cache"
cookbook_path ["/var/chef-solo/cookbooks"]
```

The cache location is automatically created if it doesn't exist.
Configure cookbook_path if you want move the cookbook dir in another part of the FileSystem

The **dna.json** contains the information to configure the deployment: postgres users to create, urls where download resources and so on::

```
{
  "omnibus_updater": {
    "version": "10.18.2"
  },
  "postgresql": {
    "version": "9.1",
    "password": {
      "postgres": "postgres"
    },
    "pg_hba": [
      {
        "type": "local",
        "db": "all",
        "user": "postgres",
        "addr": null,
        "method": "ident"
      },
    [...]
```

The json structure is create with the same structure of the file default.rb https://github.com/nfms4redd/chef-nfms-portal/blob/master/cookbooks/unredd-nfms-portal/attributes/default.rb .

This file contains all the resources definitions that are used inside the ruby receipts used in the chef deployment process.

The definitions found into **dna.json** are overridden to those found into **default.rb** . So remember: The **dna.json** win against **default.rb** .

### Alternative procedure in case the Opscode apt repository is not working
(To be reviewed)

```
sudo apt-get install rubygems
sudo apt-get install libpq-dev
sudo gem install pg -v 0.17.1
sudo apt-get install python-software-properties
sudo apt-add-repository 'http://apt.poise.io chef-10'
sudo apt-key adv --keyserver hkp://pgp.mit.edu --recv 594F6D7656399B5C
sudo apt-get update
sudo apt-get install chef
sudo mkdir /var/vagrant-cache
```

(see https://coderanger.net/chef-apt/)

Then proceed as above from the creation of the /var/chef-solo directory

### Suggested workaround for knows errors

The issues https://github.com/nfms4redd/chef-nfms-portal/issues/27 https://github.com/nfms4redd/chef-nfms-portal/issues/29 https://github.com/nfms4redd/chef-nfms-portal/issues/30 https://github.com/nfms4redd/chef-nfms-portal/issues/31 contains some reports about some problems that has been occurred during attemps of chef deployment processes. Check the issue list if you experienced a strange process error and follow the workaround suggested.

Usually the workaround consist in 

* Manual installation of the stuff needed (usually chef notify which command fails)
* Cache cleaning ( **Very Important** )
* Restart the chef process and cross your fingers