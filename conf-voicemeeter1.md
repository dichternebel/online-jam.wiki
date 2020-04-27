## Configure Voicemeeter for your DAW only

Please take a close look at this screenshot since it has to be exactly the same on your site:
![](Assets/conf-voicemeeter.jpg)

The first thing you want to do is to click on **"A1"** in the upper right conner and select the **ASIO driver of your hardware audio card**. Mine is an Roland OCTA-CAPTURE as you can see. Leave the "A2" and "A3" as is or remove the entries. We don't need them.

Next thing is that you want to have the virtual inputs configured. For the **"Voicemeeter VAIO"** only select **"B2"** and for the **"Voicemeeter AUX"** only select **"A1"**.

In the current scenario I've deselected all routings for the hardware input strips and the master sections are all in *"Normal mode"*. I did not tweak any of the settings at the *"Menu"* dialog.

### What have we done here? Does this work?
We now have Voicemeeter Banana set up to route the signal that comes from your DAW directly to "B2" so we are not able to hear our DAW at the moment.
So yes,that is working as expected. And no, we don't hear a f**** thing yet.
The only signal that is currently going to your hardware audio device is the AUX channel. And you might already guess that: That will come from Jamulus in the next step...

-> [Configure Jamulus Client](conf-jamulus.md)
