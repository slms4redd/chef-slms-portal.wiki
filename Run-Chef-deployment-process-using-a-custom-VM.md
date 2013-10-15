This guide contains all the instructions to install the complete NFMS system using a Chef deployment script without using Vagrant.

So the Chef script user is responsible for create a Linux VM than execute the Chef script on that VM. No Vagrant steps are used to download a box. So any Linux Distribution and any virtualization tool can be used.

**NOTE** that the NFMS system has been tested only on CentOS and Ubuntu distributions.

So the first step is to create the Virtual Machine with your favorite Linux Distribution the suggested one is **Ubuntu 12.04 LTS server 64bit** that is taken as reference for the following instructions. install an **ssh server** and **vim** that is used as the editor in the following examples.

* **sudo apt-get install openssh-server**
* **sudo apt-get install vim**

### Install Chef-Solo 10.18.2

Run the following commands. The lines beginning with # are comments that describe actions to do, the ones that begin with $ should be copied on the Linux command line. The $ symbolizes the command line so you do not have to include it::

```
$ sudo vim /etc/apt/sources.list
# Add  "deb http://apt.opscode.com/ precise-0.10 main"
# (Without the quotes) at the end of the cild /etc/apt/sources.list
$ gpg --keyserver keys.gnupg.net --recv-keys 83EF826A
$ gpg --export packages@opscode.com | sudo tee /etc/apt/trusted.gpg.d/opscode-keyring.gpg > /dev/null
$ sudo apt-get update
$ sudo apt-get install opscode-keyring
# During the next step you will be asked for a parameter that is not used, you can leave it blank.
$ sudo apt-get install chef
$ chef-solo -version
```

**WARNING** in case of error message regarding LC_ALL ecc. see here: http://codetheory.in/fixing-locale-warnings-notices-issues-on-linux-server-or-desktop/

### Run Chef deployment process

Execute the following command:

	$ sudo mkdir /var/chef-solo

This will be the directory where all the chef files will be copied and the script will be launched.

Copy the **cookbooks** and the files **solo.rb** and **dna.json** in the directory we just created.

* **cookbooks** are stored in the root of the git this repo. Copy exactly all the directory with its content without modify the structure.

* **dna.json** is the file that contains Urls, usernames Passwords ecc... that can be customized. This file must be copied in /var/chef-solo directory and can be found into the *customVMfiles* directory in the root of the chef-nfms-portal repo.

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

### Notes about solo.rb and dna.json files

bla bla

