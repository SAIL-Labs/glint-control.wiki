## Kobol access for controlling Suruga-Seiki stages

The controller can be connected to Kobol via the long USB extension cable. When connected and power on, the controller should show up as `/dev/serial/by-id/XXXX`.

Kobol can be accessed via ssh by

    ssh -Y glint@kobol.research.sydney.edu.au

password: `dark`

It can be accessed via VNC at `kobol.research.sydney.edu.au:2` as long as the VNC server is running. It should be running, unless the machine was rebooted, suffered a power outage, etc. If you need to start it, ssh to kobol and then type

    vncserver -geometry 1920x1080 --localhost no :2

To talk to the stages manually, CoolTerm is installed. Just type `coolterm` from the command line. Anaconda is installed and when you log in you should find yourself in the `base` environment.

