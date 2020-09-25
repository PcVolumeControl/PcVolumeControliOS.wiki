# Setup
Setup consists of two simple steps. Set up the server application on the PC and leave it running, then open this iOS client and connect to the server.

## Server
Download and install the server application from our Github releases section.

[download here](https://github.com/PcVolumeControl/PcVolumeControlWindows/releases/latest)

The server will show your PC's IP address on your local network. Note the IP address so you can use it to connect from the client.


## Client App
Grab this app from the App Store and open. Search for 'PCVolumeControl'. Punch in the IP address of your server and the port it is listening on. The default port is 3000 and you probably will not have to change it, unless you're using TCP port 3000 for something else on your PC. Hit connect and you should see a bunch of volume sliders appear.

## FAQ
+ *I found a bug. What do I do?*
	+ Please [create a new issue](https://github.com/PcVolumeControl/PcVolumeControliOS/issues) in our bug tracker and we will try and address your findings shortly. If you found a bug with the PC server application, [file a bug in their bug tracker](https://github.com/PcVolumeControl/PcVolumeControlWindows/issues) instead.

+ *Can I contribute to make this app better?*
	+ **Yes you can!** Just clone this repo, make your changes, and submit a pull request against this repo. I suggest making a branch off the *dev* branch and making the change. Feature and bugfix branches will be merged into the *dev* branch for testing before release. Make sure to test your changes before submitting the pull request!

+ *Why doesn't the server use authentication for clients?*
	+ This is something on the roadmap. Allowing anyone to connect to TCP port 3000 on the server is a bit silly. We know about it and will eventually address it.

+ *Why not use HTTP/REST?*
	+ This was a decision by the developer of the server application when writing the communication protocol for this client/server app. We just wanted to keep it simple.

+ *I want to make my own iOS client. Can I do that?*
    + Yeah, you *could* do that, but it's probably easier to contribute to this one. Are there features we're missing?

# Privacy

This application does not store any user data outside the device it is being run on.