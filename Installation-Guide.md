# __Pre-Installation__
### __System Requirements__
As discussed in the [introduction](https://github.com/smpfeiffer/A-Friendly-Introduction-to-Arch-Linux/wiki), Arch Linux can run on low-power computers. A basic installation of Arch Linux will run on most computers made after 2006, provided that they have at least 512MB of RAM.
### __Create Installation Media__
Installation media contains everything necessary for the installation and initial configuration of Arch Linux. Start by downloading the Arch Linux ISO from [this webpage](https://www.archlinux.org/download/). This image can be stored on either USB drive, an optical disk, or even configured to run over a network; however, the simplest way forward is to use it to create a bootable USB flashdrive. There are several ways to create a bootable flashdrive from an ISO image. Perhaps the fastest and easiest way is to use a tool such as [Rufus](https://rufus.ie/en_IE.html). 
Download and launch Rufus, then select the USB drive from the dropdown menu. Under "Boot Option," select the ISO image from the file explorer (it will likely be in the Downloads folder).

![](https://github.com/smpfeiffer/A-Friendly-Introduction-to-Arch-Linux/blob/master/Rufus_Example.PNG "Rufus Example")

To verify that the ISO image has not been corrupted or tampered with, its checksums can be computed. Rufus has a built-in tool for calculating MD5, SHA1, and SHA256 checksums; click the check mark next to the "Select" button, then compare the results with the sums listed on [ArchLinux.org](https://www.archlinux.org/download/). 

![](https://github.com/smpfeiffer/A-Friendly-Introduction-to-Arch-Linux/blob/master/Rufus_Checksums.png "Checksums")

When you are satisfied with the selected options and the integrity of the ISO image, press "START" to create the bootable drive. You may receive a warning that your SysLinux files are not up to date. Rufus will handle this issue automatically; just click "Yes" when prompted.
>__WARNING:__ The USB drive will be reformatted during this process, so its contents should be backed up.
# __Installation__
### __Boot Into the Live Environment__
The bootable flashdrive created during the pre-installation contains the Arch Linux live environment. To boot into the live environment, you will first need to access the computer's Basic Input/Output System (BIOS). The BIOS is accessed by pressing a certain key while the computer is booting up. The key you will need to press depends on the motherboard in the computer, some typical examples are `DEL`, `F2`, or `F11`. Consult your computer's manual for details. 

When you have reached the BIOS, navigate to the boot menu and select UEFI USB as the first boot option. Save the changes and exit the BIOS. The computer should proceed to boot directly into the live environment; if this is not the case, you may need to disable the _Secure Boot_ and _Fast Boot_ options.
>__NOTE:__ If your computer still will not boot onto the flashdrive, try changing the BIOS mode from _UEFI_ to _Legacy BIOS_.

If the above steps were successful, you should be presented with the following menu:

![](https://github.com/smpfeiffer/A-Friendly-Introduction-to-Arch-Linux/blob/master/Arch_Menu.JPG "Arch Menu")

Select _Boot Arch Linux (x86_64)_ to install the basic Arch Linux packages listed [here](https://git.archlinux.org/archiso.git/tree/configs/releng/packages.x86_64) and enter the live environment.

### __Network Configuration__

After booting, you will be logged into the terminal. The first thing to set up is the network connection, so programs can be updated and time synchronized.

>__Note:__ At this stage, connecting to a wireless network can be difficult. Instead, I recommend using a wired connection.

When you have connected an ethernet cable, run the `ip address show`. The item in the list which has the prefix `en` is the ethernet port. Next, use the `ip link` to connect to the network. Finally, test the connection by _pinging_ a server such as 8.8.8.8.

Example:
```
$ ip address show

1: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
     ...

$ ip link set enp1s0 up
$ ping 8.8.8.8
```

When pinging an actual website such as `google.com`, you will get an error about hostnames. This is because the program that translates website names into IP addresses (dynamic host configuration protocol: DHCP), is not set up. To start the DHCP service simply enable the standard system daemon DHCP.

> __Note:__ A daemon is just a program that is supposed to run forever. Linux comes with a program called systemd (d for daemon) that manages starting/stop/restarting the daemons on a system. Example of system daemons are: IP address managers, email clients, sound managers, minecraft servers, etc.

Systemd's DHCP daemon is called `systemd-networkd`, to enable it. Simply edit it's configuration file and start it:

Edit `/etc/systemd/network/20-wired.network` with:

```
[Match]
Name=<ethernet-adapter>

[Network]
DHCP=ipv4
```

> __note:__ <ethernet-adapter> is the shorthand that was printed in the `ip address show` command. For example: `enp1s0`

The command `nano /etc/systemd/network/20-wired.network` will open a basic text editor that will allow you to make the edits.

Then use systemd to enable and start the daemon with the following commands:

`systemctl enable systemd-networkd`

`systemctl restart systemd-networkd`

To test, restart the ethernet adapter and ping google with:

`ip link set <ethernet-adapter> down; ip link set <ethernet-adapter> up`

`ping google.com`

If everything worked correctly, you will see packets being sent.