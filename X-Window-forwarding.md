# Securely run graphical applications remotely 

The [X Window System](https://en.wikipedia.org/wiki/X_Window_System) (also known as `X11`, or just `X`) is a software package and network protocol that lets you interact locally, using your personal computer's display, mouse, and keyboard, with the graphical user interface (GUI) of an application running on a remote networked computer.

You can use X forwarding in an SSH session on your personal computer to securely run graphical applications (X clients) installed on remote systems

## Requirements

For X forwarding in SSH to work, your personal computer must be running an X server program. The X server program manages the interaction between the remote application (the X client) and your computer's hardware.

### Linux

Most Linux distributions have the X server installed, but if your personal computer is running Windows or macOS, you will most likely need to install and run an X server application.

### Windows

* Download and install [Xming](https://en.wikipedia.org/wiki/Xming). 
    + For X forwarding to work, you'll need to start `Xming` before connecting to the remote system with your SSH client
    + Use [PuTTY](https://en.wikipedia.org/wiki/PuTTY) terminal
    + In PuTTY, you can enable X forwarding in new or saved SSH sessions by selecting Enable X11 forwarding in the `PuTTY Configuration` window (`Connection > SSH > X11`).

### macOS
* Download and install [XQuartz](https://www.xquartz.org) 
    + For X forwarding to work, you'll need to start `XQuartz` before making an SSH connection to the remote system 
    + Once XQuartz launches, you can use X forwarding with SSH from the Terminal or from the `xterm` application in `XQuartz`
    + You may need to edit your `ssh_config` file, found at `/etc/ssh/ssh_config` or `~/.ssh/config`
    + If `ssh_config` includes `#X11Forwarding no` / `X11Forwarding no`, remove the leading `#`, and/or change to `X11Forwarding yes`

**NOTE:** The remote computer's SSH application must be configured to accept X server connections.


## Use SSH with X forwarding

### Linux or macOS

* Use `SSH` with `X forwarding` on your Linux or macOS personal computer to run an X client application installed on a remote system

```
ssh -X {USER_NAME}@{REMOTE_SERVER_ADDRESS} -p {22/PORT_NUMBER}
```

* Verify connection using `xclock`
    + If X forwarding is working, the `xclock` graphical clock will appear on your personal computer's desktop

```
xclock
```

### PuTTY for Windows

* To use SSH with X forwarding in PuTTY for Windows: 
    + Launch your X server application (for example, Xming)

* Make sure your connection settings for the remote system have Enable X11 forwarding selected; in the "PuTTY Configuration" window
    + see `Connection > SSH > X11`

* Verify connection using `xclock`
    + If X forwarding is working, the `xclock` graphical clock will appear on your personal computer's desktop

```
xclock
```

