To receive and send data between the XMC and Raspberry Pi Zero W, some configuration must be done on the RPI. It's a good idea to make a backup of your SD card before configuring. Reboots during the steps are also recommended. Again, if you are not root, you have to give your user rights with this command:
```
sudo chmod 777 <dir_or_file>
```
##### Step 1: Change /boot/config.txt
Add following content to the bottom of the file `/boot/config.txt`:
```
gpu_mem=128
enable_uart=1
dtoverlay=w1-gpio
force_turbo=1
```
##### Step 2: Change /boot/cmdline.txt
As the next step, search the following line in '/boot/cmdline.txt':
```
dwc_otg.lpm_enable=0 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait
```
Delete `console=serial0,115200` and the whole content after 'rootwait'.
##### Step 3: Enable serial
Type the command `sudo raspi-config`, choose `Interface options` -> `Serial` and then disable shell and enable interface.
##### Step 4: Change /lib/systemd/system/hciuart.service [Optional]
Open the file `/lib/systemd/system/hciuart.service`and replace everything with:
```
[Unit]
Description=Configure Bluetooth Modems connected by UART
ConditionPathIsDirectory=/proc/device-tree/soc/gpio@7e200000/bt_pins
Before=bluetooth.service
After=dev-ttyS0.device

[Service]
Type=forking
ExecStart=/usr/bin/hciattach /dev/ttyS0 bcm43xx 921600 noflow -

[Install]
WantedBy=multi-user.target
```

Thanks to [FHEM Wiki](https://wiki.fhem.de/wiki/Raspberry_Pi_3:_GPIO-Port_Module_und_Bluetooth) for this tutorial! 