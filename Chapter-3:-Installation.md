# The Ultimate Linux guide for Beginners
### Chapter 3 --- Installation
In this chapter, we will go through the installation process, as well as partitioning and booting up. This chapter is very important, and should not be done wrong. Please be careful, read and understand what you are doing. These actions are potentially destructive if carelessly applied. All portions which may cause file damage will be marked. You are advised to read carefully. If in doubt, ask or Google.

### Partitioning
**Partitioning** is the act of dividing a hard disk or an SSD into different parts, called partitions. This provides a place for Linux to ‘live in’. Partitions must be **mounted** before they can be used. Partitions are mounted at  **mount points**. A normal Linux distribution requires two partitions. One, called ‘swap’, allows the OS to use some of the hard disk as RAM when RAM is scarce or something in memory is not used for a long time. The other partition, called ‘root’, contains all your files.  The mount point of the root partition is ‘/’. ‘/’ is the root of the file system of your OS. Hence, it is called ‘root’. Some people, (including some of the authors), prefer an extra third partition called the home partition, which holds all users’ personal files.

Points of Interest:  
If ‘root’ is mounted at ‘/’, where is ‘swap’ mounted? Swap is mounted, but not at a specific mount point.

### Partition Table
Each disk requires a partition table in order to locate partitions. The major types of partition tables are MBR and GPT. MBR(Master Boot Record) is an older type of partition which only supports up to 4 primary partitions, or 3 primary and an arbitrarily large amount of logical partitions. Logical partitions differ from primary partitions in that they cannot be booted from. GPT(GUID Partition Table), or the (Globally Unique Identifier Partition Table), is the newer standard of partition tables. It removes the restriction of MBR and allows more partitions. A GPT disk can be read by MBR systems, but the 5th and later partitions will not be shown. This is accomplished by a ‘protective MBR’ at the front of GPT’s partition table, which prevents tools which expect MBR from messing up the system.

### Booting into the live system
In order to install the linux distro into your internal storage, you will first need to boot into the live system using the bootable usb drive you previously flashed. Here are the general steps:

1. For Windows users, if you have your fastboot turned on, make sure to switch it off.
2. Shut down your computer. We are going to boot into the live system. Please note that this will not affect anything. Your previous operating system will not be erased.
3. Plug in your usb drive.
4. Turn on your computer. If you are using a PC, hold the BIOS menu key. You can know your key by Googling it. If you are using a Mac, you can skip to 6.
5. In the BIOS menu, make sure that SECURE BOOT is diasbled. This step is very crucial, as your usb drive might not be able to boot. You may need to enable a ‘supervisor’/’master’/’BIOS’ password. You can remove the password after you have diasabled secure boot. If you are using Ubuntu, you **may** try to skip this. However, drivers may not be able to function properly, especially Nvidia graphics cards. You are also recommended to make sure that you are booting using UEFI, not Legacy, since most modern storage partition tables should be GPT, not MBR. If you have MBR as your partition table formatted as MBR, or your computer does not support UEFI, leave it as Legacy.
6. Exit BIOS menu. Reboot and this time, hold the BOOT options key, and select your bootable usb drive. If your PC does not have the BOOT options menu, you may want to boot into BIOS Menu again. Change the Boot order for the flashed usb drive on the top over Windows Boot Manager or any other thing that you might have. For Macs, hold down the ALT/OPTIONS key to boot into the Boot selection menu, and select “EFI BOOT” with the yellow logo.
7. You should then see the boot screen of your chosen distribution. A screen such as the one below can be seen.
   ![](https://i.imgur.com/VHlV4XW.png)
   Simply press enter with the default option selected to boot into the live system.