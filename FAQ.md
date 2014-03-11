Why can't I log in with ssh?
-------------

The default install of FreeBSD doesn't allow root to log in.  You have two options

* If your platform has a serial console, log into the console using a serial cable and create yourself a user other than root.

* If you are building images yourself, there is an option [here](https://github.com/kientzle/crochet-freebsd/tree/master/option/User) which you can add to the build, which will create you a non-root user than can log in over ssh.

Why does nothing show up on my HDMI or VGA monitor?
-------------

Not every platform supports HDMI or VGA yet.  Most platforms support RS-232.

Where can I get packages?
-------------

FreeBSD packages are [here](http://ftp.freebsd.org/pub/FreeBSD/ports/).

