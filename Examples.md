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

**// OSC Bridge for Run+Skip+Play**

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

## SDKs:

[Kinect 1](https://www.microsoft.com/en-us/download/details.aspx?id=40278)

[Drivers for V1](https://www.microsoft.com/en-us/download/details.aspx?id=40277)

[Kinect 2](https://www.microsoft.com/en-us/download/details.aspx?id=44561)

[Drivers for v2](https://www.microsoft.com/en-us/download/details.aspx?id=44559)

[Azure Kinect](https://docs.microsoft.com/en-us/azure/kinect-dk/set-up-azure-kinect-dk)

[Body Tracking SDK](https://docs.microsoft.com/en-us/azure/kinect-dk/body-sdk-download)

Isadora Plugins (only works with Kinect 1 & 2):

[OpenNI Tracker](https://troikatronix.com/add-ons/openni-tracker/)

NB** MAC USERS, [Please download this new one from Isadora support (Links to an external site.)](https://troikatronix.com/add-ons/openni-tracker/) (bug fixed):

NB** MAC USERS with M1/Silicon Chip (not INTEL), you'll need to download [Rosetta (Links to an external site.)](https://support.apple.com/en-us/HT211861). Then when opening Isadora, you'll have to right click and select Get Info > Open with Rosetta.

NB** PC USERS, using Kinect v2, you need to copy the Masquerade.txt file into the plugins folder to get the skeletal data.

Set Up Steps:

Download & install SDK for the Kinect you plan to use (1 or 2)

Download Isadora Plugins (OpenNI Tracker above)

Unzip the package to your desktop or another easily accessible folder on your computer

Open Isadora and from the Help menu choose Open Plugins Folder > TroikaTronix Actor Plugins

Copy the following three plugins from the unzipped folder into the actor plugins folder that appears:

OpenNI Tracker.izzyplug
Skeleton Decoder.izzyplug
Skeleton Visualizer.izzyplug
Restart Isadora

The plugins are now installed and ready for use

However, you'll need to close Isadora before you connect the Kinect.

Connect the Kinect via USB.

Add the OpenNI tracker actor to a new Scene

Add a Projector Actor (by connecting the depth video output to the Projector input)

Add a Skeleton Decoder (it will show you the first 3 fields, but if you want to see all the data coming in, you'll need to change the "channel" field from 3 to 15, then all 15 points with corresponding x, y & z values will open)

Connect OpenNI tracker to the Skeleton Decoder Actor via Skeleton 1 (you'll need decoder for each Skeleton if you want to track more than one body, but you'll also need to change the "max bodies" field in the tracker; it can track up to 6)

Choose Output > Show Stages or Output > Force Stage Preview to see the resulting image on the stage.

The Depth Image & Skeleton from the camera appears.

Sample Patches:

[Basic Set Up](https://drive.google.com/file/d/1kdBPaOVE-MbavlKoNNRXfMd5Kgse6IyH/view?usp=sharing)

[Silhouette Video](https://drive.google.com/file/d/1Lj6DPMssKSMOsoxpk__Kxgdsb4YJdcZG/view?usp=sharing)

[Position Change Video](https://drive.google.com/file/d/1SNqzBI2gh8JcIPNBfJXbk53-LVw2PZ1W/view?usp=sharing)

[Absolute Value Trigger](https://drive.google.com/file/d/1VtRSh1FFaquQf343D52wiFH8wMHKLzLx/view?usp=sharing)

[Distance Change Volume](https://drive.google.com/file/d/1tPc2taQ9hR4wvpWN3GqereW8Om9X7gni/view?usp=sharing)

[Hand Sound Mixer](https://drive.google.com/file/d/1guSvV6qQT5M9yT5qenZ2069t3mx7fDJh/view?usp=sharing)

[Arms Create Emoticons](https://drive.google.com/file/d/19-msmr9Lgde4A6fMrw8YjzrAbeEYipi6/view?usp=sharing)

[Voice Particle Generator](https://drive.google.com/file/d/1-oJ90BP5kJ8-g7c-4_pZKl8QzZjJC7kW/view?usp=sharing)

**//Emotibit**

[Emotibit DownloadLinks to an external site.](https://github.com/EmotiBit/ofxEmotiBit/releases/tag/v1.2.5)

[Emotibit DocumentationLinks to an external site.](https://github.com/EmotiBit/EmotiBit_Docs)

Steps:

Download Emotibit above

No install necessary - Just a folder with an Oscillator & a Data Parser

Sign onto the local DLink-075 router (user & pw provided)

If the wifi not set already on the Emotibit, you would need to take out the SD card, put it into USB card reader, then open the config file & change the user & pw to the details above

Plug in lithium battery gentle (always use white feather, not wires)

Press Reset button if you don’t see all the lights run through cycle

Open Emotibit Oscillator

Select the IP address associated with Emotibit Device from list (on the left)

Select OSC from the Output List (on the right)

Open Isadora

Check to make sure the port is set to 12345 in Preferences > Midi/Net Tab

Go to the Communication drop down & select Stream Set Up > Select OSC + check Auto Detect Input

Once the data is coming in, then renumber the ports (you’ll need these channel designations to interface with your actors)

Once data is showing in Stream Set Up, close the window

On the stage, add OSC listener for the data you want to use (or multi-listener for all and add the total number of channels)

Choose channels you want to use to control audio or video.

Add Assets (audio or video files) to the Media Library on the right.

Example Patch 1:  [Change the Sizes of the Dots Using Live Video & Sound](https://ufl.instructure.com/courses/447565/files/66308647?wrap=1)[Download Change the Sizes of the Dots Using Live Video & Sound](https://ufl.instructure.com/courses/447565/files/66308647/download?download_frd=1)

Example Patch 2: [Using Loudness to Trigger Intensity Change in Visuals](https://ufl.instructure.com/courses/447565/files/66308683?wrap=1)[Download Using Loudness to Trigger Intensity Change in Visuals](https://ufl.instructure.com/courses/447565/files/66308683/download?download_frd=1)

Challenge: Swap out the live audio with one variable from the live biophysical data, and control with the envelope

Open the Patch

Go to Input > Live Capture Setting > Select You Video Input > Select Your Sound Input (increase to 12+db)

Hit Start Live Capture

**//OpenBCI**

[Download OpenBCI GUI](https://docs.openbci.com/Software/OpenBCISoftware/GUIDocs/) for PC or Mac (scroll to the bottom of the page)

Launch the OpenBCIGUI.exe File

Start Stream (uplift corner)

Keep “Time Series” Window on the Left

Select “Power Band” Window for Upper Right (as a visual referent)

From the Bottom Right drop down select "Networking”

In the Protocol drop down on the Right inside the Networking Window select OSC from the drop down

Under Stream 1 Change Data Type to Band Power (delta, theta, alpha, beta, gamma) from the drop down. 

Keep the IP at 127.0.0.1 (means its sending data locally to your computer)

Change the Port to 12345 in Stream 1 if not already set to that

The OSC address should remain /openbci (this the command Isadora will listen for)

Toggle Filter ON

Select Start OSC Stream

Then, Open Isadora

In Isadora Preferences change the Port 12345 in the Midi/Net Tab

Save, close Isadora, Re-open

Go to Communications > Stream Set Up > Auto-Detect Input (select it)

You should see the same /openbci command

Don’t forget to renumber ports (even though there is only one apparent channel)

Create a multi-listener with 6 channels (one for each band above + an extra which I believe is an averaging feature)

And voila… simulated brainwaves should be coming in.

Now you can hook up some actors (control audio or video et al).

// Bringing into Unity:

Download extOSC package from the Asset Store

Add OSC Manager via Game Object > extOSC > OSC Manager

You'll need to define IP & Port here.

Create an Empty Game Object - OSC_Data -  (we’ll add 5 data streams to this)

Add a Component = Create a New Script - to define the Public variables - call it OSC_OpenBCI

You’ll define the 5 data steams as "public float" variables (i.e. Beta, Alpha, Gamma et al). See Script example.

Then you’ll need to add a Target by clicking the + sign.

Add another Component = Receiver Reflection. You'll need to define your OSC address here (/openbci)

Next, drag the OSC_OpenBCI Script from Inspector into Target of Receiver Reflection, then you can select any of the variables (theta, gamma et al) in the member.

You’ll also need to change the IP for the Band Power to match the Receiver in Unity.

It seems to add the aggregate, so I’ll need to figure out how to parse from the OpenBCI GUI.

# Unity Code

# TouchDesigner Operators

# Medialon Devices & Cues