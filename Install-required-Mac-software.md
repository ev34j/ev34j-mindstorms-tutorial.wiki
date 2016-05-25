## Xcode and the OSX CommandLine Tools
  Download the latest version of Xcode from the [Apple developer website](https://developer.apple.com/xcode/download/) 
or get it [using the Mac App Store](http://itunes.apple.com/us/app/xcode/id497799835).

  Once you have Xcode installed, open a Terminal window and type:
   
```bash
$ xcode-select --install
```

Click the Install button to install the required command line developer tools. 
Don't worry if you see a message telling you the software cannot be installed because it is 
not currently available from the Software Update Server. This usually means you already have 
the latest version installed. You can also get the command line tools from the
[Apple developer website](https://developer.apple.com/downloads/index.action).

## Java

Download and install [Java7 from Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html).
Click on "Accept License Agreement" and download the Java SE Development Kit 7u79: 
jdk-7u79-macosx-x64.dmg

## IntelliJ IDE
Download and install the 
[Community edition of the IntelliJ IDE](https://www.jetbrains.com/idea/). You can
also use the Ultimate edition if you already have that version installed.

## Homebrew

Homebrew is a fantastic package manager for OSX. It makes installing and updating 
programs on your Mac very easy.

Install **brew** as described [here](http://brew.sh).

```bash
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

You should periodically update everything you installed with brew with:

```bash
$ brew update
$ brew upgrade
```

## Git 

Install [git](https://en.wikipedia.org/wiki/Git_\(software\)) with:

``` bash
$ brew install git
```

## Maven 

Install [maven](https://maven.apache.org) with:

``` bash
$ brew install maven
```

## Sshpass

Install [sshpass](http://linux.die.net/man/1/sshpass) 
as described [here](https://gist.github.com/arunoda/7790979).
Using sshpass is ordinarily a bad idea because it exposes passwords. But in this case,
the EV3 password is not sensitive and sshpass is easier to deal with than 
[ssh-keygen](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2).
If you are comfortable using ssh-keygen, you can forgo installing sshpass and remove 
the sshpass command prefix from the [Makefile](https://github.com/ev3dev-lang-java/mindstorm-tutorial/blob/master/Makefile).

``` bash
$ brew install https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb
```