## Install Putty & VNC Viewer

[Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/) is free software that allows you to connect to remote computers. You can download it from [here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html). Install it on your computer.

[VNC Viewer](https://www.realvnc.com/) is free software that allows you to visualise your connection to a remote computer. So instead of simply having a [command line interface](https://en.wikipedia.org/wiki/Command-line_interface) you can have a [graphical user interface (GUI)](https://en.wikipedia.org/wiki/Graphical_user_interface). You can download it from [here](https://www.realvnc.com/download/viewer/). You'll have to fill in a bunch of information about yourself. Don't worry - I've never received any spam from them, and it is a pretty kick ass free piece of software! Once downloaded, install VNC Viewer on your computer.

## Connect to iron

```iron``` is the BCNI's gateway computer. You shouldn't be doing any processing on it, but you can connect to it and from there to whichever of the six (at time of writing) bcni processing computers you'd like.

* **Open Putty** and type: ```<CRSid>@bcni.psychol.cam.ac.uk``` in the ```Host Name``` box.

  For example, Kirstie would type ```kw401@bcni.psychol.cam.ac.uk``` in that box

* **Save this information** as a ```Saved Session``` called (eg) ```bcni```.

* **Click** ```Open```

* You may be asked to accept a certificate and trust this host. Go ahead and **click** ```Yes```. The BCNI is trustworthy. You should only see this pop up box when you're first setting up your connection through Putty.

* In the window that pops open, **enter your password**.

_Note that linux systems don't show how many characters you have typed as your password! So although it looks like nothing is being entered, don't worry, what you type is being recorded. Just type it all in then press enter._

## Connect to your favourite BCNI unit

There are six BCNI computers: ```bcni11```, ```bcni12```, ```bcni13```, ```bcni14```, ```bcni15```, ```bcni16```. For all the examples given here I'm going to use ```bcni14``` as an arbitrary decision, but you can choose any of these six.

_At the time of writing this is not actually true: ```bcni13-16``` have been upgraded but ```bcni11``` and ```bcni12``` have not. So actually, it would be best to pick one of ```bcni13-16``` rather than the old versions. At some point the other two will be upgraded and then I'll try to remember to remove this notice!_

* **Connect to the bcni unit** from inside the terminal window that you've opened in the previous step by typing ```ssh bcni14```.

* **Enter your password** when asked.

Boom, you're done. You're now connected to ```bcni14```.

## Set up a VNC server session

VNC stands for [Virtual Network Computing](https://en.wikipedia.org/wiki/Virtual_Network_Computing) and if we have a session active we are able to interact with the remote computer (```bcni14```) in more complex ways than just by typing commands into the command line.

* First, **check to see if you have any VNC server sessions running** already by typing ```vncserver -list```

* If you already have a VNC server session running then **write down the display number**, which will be at the end of the address that looks like ```bcni14.psychol.cam.ac.uk:13``` and will start with a colon (`:`) followed by a two digit number between 1 and 20 (approx). (In this example it's ```:13```.)

* If you don't have a VNC server session running then **start a VNC server session** by typing ```vncserver -depth 24 -geometry 1550x1050```.

_Note that the geometry here is the width and depth of the screen that you'll connect to. You should fiddle around with those numbers in order to get the best size of window for your computer. For example ```1550x1050``` works well for my desktop but ```1550x800``` works better for my laptop. Pick the right geometry for you and use that one. (See the note on how to kill VNC server sessions below.)_

* Now if you type ```vncserver -list``` you'll **get your VNC server session number** as described above.

If you want to kill the vncserver session (maybe because it's acting up or because you want to change the geometry etc) then you can type ```vncserver -kill :13``` (but remembering to replace ```:13``` with your session number). Then you can start the process again, maybe on a different bcni machine (eg: ```bcni15``` rather than ```bcni14```) or with a different geometry or maybe just keeping everything the same but letting the system have a fresh start at the connection (basically just turning it off and then turning it back on again.)

## Tunneling from Putty to your VNC session

This sounds complicated but it really isn't a big deal. Basically this is going to allow you to automatically connect to your VNC session whenever you log in to Putty. The most important step is to **save** the information about your vnc session in Putty so you don't have to go through setting it up every time.

* **Close** Putty.

* **Open** Putty and **load** your saved ```bcni``` session.

* **Look down** the left hand column until you see an option called ```SSH```. Click the ```+``` sign and then click ```Tunnels```.

* **Enter your VNC session information** by typing ```5901``` in the ```Source port``` box and ```bcni14:5913``` in the ```Destination``` box. Remembering of course to replace ```bcni14``` with the bcni computer that you've connected to (eg: ```bcni15```) and ```13``` with **_your_** vnc session number, which we wrote down in the previous section.

* **Add** that information by clicking ```Add```

* **Scroll back up** the left hand menu and click on ```Session```. 

* **Save this information** by clicking ```Save``` next to your saved session.

* **Connect to iron again** by clicking ```Open``` and enter your password as before.

## Open your VNC session

We're now ready to actually open our VNC session.

* **Open** ```VNC viewer``` and enter ```localhost:01``` in the ```VNC Server``` box. If it's already in the box you don't have to re-type it.

* **Connect** to the VNC session by clicking ```Connect```.

Boom, you're done! You can now interact as though you were actually sitting at the bcni computer.

## Some important notes

1. You don't need to do anything with your Putty terminal when you're connected through VNC viewere but it's important that you don't close the window as that will close the tunnel you just created!

2. If "the BCNI goes down" that can some times mean your VNC server sessions are terminated. If that's the case you'll have to follow the instructions here to create a new one. Once a session is terminated you should *remove* the information that relates to it from the ```Tunneling``` section of your Putty session and then add in the *new* information. Unless you're an advanced user you shouldn't have more than one set of information saved under ```Forwarded ports``` at any one time.

