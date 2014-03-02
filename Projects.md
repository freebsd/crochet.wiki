
PROJECTS
------------

There are still plenty of ways this script could
be improved:

* More boards.  Crochet should be able to support any board for
  which the FreeBSD source tree can build a working kernel.
  The hardest part is working out the various boot pieces required.
  Look at board/NewBoardExample for explanations for adding support
  for a new board.

* Out-of-tree kernel configuration.  Right now, these scripts assume
  kernel configuration files are in the FreeBSD source tree.  I don't
  think config(8) requires this; it would be nice to be able to
  include a tweaked kernel configuration as part of a board
  definition.

* Package Installation.  Pkgng packages can be installed using
    option PackageInit <repository>
    option Package <name>
  assuming you have a suitable pkgng repository.  Cross-installs
  mostly work; there are a few minor bugs in the pkgng tools that
  are being actively worked on.

  It should be possible to support pkg_add for same-architecture
  installs, though this requires tricky chroot games to get right.

* Swap.  The script should allow you to specify a swap size and
  automatically adjust the disk layout accordingly.  For now, we
  support creating swap files in the FreeBSD partition, which is easy
  and seems to work well enough.

* Support for read-only root and other more complex partitioning
  approaches.

* NanoBSD-style split-partition support.  Ideally, this would be a
  "mix in" capability that users could request with any board.

* Improved support for virtual environments.  The VMWare-guest option
  demonstrates how to do this.  It should be relatively
  straightforward to add support for directly building Parallels,
  VirtualBox, or standard OVF VM images.
