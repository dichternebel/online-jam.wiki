### This step is crucial!

If you skip this you might not be able to select your sound card in Voicemeeter Banana! So read carefully:

Please make sure that all involved sound devices are set to use the same sample rate. Ma advice is to go for **48kHz/16Bit** on all of your devices! Please double-check. If one of them is like 44.1kHz it won't work. If one of them is set to 24Bit it might work, but I had issues.
Ceck all inputs and outputs your gonna use having the same settings!

Also change your buffer size to **128 samples** since this is also the preferred setting in Jamulus.

If you have a descent sound card open your ASIO driver settings and change settings like this:

![](Assets/ASIO-driver-settings.png)

You should also change your system sound card settings if you want to try it with your on-board sound, e.g. Realtek ASIO:

![](Assets/win-sound-settings.png)

Of course it's your decision to use another default setting but this tutorial is dealing with 16Bit/48kHz which should be more than enough for our purpose of jamming online.

-> [Configure Voicemeeter](Configure-Voicemeeter)