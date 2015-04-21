**Ubuntu 12.04.5** is the suggested target Operating System.

This minor release is indeed supported by canonical until April 2017 Instead of 2014 as the previous 12.04.x releases. See the [Canonical support plan](https://wiki.ubuntu.com/Releases) for more information.

**The 12.04.5 release come with an apt-get misconfiguration out of the box that makes difficult to install new packages.**

The following quick workaround solve the problem and allow the system to be used with any other drawback.

After a fresh installation of the OS run the command:

`$ sudo apt-get update`

if you get some errors like the following:

> W: Failed to fetch http://us.archive.ubuntu.com/ubuntu/dists/precise/main/binary-i386/Packages Hash Sum mismatch*

you must run these commands:

`sudo apt-get clean`
`sudo rm -rf /var/lib/apt/lists/*`
`sudo rm -rf /var/lib/apt/lists/partial/*`
`sudo apt-get clean`
`sudo apt-get update`
`sudo apt-get upgrade`

and the errors will be fixed. 

Try to run `sudo apt-get update` again, if the update terminate without errors you are ready to install chef and run the SLMS cookbook to install our amazing environment!



### References

**Ubuntu forum**: http://ubuntuforums.org/showthread.php?t=2258469

**Launchpad issue tracker**: https://bugs.launchpad.net/ubuntu/+source/debian-installer/+bug/1430648
