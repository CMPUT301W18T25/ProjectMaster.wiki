### Google Play Setup

In order to get certain functions working with the latest version of this project (such as viewing the maps), you first need to enable Google Play services on your device. These steps will guide you in the setup process.

1. Make sure you have the latest version of the project
2. Before running the project, make sure the virtual device you are using has Google Play services enabled. You can check this by clicking on 'Create New Virtual Device', and checking if the device has a Google Play icon in the 'Play Store' Column

[[https://github.com/CMPUT301W18T25/ProjectMaster/blob/master/doc/project4-screenshot3.png]]

3. If your device doesn’t, select create a new device from one that has Google Play functionality. I find that Nexus 5X works well.
4. Once you run the app with the compatible device, navigate to the provider map (Log In —> Provider —> View on Map).
5. If Google Play isn't yet enabled, there should be an error that says something like “You need to update google play services” with an update button. Click on the update button
6. Once the update is complete, navigate back to the map, which should now work normally

7. Since the map can't access the location from a virtual device, I set the default location to the University. If the location isn't correct however, you can set the location manually by doing the following:
* Run the project
* Click on the button with the 3 dots to the bottom right of the emulator

[[https://github.com/CMPUT301W18T25/ProjectMaster/blob/master/doc/project4-screenshot1.png]]


* In the 'Location' tab, set the Longitude and Latitude to be the same as the picture, and click 'Send'

[[https://github.com/CMPUT301W18T25/ProjectMaster/blob/master/doc/project4-screenshot2.png]]

* This will set the devices location to the University of Alberta