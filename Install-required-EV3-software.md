## Login to the EV3 with the *ssh* command

Now log into **ev3dev** as the user **robot** (using the password **maker**) with ssh:

```bash
$ ssh robot@ev3dev
```

## Update the operating system

Download and install the latest and greatest distro bits. When prompted for the *sudo* password, user **maker**.

```bash
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get dist-upgrade

$ # Reboot the EV3
$ sudo /sbin/shutdown --reboot now
```

## Install java

```bash
$ sudo apt-get install oracle-java7-jdk
```
