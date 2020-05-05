
Final part! I swear...

Now open JamTaba! It will scan your VST-Plugins and that might take some time. After that open the Preferences dialog and do the following settings on Audio tab:

![](Assets/conf-asio-link-pro-jamtaba-1.png)

Click "ok" to close the dialog.

Now choose your input channels by clicking on "no input":

![](Assets/conf-asio-link-pro-jamtaba-3.png)

And select Stereo -> LinkIn1 [1+2]

![](Assets/conf-asio-link-pro-jamtaba-2.png)

By doing so you have correctly selected Channel 5+6! Strange, eh? Who cares!? ;-)

![](Assets/conf-asio-link-pro-jamtaba-4.png)

And you might already guess: There is another instance of ASIO Link Pro now and we have to configure that as well by opening it using the Windows System Tray:
![](Assets/win-system-tray-jamtaba.png)

First delete all existing routings. The only setting we want to set is the LOOPER IN 5/6:

![](Assets/conf-asio-link-pro-jamtaba-5.png)

And again as a matrix:

![](Assets/conf-asio-link-pro-jamtaba-6.png)

Now save this setting. I named it "ASIO JamTaba": [ASIO-JamTaba.OAS](Configs/ASIO-JamTaba.OAS "Link to config file")

If everything went smooth you should now have configured three instances of ASIO Link Pro and they are still running as background processes. Now play some tunes and you should hear them and also see a signal in JamTaba's VU-Meter.

This is what we configured:

![](Assets/jamtaba-resulting-setup.png)

And this is what we get:

![](Assets/jamtaba-vu-meter.png)

And believe it or not! That was that! Done! Ready to jam! ^^

*"Und alle so yeeeaahhh!"*