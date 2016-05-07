## Login to the EV3

The default hostname of the EV3 is **ev3dev**.  You will want to 
[change the hostname](http://www.cyberciti.biz/faq/debian-change-hostname-permanently/) if you 
are working with multiple EV3s. 

Login to **ev3dev** as the user **robot** (using the password **maker**) with the *ssh* command:

```bash
$ ssh robot@ev3dev
```

## Update the operating system

Download and install the latest and greatest distro bits. When prompted for the *sudo* password, user **maker**. This step can take over an hour to complete, so plan accordingly.

```bash
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get dist-upgrade

$ # Reboot the EV3
$ sudo /sbin/shutdown --reboot now
```

During the *dist-upgrade* process you might be asked:

```
What do you want to do about modified configuration file kernel-img.conf?
```

You should use the arrow keys to choose the **install the package maintainer's version** option
and then tab to **OK** and hit return.


## Install java

```bash
$ sudo apt-get install oracle-java7-jdk
```