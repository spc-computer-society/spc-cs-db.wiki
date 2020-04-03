# The Ultimate Linux guide for Beginners
## Chapter 2 --- Pre-installation
After your choice of the best linux distro for your needs, you have come to the second part of the guide-- pre-installation process. In this chapter, we will go through the preparation before installing the actual linux distro onto your internal drive (i.e. SSD, HDD). In this tutorial, we will demonstrate the installation process using two of the choices mentioned in the last chapter --- Linux Mint and Manjaro. Please also note that most of the distros have the same or very similar installation process, because they all belong to the Linux family. Therefore, do not fear that your choice of distro would differ from this installation guide.

### What you need
* A usb drive with at least 4GB (Technically DVD works too, it is just not recommended)
* A Distro ISO image file (Will talk about it below)

### Download
In order to have a linux system installed, you will need a compressed iso image file. Thanks to the open-source nature of Linux distros, they are totally free to download, use and modify. Go to the official website, download the iso file. If you find different versions, find the best version for yourself. If you have trouble choosing the correct desktop environment, you can take a look at [Desktop Environments].

Linux Mint: https://www.linuxmint.com/download.php  
Manjaro: https://manjaro.org/download/  
Ubuntu: https://ubuntu.com/download  
Zorin OS: https://zorinos.com/download/  
Elementary OS: https://elementary.io/zh_TW/  
Pop!_OS: https://system76.com/pop  

### Verify Your Image (Optional, since you should be downloading them from the official website)


### Flashing
The first step of installing any linux distro is to flash the iso file onto a portable drive(i.e. usb drive). This creates a bootable drive, so that you could boot your distro with any computer. The booted environment is called a live system. It is meant for testing the distro. However, any changes will not be stored. Usually, an installer will be provided inside the live system.

In order to flash an iso file, you will need a tool. For Windows users, Rufus is highly recommended, because it is highly configurable and is very solid in terms of capabilities and stability. However, some users may find it a bit difficult to use. Another alternative is Belena Etcher. This is another solid tool for flashing an iso file. It is much easier to use, however, will not provide a lot of advanced options like Rufus.
For MacOS users, there isn’t much choice. Belena Etcher is recommended, as it is very solid in terms of performance and stability.

For your information, we will also mention tools for Linux. Universally, Belena Etcher is recommended. Besides, a lot of users also prefer the CLI tool -- DD. DD is extremely powerful, yet it could be very dangerous if you are not careful enough. For Debian/Ubuntu based users, MKUSB is also a great tool, since it provides a lot of useful options including unique ones like creating live persistent usb drives for Debian/Ubuntu distros. The default pre-installed tool in Ubuntu is also usable as well, though it might not be the best.

Rufus:

![](https://imgur.com/EMpTXEJ)

Choose your usb drive in the first box.
Choose your iso file downloaded earlier in the second box
The correct partition scheme should be automatically detected and selected. If you are unsure, you can always check it using Disk Management. (To learn more about partitioning schemes, see part 3)
Leave everything else to default.
Choosing ISO flashing is recommended. However, some iso files may not support it.(e.g. Kali Linux, Manjaro). Go for DD flashing if you are unsure.

Etcher:

![](https://imgur.com/Nu9rRaU)

Choose the iso file downloaded earlier as your image file on the left.
Choose your usb drive as your destination drive in the middle.
Click flash when you are ready.

In the following chapter, we will start the installation process. This includes booting, partitioning and installing.

[img]https://i.imgur.com/6XTFmq9.png[/img]
