https://www.binarytides.com/remote-ubuntu-desktop-via-vnc/



its name is vnc4server while previous named as vino-server.

1.first install the server:

sudo apt-get install vnc4server

2.then close original vino service:

just open remote desktop sharing and uncheck the first checkbox "Sharing"-->"Alloow other users to view your desktop"

3.config an login passwrod by typing:

vncpassword

no "sudo" is needed

4.start vnc service:

vncserver -geometry 1920×1280 -alwaysshared :1

-geometry indicates the screen definations, here is 1920*1280, the "*" is "x" but not the operator multiple

-alwaysshared allows more than one user to login to one desktop

:1 is just the id you named for this remote desktop, you can use <ip>:1 to connect to this desktop

after the service started, an ".vnc" folder would be generated under current user directory:

/home/<bob>/.vnc/

modify xstartup file under this folder:

mark the line "twm &" with "#",

and add gnome-session &

save and exit.

5. try to connect to the VNC server by VNCViewer or others
