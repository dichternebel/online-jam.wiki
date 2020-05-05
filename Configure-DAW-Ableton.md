**Attention:** This will change the global settings in Ableton Live. You should note your current settings somehow in order to switch back later.

In your DAW you will change your audio device to the newly installed virtual device that came with the installation of ASIO Link Pro.

Go to your settings dialog and select Audio.
The driver type should be already set to ASIO.
Now for the Audio Device you have to choose *"**ASIO Link Pro**"*:

![](Assets/conf-ableton-audio-device-alp.png)

The input settings are optional and also depend on your hardware. If you do not use any analog inputs you may also disable them completely.

**Important:** In my case, I'm using my audio device stereo outputs 1/2 with my headphones and since I don't want to hear DAW's direct signal, I disabled them in Ableton Live. I use 3/4 as my master output and 5/6 as CUE out. That might be different on your site but I think you got the point.

![](Assets/conf-ableton-audio-output-alp.png)

Configure Ableton Live like this in order to make this work:

![](Assets/conf-ableton-master-cue.png)

In the meantime we will find another ASIO Link Pro config instance in the Windows System Tray that was instantiated when we chose the ASIO driver in Ableton Live. Open it and enable **Route to ASIO IN**:

![](Assets/conf-asio-link-pro-ableton-1.png)

Now disable all existing routes like before and you're done!

If you have inputs configured you want to route all your hardware inputs directly to the host in mix.
I have configured 4 inputs and my settings look like this:

![](Assets/conf-asio-link-pro-ableton-2.png)

Which is done by the following matrix settings for ASIO DRIVER IN 'IN-MIX':

![](Assets/conf-asio-link-pro-ableton-3.png)

Now save the settings! I named it "ASIO Ableton".

That was part two and it's still fun, isn't it!? Arggggggghhhh...