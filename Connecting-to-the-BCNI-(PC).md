# Connecting to the BCNI from your PC (laptop or desktop)

## Install Putty & VNC Viewer

[Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/) is free software that allows you to connect to remote computers. You can download it from [here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html). Install it on your computer.

[VNC Viewer](https://www.realvnc.com/) is free software that allows you to visualise your connection to a remote computer. So instead of simply having a [command line interface](https://en.wikipedia.org/wiki/Command-line_interface) you can have a [graphical user interface (GUI)](https://en.wikipedia.org/wiki/Graphical_user_interface). You can download it from [here](https://www.realvnc.com/download/viewer/). Install it on your computer.

## Connect to iron

```iron``` is the BCNI's gateway computer. You shouldn't be doing any processing on it, but you can connect to it and from there to whichever of the six (at time of writing) bcni processing computers you'd like.

* **Open Putty** and type: ```<CRSid>@bcni.psychol.cam.ac.uk``` in the ```Host Name``` box.

  For example, Kirstie would type ```kw401@bcni.psychol.cam.ac.uk``` in that box

* **Save this information** as a ```Saved Session``` called (eg) ```bcni```.

* **Click** ```Open```

* In the window that pops open, **enter your password**.

_Note that linux systems don't show how many characters you have typed as your password! So although it looks like nothing is being entered, don't worry, what you type is being recorded. Just type it all in then press enter._

## Connect to your favourite BCNI unit

There are six BCNI computers: ```bcni11```, ```bcni12```, ```bcni13```, ```bcni14```, ```bcni15```, ```bcni16```. For all the examples given here I'm going to use ```bcni14``` as an arbitrary decision, but you can choose any of these six.

_At the time of writing this is not actually true: ```bcni13-16``` have been upgraded but ```bcni11``` and ```bcni12``` have not. So actually, it would be best to pick one of ```bcni13-16``` rather than the old versions. At some point the other two will be upgraded and then I'll try to remember to remove this notice!_

* From inside the terminal window that you've opened in the previous step type ```ssh bcni14``` and enter your password when asked.

Boom, you're done. You're now connected to ```bcni14```.

## Set up a VNC server session

VNC stands for [Virtual Network Computing](https://en.wikipedia.org/wiki/Virtual_Network_Computing) and if we have a session active we are able to interact with the remote computer (```bcni14```) in more complex ways than just by typing commands into the command line.

