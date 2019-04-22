The CircleCI build currently only works with amd64, since the many dependencies of Wt have not been all converted to multiarch.

To cross-compile the remaining the packages after the CircleCI job completes, we use an AWS Arm based build server.

Initial setup:
```
sudo apt install sbuild
sudo sbuild-adduser $LOGNAME
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg --arch arm64 stretch /srv/chroot/stretch-arm64-sbuild http://deb.debian.org/debian
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg --arch armhf stretch /srv/chroot/stretch-armhf-sbuild http://deb.debian.org/debian
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg --arch arm64 bionic /srv/chroot/bionic-armhf-sbuild http://ports.ubuntu.com/
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg --arch armhf bionic /srv/chroot/bionic-armhf-sbuild http://ports.ubuntu.com/
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg --arch arm64 xenial /srv/chroot/bionic-armhf-sbuild http://ports.ubuntu.com/
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg --arch armhf xenial /srv/chroot/bionic-armhf-sbuild http://ports.ubuntu.com/
```
