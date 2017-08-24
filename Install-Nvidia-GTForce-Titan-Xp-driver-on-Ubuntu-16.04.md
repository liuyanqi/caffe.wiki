This documents the step I used to install the Nvidia driver on Ubuntu 16.04 and also source the useful tutorial online 

## Download driver installing script
Go to http://www.nvidia.com/Download/index.aspx?lang=en-us to find the correct driver for the Nvidia GPU and corresponding operating system

For this specific driver, the filename for the script is NVIDIA-Linux-x86_64-384.69.run 

## Disable nouveau driver
    sudo nano /etc/modprobe.b/blacklist.conf

add the following lines to the file
    blacklist nouveau

    options nouveau modeset=0

    blacklist vga16fb

    blacklist rivafb

    blacklist nvidiafb

    blacklist rivatv

save the file and exit and run 
    sudo update-initramfs -u

reboot the system 

## Stop X server and go to run level 3
step 1. ctrl+alt+f1

step 2. login and password

step 3. kill the display Manager

    sudo service lightdm stop

step 4. go to runlevel 3

    sudo init 3

## Double check if nouveau is removed
    modprobe -r nouveau

## Run driver install script
Go to the directory where you download the script

Give execution permission

    sudo chmod +x ./NVIDIA-Linux*.run

Then run the script

    sudo ./NVIDIA-Linux*.run

This should complete the installation with the Nvidia GPU driver*

*It may pop out saying " The distribution provided pre-install script failed!" Choose continue anyway. 