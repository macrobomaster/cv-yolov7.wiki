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
```
Install sdkmanager with `sudo dpkg -i /mnt/c/sdkmanager/sdkmanager_*.deb`







