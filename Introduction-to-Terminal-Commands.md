## __What is a Terminal?__
The terminal is an application that provides a relatively simple way for the user to assign tasks to the computer. Tasks are assigned by issuing commands to the [shell](https://en.wikipedia.org/wiki/Shell_(computing)), a layer of abstraction that translates commands from human language to operating system language.

### __Terminal Commands__
To launch a program from the Linux terminal, type the name of the program. For example, to open _Mozilla Firefox_, run:
```console
$ firefox
```
If you want to open Firefox and go to a specific webpage, you can run the same command with the website as an argument:
```console
$ firefox github.com
```
![Launching_Firefox](https://github.com/smpfeiffer/A-Friendly-Introduction-to-Arch-Linux/blob/master/Launching_Firefox.png)

### __Installing Software__
Installing programs and other software is another task which can easily be assigned through the terminal. On Arch Linux, many different programs can be installed and kept up to date using the package manager called _pacman_. For example, if you want to install Firefox, you can do so by first giving _pacman_  administrator privileges through using the _sudo_ program. Sudo will ask for your password before launching pacman.
```console
$ sudo pacman -S firefox
```
> __Note:__ _-S_ is a "flag" which indicated to pacman that you want the program to be synchronized with the official repository. This will keep the program up to date.

A comprehensive list of terminal commands can be found [here](https://ss64.com/bash/).