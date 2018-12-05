## __What is a Terminal?__
In short, the terminal provides a relatively simple way for the user to control the operating system. This is achieved by passing commands through several layers of abstraction, starting at the operating systems [shell](https://en.wikipedia.org/wiki/Shell_(computing)) and ending with low-level [instructions](https://en.wikipedia.org/wiki/Instruction_set_architecture).

### __Terminal Commands__
The basic form of a terminal command is `terminal_function arguments`. For example, to launch a program from the Linux terminal, just type the name of the program. For example, to open _Mozilla Firefox_ , run:
```console
$ firefox
```
Or, if you wanted to open Firefox and go to a specific webpage, you can run the same command as before with the website as an argument:
```console
$ firefox github.com
```
![Launching_Firefox](https://github.com/smpfeiffer/A-Friendly-Introduction-to-Arch-Linux/blob/master/launching_firefox.png)

### __Installing Software__
You can also install programs and other software directly from the terminal. The command that you will use to install a program depends on what program you are install. For example, if you wanted to install Firefox, you could do so by using the _pacman_ package manager. However, pacman will need administrator privileges to install the program. To allow this, you will need to begin the command with _sudo_. This will launch sudo, a program which will ask for your password before launching pacman will full-administrator privileges.
```console
$ sudo pacman -S firefox
```
> __Note:__ _-S_ is a "flag" which indicated to pacman that you want the program to be synchronized with the official repository. This will keep the program up to date.