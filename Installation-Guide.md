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

Once you have attached an ethernet cable, run the `ip address show` command (shown below). One of the items in the list will have the prefix _en_, indicating that it is an ethernet port.

### __Example:__
```
# ip address show

1: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
     ...
```

At this point, if you enable the port and attempt to ping an actual website, you will get an error regarding hostnames. This error occurs because the program responsible for translating website names into IP addresses (dynamic host configuration protocol: DHCP) is not set up. To start the DHCP service, you will need to enable the standard system daemon DHCP.


> __Aside:__ A daemon is a program that is meant to run all the time. Linux comes with a program called systemd (the d for daemon). Systemd is responsible for starting, stopping, and restarting daemons. Some example of system daemons are: IP address managers, email clients, sound managers, etc...


The DHCP client daemon is called `dhcpcd`. To enable dhcpcd, run the command `dhcpcd` with the name of the ethernet address as and argument. Then, test your connection by pinging a website such as _www.google.com_.


### __Example:__
```
# dhcpcd enp1s0
# ping www.google.com
```
If the steps above worked, you will see packets being sent out over the network.

## __Step 4: Update the System Clock__
Run the following command to ensure the system clock is accurate:
```
# timedatectl set-ntp true
```

## __Step 5: Partition the Hard Drive__
Use the command `fdisk -l` to list the available storage devices. Identify the drive which you intend to install Arch Linux on, then run the `fdisk` utility on that drive.

### __Example:__
```
# fdisk -l
...
Disk /dev/sdb: 698.1 GiB ...
...
# fdisk /dev/sdb
```

When inside the fdisk utility, you will need to create two partitions: root (/) and home (/home). 

### __Create a Boot Partition__
In fdisk, use the `g` command to create a new empty GPT partition table. Then, use `n` to create a new partition. You will be prompted to provide a partition number; use the default number (1). Next, you will need to specify first sector of the partition; again, the default value (2048) will be fine. The last step before the new partition is added to the table is specifying its last sector. This can be done by typing `+` followed by the size of the desired partition. The `+` command tells fdisk to calculate the last sector automatically. The boot partition should be 512MiB, so type `+512M` and press enter. Next, change the partition type to _EFI system_ by using the `t` command, followed by the number one.
> __Note:__ Pressing the `Enter` key without typing anything chooses the default value in fdisk.

### __Create a Root Partition__
Again, use `n` to create new partition. The default partition number and first sector provided should will work. However, the last sector of the root partition should be chosen so that it fills the remaining space on the drive. Fdisk will provide the valid range of final sectors in parenthesis. Choose the end of the range as the final sector of the home directory. Change the partition type to _Linux root (x86_64)_ by using the `t` command followed by the number 24.

### __Write the Partition Table to the Disk__
Use the fdisk command `w` to write the partition table to the disk. After the process has finished, you may inspect the partitions by running `fdisk -l` again.

### __Format the Partitions__
After writing the partition table, you will be brought back to the terminal. Run the command `mkfs.vfat /dev/(drive-name)1` to format the boot partition with VFAT. Use `mkfs.ext4 /dev/(drive-name)2` to format the root partition with ext4.

### __Mount the File Systems__
Mount the file system on the root partition to the `/mnt` directory by using the command `mount /dev/(drive-name)2 /mnt`. Then, make a boot sub-directory in `/mnt` by using `mkdir /mnt/boot`. Mount the boot partition to the boot sub-directory by using `mount /dev/(drive-name)1 `/mnt/boot`.

## __Step 6: Install the Base Packages__
To install the base Arch Linux packages, use the pacstrap script by running the following command:
```
# pacstrap /mnt base
```

## __Step 7: Generate a File System Table__
Generate an file for the file system table by running the following command:
```
# genfstab -L /mnt >> /mnt/etc/fstab
```

## __Step 8: Change the Root Partition to the New System__
Run the following command to change the root to root partition created in Step 5.
```
# arch-chroot /mnt
```
>__Note:__ This action essentially redirects Linux kernel from the USB flashdrive to the new file system.

## __Step 9: Set the Timezone__
To set the time zone, run the following command:
```
# ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
```
Then, run hwclock(8) (shown below) to generate `/etc/adjtime`:
```
# hwclock --systohc
```

## __Step 10: Set the Language__
To set the language to English (United States), use a text editor such as _nano_ to open `/etc/locale.gen` and remove the `#` in front of the line containing `en_US.UTF-8 UTF-8`. Then generate the locale configuration files by running the `locale-gen` command. Configure the selected language by setting the LANG variable in `/etc/locale.conf`.
### __Example:__
```
# nano /etc/locale.conf
```
```
LANG=en_US.UTF-8
```
## __Step 11: Configure the Computers Host Name__
The _host name_ is the name of the computer that will show up on the network it is attached to. To set the host name, create a file called `/etc/hostname` which contains the desired host name. Then, open `/etc/hosts` and enter the following contents (substituting myhostname with the name you have chosen).
```
127.0.0.1	localhost
::1		localhost
127.0.1.1	myhostname.localdomain	myhostname
```
## __Step 12: Set the System Password__
Run the `passwd` command, then type and re-type the password as prompted by the terminal.

## __Step 13: Install and Configure a Bootloader__
Use pacman to install GRUB (type `pacman -S grub), then set it up as the bootloader by typing the following command:
```
# grub-install --target=x86_64-efi --efi-directory=esp --bootloader-id=GRUB
```
Then, enable GRUB's automatic microcode updating feature by typing:
```
# grub-mkconfig -o /boot/grub/grub.cfg
```

## __Step 14: Exit the Chroot Environment and Reboot__
Type `exit` to exit the chroot environment, then type `reboot` to restart the computer.
> __Note:__ To enter the new Arch Linux installation, you will need to remove the USB flashdrive and ensure that the boot priority in the BIOS is set to the correct hard drive.