# Isadora Patches

[Download (for Mac or PC)](https://troikatronix.com/get-it/)

[Add-Ons (Extra Actors)](https://troikatronix.com/add-ons/)

[Introductory 101 Videos](https://support.troikatronix.com/support/solutions/folders/13000017887)

[Quick Guide to Features](https://drive.google.com/drive/u/1/folders/1iOfmiv_CrKkiNj6UmfwQCNAQd_RsWbw-)

[Full Manual](https://drive.google.com/drive/u/1/folders/1iOfmiv_CrKkiNj6UmfwQCNAQd_RsWbw-)

[Some Sample Actors to Get You Started](https://drive.google.com/drive/u/1/folders/1MnK_KMTJuBrP97L5Tl23a0MkdA3a89E2)

**// OSC Facetracker:**

[Download FaceTracker](https://github.com/kylemcdonald/ofxFaceTracker/releases)

Nothing to install, folder contains OpenFrameworks FaceOSC file

Sign onto the local DLink-075 router

Launch FaceOSC openFrameworks file

Select data you want to send to OSC (i.e pose, gesture, raw, normalize raw)

Open Isadora

Check to make sure the port is set to 8338 in Preferences > Midi/Net Tab

Go to the Communication drop down & select Stream Set Up > Select OSC + check Auto Detect Input

Once the data is coming in, then renumber the ports, you’ll need these to assign channels for your actors

Once data is showing in Stream Set Up, close the window

On the stage, add OSC listener for the data you want to use (or multi-listener for all and add the total number of channels)

Choose channels you want to experiment with to control audio or video.

Example Patch: [Using Facial Expressions & Head Position to Control Objects](https://drive.google.com/drive/u/1/folders/1MnK_KMTJuBrP97L5Tl23a0MkdA3a89E2)

**// TouchOSC:**

[Download TouchOSC](https://hexler.net/touchosc)

Launch TouchOSC

Click the Settings (upper right dot)

Choose a Layout - I like Mix 2

Under Connections > OSC, Select Enabled, Change the Host to your Computer’s IP (you can find this by going to network & it will list a number: XX.XXX.X.XX

Change the port number to 1234 to match Isadora or conversely change Isadora to 8000.

Make sure TouchOSC Bridge is Disabled

Hit Done

Click the TouchOSC button to return to the TouchOSC Configuration panel

Finally, click Done in the TouchOSC Configuration panel to show the TouchOSC control surface.

Go to Isadora

Choose Stream Setup from the Communications menu.

The Stream Select menu will already be set to Open Sound Control.

Click the Auto-Detect Input checkbox to enable the auto-detect feature.

Then, start touching some of the sliders and buttons on TouchOSC’s control surface. You should see some lines of information appear in the

Isadora’s Stream Setup Window.

Once the data is coming in, then renumber the ports, you’ll need these channel assignments for your actors

Once data is showing in Stream Set Up, close the window

On the stage, add OSC listener for the data you want to use (or multi-listener for all and add the total number of channels)

Choose channels you want to experiment to control audio or video.

Add Assets (audio or video files) to the Media Library on the right.

Example: [Use Controls as a Sound Mixer](https://drive.google.com/drive/u/1/folders/1MnK_KMTJuBrP97L5Tl23a0MkdA3a89E2)

**// GyrOSC:**

[Download GyrOSC](https://apps.apple.com/us/app/gyrosc/id418751595)

Launch GyrOSC

Change the Target Address to your computer’s IP (you can find this in networks: XXX.XXX.X.XX.

Change the port to 1234

Save

Select the different data you want to work with on the right

Hit the ? It will show you the max & min values (you can use these in set thresholds in Isadora)

Choose Stream Setup from the Communications menu. The Stream Select menu will already be set to Open Sound Control.

Click the Auto-Detect Input checkbox to enable the auto-detect feature.

Then, start touching some of the sliders and buttons on TouchOSC’s control surface. You should see some lines of information appear in the

Isadora’s Stream Setup Window.

Once the data is coming in, then renumber the ports, you’ll need these channel designations for your actors

Once data is showing in Stream Set Up, close the window

On the stage, add OSC listener for the data you want to use (or multi-listener for all and add the total number of channels)

Choose channels you want to experiment with to control audio or video

Add video or audio assets to the Media Library.

Example: [Warp Video in 3D Using Gyroscope](https://drive.google.com/drive/u/1/folders/1MnK_KMTJuBrP97L5Tl23a0MkdA3a89E2)

// OSC Bridge for Run+Skip+Play

[Download the Dev Bridge to your PC](https://github.com/glowbox/EigRunSkipPlay/releases/tag/0.1) - RUN

[Open Web Link on your phone](https://eig.glowbox.io/) - Phone's IMU data (accelerometer, gyroscope & magnetometer) + Taps can be used inside Isadora as data streams 

[Message Definition](https://github.com/glowbox/EigRunSkipPlay) to Bring look for in Isadora OSC Listener or Multi-Listener 

Follow Steps above for Setting Up Network, Ports & Live Stream inside Isadora.

Choose Stream Setup from the Communications menu. The Stream Select menu will already be set to Open Sound Control.

Click the Auto-Detect Input checkbox to enable the auto-detect feature.

Start moving your phone around. You should see some lines of information appear in the Isadora’s Stream Setup Window.

Once the data is coming in, then renumber the ports, you’ll need these channel designations for your actors

Once data is showing in Stream Set Up, close the window.

On the stage, add OSC listener for the data you want to use (or multi-listener for all and add the total number of channels)

Choose channels you want to experiment with to control audio or video

Add video or audio assets to the Media Library.


# Unity Code

# TouchDesigner Operators

# Medialon Devices & Cues