Welcome to the FRC_2018_Rpi_Vision wiki!

RaspberryPi_Vision_2018

Code for raspberry pi running python and grip to do vision processing

"""Please note that this code is in a early development stage and not yet complete!"""

The steps I followed are listed below.

STEP 1. Install and setup of raspbian lite

2.Installed Raspbian stretch light

3.Changed password, hostname, memory split to 16

4.Enable SSH

5.Setup networks on lite.

6.Connect via SSH and putty

7.Update and upgrade everything

STEP 2. Install opencv 7. Follow www.pyimagesearch.com to install opencv, and python3

Had to run “sudo make install” instead of “make install”

Command is not “site-packages” it is “dist-packages”

Removed python2.7 from Raspbery Pi

Installed pynetworktables on Pi

Update & upgraded Raspberry Pi

Read image to computer with win32DiskImager

STEP 3. Get pynetworktables working

Setup Robrio with latest Image note:The Roborio image and Robotpy versions have to match

Installed RobotPy on Roborio These insructions
note: Pynetworktables is included in the Robotpy install

Installed pyfrc with pip3 on Rpi note: Pynetworktables is included in the pyfrc install

Used the example code to test the connection between the Rpi and Roborio on our local network

Connected Rpi and Roborio to FRC radio via ethernet cable

Conected to the FRC radio from windows machine and ssh into the Rpi

Created a bash file on the Rpi to scan the network and find the Roborio’s ip address or vice versa

Made V3 opencv rpi image

STEP 4. Stream camera feed from raspberry pi to dash board 22.Install cscore on raspberry pi

Installed smartdashboard on DS

Used example code to stream two camera streams to the dashboard

Used our own code to stream three camera feeds to the dash board. One view with stationary line added using opencv note: Our code is listed above