Installing Ubuntu server 16.04 lts.

Install using prefered setting, when its finished the server boots to terminal

There is a distro upgrade available today (7/21/16) so might as well install that with the current build.

>sudo apt-get dist-upgrade

post install, I am going to run patches to make it current

>sudo apt-get update
>sudo apt-get upgrade

let it run until its finished, then run the following command to confirm the version upgrade

>lsb_release -a
No LSB modules are available.

Distributor ID: Ubuntu

Description: Ubuntu 16.04.1 LTS

Release: 16.04

Codename: xenial

Next I am going to install the GUI interface

>sudo apt-get install ubuntu-desktop

......
After this operation, 2430 MB of additional disk space will be used.
Do you want to continue? [Y/n]
y

After that's done, reboot the box to finalize it.

If you ever want to go into a terminal upon boot, ctl-alt-f1,f2,... does the job.

To get the OS to boot to command-line interface by default, there is a couple of hoops to jump through.

>sudo nano /etc/default/grub

make the following changes

>GRUB_CMDLINE_LINUX_DEFAULT="" -comment out this line

>GRUB_CMDLINE_LINUX="text" - add the word "text" between the quotes

>GRUB_TERMINAL=console - uncomment this line

>sudo update-grub

>sudo systemctl set-default multi-user.target

reboot, default boot should be into command line.  To start the gui
>sudo service lightdm start