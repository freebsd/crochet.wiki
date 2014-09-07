Why can't I log in with ssh?
-------------

The default install of FreeBSD doesn't allow root to log in over ssh.  You have two options

* If your platform has a serial console, log into the console using a serial cable and create yourself a user other than root.

* You can use [option User](https://github.com/kientzle/crochet-freebsd/tree/master/option/User) in your Crochet configuration file to create a non-root user than can log in over ssh.

Why does nothing show up on my HDMI or VGA monitor?
-------------

Not every platform supports HDMI or VGA yet.  Most platforms support RS-232.

Where can I get ports/packages?
-------------

You can get a copy of the FreeBSD ports tree with the following commands (as root):
```
 portsnap fetch
 portsnap extract
```

You can browse the FreeBSD port collection at http://ftp.freebsd.org/pub/FreeBSD/ports/.

The FreeBSD project currently only provides pre-compiled packages for i386 and amd64 platforms.  Various people are trying to find efficient ways to provide pre-compiled packages for ARM and other platforms.

