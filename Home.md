Welcome to the FRC_2018_Rpi_Vision wiki!

RaspberryPi_Vision_2018

Code for Raspberry Pi to stream two camera streams to the DriverStation

"""Please note that this code is in early development stage and not yet complete!"""

The steps I followed are listed below.

1 Install and setup of raspbian lite

2 Installed Raspbian stretch light

3 Changed password, hostname, memory split to 16

4 Enable SSH

5 Setup networks on lite.

6 Connect via SSH and putty

7 Update and upgrade everything

8 Install opencv 

9 Follow www.pyimagesearch.com to install opencv, and python3

  note: Had to run “sudo make install” instead of “make install”

  note:Command is not “site-packages” it is “dist-packages”

10 Removed python2.7 from Raspbery Pi

11 Installed pynetworktables on Pi

12 Update & upgraded Raspberry Pi

13 Read image to computer with win32DiskImager

14 Get pynetworktables working

15 Setup Robrio with latest Image

16 Installed RobotPy on Roborio Using the Robotpy Documentation

  note: Pynetworktables is included in the Robotpy install

17 Installed pyfrc with pip3 on Rpi

  note: Pynetworktables is included in the pyfrc install

18 Used the example code to test the connection between the Rpi and Roborio on our local network

19 Connected Rpi and Roborio to FRC radio via ethernet cable

20 Conected to the FRC radio from windows machine and ssh into the Rpi

21 Created a bash file on the Rpi to scan the network and find the Roborio’s ip address or vice versa

22 Made V3 opencv rpi image

23 Stream camera feed from raspberry pi to dash board

24 Install cscore on raspberry pi

25 Installed smartdashboard on DS

26 Used example code to stream two camera streams to the dashboard

27Used our own code to stream three camera feeds to the dash board. One view with stationary line added using opencv

  note: Our code is listed above