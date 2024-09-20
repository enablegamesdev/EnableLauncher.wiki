### There are 4 types of controls in the enAbleGames Launcher
- [Kinect/Astra](#kinect)
- [Webcam Tracking](#webcam)
- [The enableServer APP](#enableserver)
- [Color Tracking](#color)

## <a id = "kinect"></a> Kinect/Astra

To use Kinect or Astra, you will need to install the appropriate drivers to your computer.  They can be found on the website via this link along with instructions on how to set them up: [enAbleGames website](https://www.enablegames.com/manuals/startup-guide/)

This method of control offers some of the most accurate body controls, though it requires additional hardware to use.


## <a id = "webcam"></a> Webcam Tracking
Webcam Tracking can be activated by pressing the “Start Webcam Tracking” button on the Body Tracking page of the enAbleGames Launcher.  Make sure your webcam is active before using this mode.

![LauncherControls](https://github.com/user-attachments/assets/e8fbf618-6a03-460e-a083-24859791cea6)

By checking the “Only Move Upper Body” option, you can reduce latency in body tracking, though you will not be able to use your legs.

This method of control can be used on any piece of hardware with a camera, though it also requires a GPU card.  It may slow performance depending on the capabilities of the user’s device.


## <a id = "enableserver"></a> enableServer App
You can set up the app using the enableServer Manual via this link: [enableServer Manual](https://ambitious-dune-026773e10.5.azurestaticapps.net/e-ag-server-manual/)
This method requires a second device, but it may reduce latency in games since the body pose processing is not being handled by your computer.

If you have the enableServer app installed on a secondary device, you can control the Launcher remotely.  You will need to connect your secondary device to the same wifi as the device running the Launcher.

![server](https://github.com/user-attachments/assets/b0fd1f62-81a1-476d-9f1c-161904809750)

Connect to the Launcher from the app
Using the button on the bottom left of enableServer, add the device and input the IP Address from the Launcher, which can be found on the right side of the Options tab.  You can also manually scan the QR code from the Launcher in the app.

The enableServer app can also communicate directly with games if the Launcher is not running.  The connection QR code or IP address can be found through a game’s pause menu.


Connect to the app from the Launcher
In the Options screen of the Launcher, type your phone’s IP address in the field under “Receive Remote” button, then click the “Receive Remote” button. 





## <a id = "color"></a> Color Tracking
Color Tracking can be accessed from the Options menu under the “Controls” section.  Make sure your webcam is active before using this mode.  The body will track two colors from your webcam, which you choose by clicking the left and right mouse buttons on the screen.

This method is the least intensive of any control style, though it is highly limited in the types of motions the player can make.  It is not able to calculate accurate elbow motions or lower-body motions since it only calculates hand positions.
