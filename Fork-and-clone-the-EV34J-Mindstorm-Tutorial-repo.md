## Create a Github account
If you do not already have a [Github](https://github.com) account, 
go to Github and [sign up for one](https://github.com/join).

## Fork the EV34J Mindstorm Tutorial repo
Go to the [Mindstorm Tutorial repo](https://github.com/ev3dev-lang-java/mindstorm-tutorial) and click on the 
Fork button in the uppoer right hand corner. This will create a copy of the repo in your Github account.

## Clone the forked repo to your Mac

* Go to your [GitHub home](https://github.com) and click on your newly forked Mindstorm Tutorial repo.

* Copy the [HTTPS URL](https://help.github.com/articles/which-remote-url-should-i-use/) into your copy/paste buffer.

* Open a Terminal window and, using the 
[HTTPS URL](https://help.github.com/articles/which-remote-url-should-i-use/)
you just copied as the **git clone** argument, clone the repo with:

```bash
$ mkdir git
$ cd git
$ # username in the next line should be your github account name
$ git clone https://github.com/username/mindstorm-tutorial.git
$ cd mindstorm-tutorial
$ ls
```