Welcome to the Audesse_Programming wiki!


If FlexCase is not detected, the RPi module might not have rebooted.

**Force reboot the RPi module in FlexCase:**
1. Power up the FlexCase.
2. Force the Pi to boot by quickly removing and reapplying power to the board (plug/unplug the connector and target 0.25s of a power outage).
3. Add delay to the MCU model as described under the section 'MCU-MPU Interface (Required to Prevent Damage) in the [link](https://www.audesseinc.com/resources/cm4-adapter/).


***

The newest version of the raspberry pi OS does not build Simulink code properly, hence the rollback to a previous version.

**Change OS of the RPi module:**
1. Download the OS image from the [link](https://www.dropbox.com/s/q65v8knit1faeis/FlexCase_CM4_Buster_Restore.zip?dl=0).
2. With the power disconnected, remove the case, only placing the exposed board on insulating surfaces. If this is your first time doing this, you can see some additional tips at this [link](https://www.audesseinc.com/resources/enclosure-opening/).
3. Connect a micro-USB data cable from your PC to the FlexCase micro-USB port.

<p align="center">
<img src="https://github.com/ivsg-psu/Hardware_RealTimeHardware_Audesse/blob/main/wiki_images/Audesse_USB.jpg" width="602" height="451">
</p>

4. Power up the FlexCase, download, and run [Rpiboot](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) to make the device appear as a boot partition. Ignore all prompts from your PC to format or interact with the drive.

<p align="center">
<img src="https://github.com/ivsg-psu/Hardware_RealTimeHardware_Audesse/blob/main/wiki_images/Audesse_RPiboot.PNG" width="828" height="216">
</p>

5. Download, install and run [Raspberry Pi Imager](https://www.raspberrypi.org/software/).
> 1. If rpiboot was successful, you should be able to select the Rpi MSD for "Choose Storage".
> 2. For "Choose OS", scroll to the bottom of the menu, select "Use custom" and select the zip file you downloaded in step 1.
> 3. Set the desired settings by clicking the gear icon in the Imager Utility, including enabling SSH and setting the device name, username, and password. You can also decide if you want the device to auto-eject, beep when done, etc.
> 4. Click "Write" to flash the OS. This will take several minutes.

<p align="center">
<img src="https://github.com/ivsg-psu/Hardware_RealTimeHardware_Audesse/blob/main/wiki_images/Audesse_RPiimager.PNG" width="681" height="457">
</p>

9. Once completed, you can power off the FlexCase and remove the micro-USB to restore normal function.
> 1. If you did not modify them at step 3 above, the host name and password are **FlexCase01** and **audesse_temp**
10. Place the case back on. You will hear a click sound after a good fit.

***

**Post-Flash Configuration**
1. Enable RS232 serial communications by running 
```
sudo raspi-config
```
and going to Interfaces >> Serial. Select ''No'' for enabling the login shell and ''Yes'' for the serial interface.
2. Install the PiGPIO library for C-interface for the RPi GPIO by running 
```
sudo apt install pigio
```


**Change default SPI settings:**
1. Run the MATLAB code to change the SPI settings. This code allows the user to change the default Raspberry Pi SPI comm channel in a Windows-based MATLAB Raspberry Pi support package installation. This is needed to get the Simulink models to access the appropriate RPi SPI channel on the FlexCase since it uses the RPi CM4.
```
function changeRPiSPIChannel(desChannel)
% Function to modify the default SPI channel on the RaspberryPi
```
OR
```
cd C:\ProgramData\MATLAB\;
possibleDir = dir('**/MW_SPI.c');
for i = 1:length(possibleDir)
    if contains(possibleDir(i).folder, 'rasp') == 1
       SPIDir = possibleDir(i).folder;
    end
end
cd (SPIDir);
fid = fopen('MW_SPI.c','r');
f=fread(fid,'*char')';
fclose(fid);
notificationChange = count(f,"/dev/spidev0.");
f = regexprep(f,'/dev/spidev0.','/dev/spidev1.');
fid  = fopen('MW_SPI.c','w');
fprintf(fid,'%s',f);
fclose(fid);
disp("Successfully made " + notificationChange + " changes to SPI Config.")
```


***

**Disable default python SPI on MCU:**
1. Check if any SPI script is running. 
```
ps -ax | grep python
```

2. Disable SPI communication if it is running.
```
sudo systemctl disable spiComm
sudo systemctl stop spiComm
```