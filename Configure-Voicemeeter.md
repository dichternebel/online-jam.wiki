The first thing you want to do is to click on **"A1"** in the upper right conner and select the **ASIO driver of your hardware audio card**. I will use my Roland OCTA-CAPTURE as you can see. Leave the "A2" and "A3" as is or remove the entries. We don't need them.

![](Assets/voicemeeter-soundcard-settings.png)

Next thing is that you want to have the virtual inputs configured. For the **"Voicemeeter VAIO"** select **"B2"** and for the **"Voicemeeter AUX"** select **"A1"**.

![](Assets/voicemeeter-input-settings.png)

In the current scenario I've selected all routings for the hardware input strips to **"B1"** in order to use my analog inputs of the hardware sound card. This setting matches the I/O setting that we will do in Ableton Live. The master sections are all in *"Normal mode"*. 

Now click on Menu -> System Settings/Options to check and tweak your sample rate and buffer size:

![](Assets/voicemeeter-system-settings.png)

In this dialog you can check if all of your devices are using the same sample rate. I changed the buffer size and sample rate of the ASIO settings from default to the values of my hardware sound card and also changed the preferred sample rate to 48kHz (what I suggested in step 0). A buffer size of 128 is the preferred setting for using Jamulus! So we are tweaking our settings to match that:

![](Assets/voicemeeter-system-settings-dialog.png)

### What have we done here? Does this work?
We now have Voicemeeter Banana set up to route the signal that comes from your DAW directly to "B2" so we are not able to hear our DAW at the moment.
So yes, this is working as expected. And no, we don't hear a f**** thing yet.

The only signal that is currently going to your hardware audio device is the AUX channel. And you might guess already: That will come from Jamulus in the next step...

-> [Configure Jamulus Client](Configure-Jamulus-Client)