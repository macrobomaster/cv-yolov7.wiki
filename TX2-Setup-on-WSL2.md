## Resource
Setup Instruction based on script : https://dev.to/azure/building-jetson-containers-for-nvidia-devices-on-windows-10-with-vs-code-and-wsl-v2-1ao \
SDKmanager download : https://developer.nvidia.com/drive/sdk-manager \
Setup Instruction on wsl : https://developer.aliyun.com/article/1076324

## Description
This is the instruction to setup Jetson TX2 with WSL2 on windows system. You will need the 2nd version of WSL to able to run this instruction. Make sure your wsl system is Ubuntu 18.

## Requirements
* WSL with Ubuntu 18.04 version 2(WSL2)
* Nvidia TX2 with recovery mode on ( Hold REC button for 5 sec and press powerbtn) 
* USB cable
* HDMI cable
* 30-50 GB of free space in C drive
* A valid Nvdia Developer account

## Download sdkmanager 

Download Nvidia SDKmanager from ``https://developer.nvidia.com/drive/sdk-manager``, make sure to download the ``deb`` file. \
![image](https://user-images.githubusercontent.com/56321690/232337687-fa4db371-bbb5-4225-8d0f-0e801d87dab8.png)

Create a folder in `C:` Driver, name it as `sdkmanager`. And move the `.deb` file to `sdkmanager` folder. \
![image](https://user-images.githubusercontent.com/56321690/232337756-5daf5d16-b16e-45e2-b9f7-45d3402a50c8.png)

## Run WSL 
Run a command prompt with admin right, and do `wsl --update` to update wsl system. (if you have more than 1 WSL on your windows make sure you assign the correct linux to wsl. \ 
Open wsl and run following commands. \ 
```
sudo apt update
sudo apt list --upgradable
sudo apt upgrade
sudo apt install -y  libcanberra-gtk-module libgconf-2-4 libgtk-3-0 libxss1 libnss3 xvfb
```
Install sdkmanager with `sudo dpkg -i /mnt/c/sdkmanager/sdkmanager_*.deb`

## Run SDKManager
Run `sdkmanager` on wsl, login the to account by URL. 

## Setup usb connection to WSL
Install `usbipd-win` on `https://github.com/dorssel/usbipd-win/releases?spm=a2c6h.12873639.article-detail.7.63fbe933qHqSel`. You only need the `msi` file . \ 
Run the `msi` file just downloaded and finish the installation.\
Under WSL command prompt, run the following commands
```
sudo apt install linux-tools-5.4.0-77-generic hwdata
sudo update-alternatives --install /usr/local/bin/usbip usbip /usr/lib/linux-tools/5.4.0-77-generic/usbip 20
```
Connect Jetson TX2 to your device. Then check the usb connection on admin command prompt with `usbipd wsl list`
![image](https://user-images.githubusercontent.com/56321690/232338486-5b6fca40-65eb-473a-8bbe-483f555ffd83.png)

For example the image above should use, `usbipd wsl attach --busid 3-2 --auto-attach`. You just need to change busid for different USB. By now if you have sdkmanager opened, you should see a TX2 window popped up. If not you can also check usb connect in wsl with command `lsusb`\
![image](https://user-images.githubusercontent.com/56321690/232338562-309251f8-e363-4ddb-add9-1d6556888251.png)

## Setup TX2 in sdkmanager
![image](https://user-images.githubusercontent.com/56321690/232338633-f316ff88-60f2-49d8-bc4e-1e332c6886f1.png)
![image](https://user-images.githubusercontent.com/56321690/232338638-8b63e4cd-e513-43fe-8669-6f6bcf1ff1db.png)
If you see problem with disconnected from device, you may enter the attach USB command wrong in admin command prompt. \
![image](https://user-images.githubusercontent.com/56321690/232338643-79637259-4b9e-4e48-ae92-e937491ea6bd.png)
You should see a pop up window on windows saying recognizing new device with name of `L4T` it means jetson linux is fully functional. 
![image](https://user-images.githubusercontent.com/56321690/232338669-209bca92-a15f-4567-a920-ae9bfaf09a31.png)

