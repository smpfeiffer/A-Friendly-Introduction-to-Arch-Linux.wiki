## __System Requirements__
Arch Linux runs well on even very-low-end computers. In fact, only 512MB of RAM and 800MB of disk space are required for a successful operating system installation.
## __Step 1: Create Installation Media__
Installation media contains everything necessary for the installation and initial configuration of Arch Linux. Start by downloading the Arch Linux ISO from [this webpage](https://www.archlinux.org/download/). This image can be stored on either USB drive, an optical disk, or even configured to run over a network. The simplest way forward is to use the ISO image to create a bootable USB flashdrive. The quickest way to create a bootable flashdrive is to use a software tool such as [Rufus](https://rufus.ie/en_IE.html).

Download and launch the tool, then select the flashdrive from the dropdown menu. Under "Boot Option," select the ISO image from the file explorer (it will likely be in the Downloads folder).

![](https://github.com/smpfeiffer/A-Friendly-Introduction-to-Arch-Linux/blob/master/Rufus_Example.PNG "Rufus Example")

To verify that the ISO image has not been corrupted or tampered with, its checksums can be computed. Rufus has a built-in tool for calculating MD5, SHA1, and SHA256 checksums; click the check mark next to the "Select" button, then compare the results with the sums listed on [ArchLinux.org](https://www.archlinux.org/download/). 

![](https://github.com/smpfeiffer/A-Friendly-Introduction-to-Arch-Linux/blob/master/Rufus_Checksums.png "Checksums")

When you are satisfied with the selected options and the integrity of the ISO image, press "START" to create the bootable drive. You may receive a warning that your SysLinux files are not up to date. Rufus will handle this issue automatically; just click "Yes" when prompted.
>__WARNING:__ The USB drive will be reformatted during this process, so its contents should be backed up.

## __Step 2: Boot Into the Live Environment__
The bootable flashdrive created in Step 1 contains the Arch Linux live environment. To boot into the live environment, you will first need to access the computer's Basic Input/Output System (BIOS). The BIOS is accessed by pressing a certain key while the computer is booting up. The key you will need to press depends on the motherboard in the computer, some typical examples are `DEL`, `F2`, or `F11`. Consult your computer's manual for details. 

When you have reached the BIOS, navigate to the boot menu and select UEFI USB as the first boot option. Save the changes and exit the BIOS. The computer should proceed to boot directly into the live environment; if this is not the case, you may need to disable the _Secure Boot_ and _Fast Boot_ options.
>__NOTE:__ If your computer still will not boot onto the flashdrive, try changing the BIOS mode from _UEFI_ to _Legacy BIOS_.

If the above steps were successful, you should be presented with the following menu:

![](https://github.com/smpfeiffer/A-Friendly-Introduction-to-Arch-Linux/blob/master/Arch_Menu.JPG "Arch Menu")

Select _Boot Arch Linux (x86_64)_ to install the basic Arch Linux packages which are listed [here](https://git.archlinux.org/archiso.git/tree/configs/releng/packages.x86_64). After the packages are installed, the computer will automatically enter the live environment. Once inside the live environment, you will be logged into a terminal. With this terminal, you can specify how the operating system will be installed.

## __Step 3: Configure a Network Connection__

It is necessary to establish a network connection early in the installation process, so that the system clock can be set and program timestamps will be synchronized.

>__Note:__ At this stage, it may be difficult to connect to a wireless network. Instead, I recommend using a wired (ethernet) connection.

Once you have attached an ethernet cable, run the `ip address show` command (shown below). One of the items in the list will have the prefix _en_, indicating that it is an ethernet port. Use `ip link` to enable this port, then test your connection by _pinging_ a server such as 8.8.8.8.

### __Example:__
```
$ ip address show

1: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
     ...

$ ip link set enp1s0 up
$ ping 8.8.8.8
```

If you attempt to ping an actual website such as _www.google.com_, you will get an error regarding hostnames. This error occurs because the program responsible for translating website names into IP addresses (dynamic host configuration protocol: DHCP) is not set up. To start the DHCP service, you will need to enable the standard system daemon DHCP.


> __Aside:__ A daemon is a program that is meant to run all the time. Linux comes with a program called systemd (the d for daemon). Systemd is responsible for starting, stopping, and restarting daemons. Some example of system daemons are: IP address managers, email clients, sound managers, etc...


The DHCP daemon is called `systemd-networkd`. To enable networkd, you will need to edit its configuration file and start it. Use a text editor such as _nano_ to create the file `/etc/systemd/network/20-wired.network`. Then, use systemd to enable and start the daemon.


### __Example:__

```
$ nano /etc/systemd/network/20-wired.network
```
Write the following contents into the file, replacing _ethernet-adapter_ with the name of the ethernet port that was printed from the `ip address show` command (in the previous example, it would be _enp1s0_).
```
[Match]
Name=ethernet-adapter

[Network]
DHCP=ipv4
```
Exit the text editor and run the following commands.
```
$ systemctl enable systemd-networkd
$ systemctl restart systemd-networkd
$ ip link set <ethernet-adapter> down
$ ip link set <ethernet-adapter> up
$ ping www.google.com
```
If the steps above worked, you will see packets being sent out over the network.