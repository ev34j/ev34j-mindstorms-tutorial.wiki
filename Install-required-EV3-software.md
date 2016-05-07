## Login to the EV3

The default hostname of the EV3 is **ev3dev**.  You will want to 
[change the hostname](http://www.cyberciti.biz/faq/debian-change-hostname-permanently/) if you 
are working with multiple EV3s. 

Login to **ev3dev** as the user **robot** (using the password **maker**) with the *ssh* command:

```bash
robot@ev3dev:~$ ssh robot@ev3dev
```

## Update the operating system

Download and install the latest and greatest distro bits. When prompted for the *sudo* password, user **maker**. Warning: this step can take over an hour to complete.

```bash
robot@ev3dev:~$ sudo apt-get update
robot@ev3dev:~$ sudo apt-get upgrade
robot@ev3dev:~$ sudo apt-get dist-upgrade

robot@ev3dev:~$ # Reboot the EV3
robot@ev3dev:~$ sudo /sbin/shutdown --reboot now
```

During the *dist-upgrade* process you might be asked:

```
What do you want to do about modified configuration file kernel-img.conf?
```

You should use the arrow keys to choose the **install the package maintainer's version** option
and then tab to **OK** and hit return.

Upon completion, verify the distro version:

```bash
robot@ev3dev:~$ uname -a
Linux ev3dev 3.16.7-ckt21-9-ev3dev-ev3 #1 PREEMPT Tue Dec 15 15:16:17 CST 2015 armv5tejl GNU/Linux
```

## Install Java7

```bash
robot@ev3dev:~$ sudo apt-get install default-jre
```