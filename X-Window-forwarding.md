# X Window forwarding to securely run graphical applications 

## Overview
The X Window System (also known as `X11`, or just `X`) is a software package and network protocol that lets you interact locally, using your personal computer's display, mouse, and keyboard, with the graphical user interface (GUI) of an application running on a remote networked computer.

You can use X forwarding in an SSH session on your personal computer to securely run graphical applications (X clients) installed on remote systems

## Requirements

* For X forwarding in SSH to work, your personal computer must be running an X server program. The X server program manages the interaction between the remote application (the X client) and your computer's hardware.

* Most Linux distributions have the X server installed, but if your personal computer is running Windows or macOS, you will most likely need to install and run an X server application. For example:

+ For Windows, download and install Xming. For X forwarding to work, you'll need to start Xming before connecting to the remote system with your SSH client (for example, PuTTY).

+ For macOS, download and install `XQuartz`. For X forwarding to work, you'll need to start `XQuartz` before making an SSH connection to the remote system. Once XQuartz launches, you can use X forwarding with SSH from the Terminal or from the `xterm` application in `XQuartz`.

### Additionally, your personal computer's SSH terminal application must have X11 forwarding enabled:

* In Linux, the SSH terminal supports X forwarding by default.
* In macOS, you may need to edit your ssh_config file (typically found at `/etc/ssh/ssh_config` or `~/.ssh/config`) if you have trouble using X forwarding. If ssh_config includes `#X11Forwarding no` (or just `X11Forwarding no`), uncomment out the line (remove the leading `#`), and change it to `X11Forwarding yes`.
* In PuTTY for Windows, you can enable X forwarding in new or saved SSH sessions by selecting Enable X11 forwarding in the `PuTTY Configuration` window (`Connection > SSH > X11`).

**NOTE:** The remote computer's SSH application must be configured to accept X server connections.


## Use SSH with X forwarding

### Linux or macOS
* To use SSH with X forwarding on your Linux or macOS personal computer to run an X client application installed on a remote system
* Verify connection using `xclock`: If X forwarding is working, the `xclock` graphical clock will appear on your personal computer's desktop.

### PuTTY for Windows

* To use SSH with X forwarding in PuTTY for Windows: Launch your X server application (for example, Xming).
* Make sure your connection settings for the remote system have Enable X11 forwarding selected; in the "PuTTY Configuration" window, see `Connection > SSH > X11`.
* Verify connection using `xclock`: If X forwarding is working, the `xclock` graphical clock will appear on your personal computer's desktop.

