The CircleCI build currently only works with amd64, since the many dependencies of Wt have not been all converted to multiarch.

To cross-compile the remaining the packages after the CircleCI job completes, we use an AWS Arm based build server.

Initial setup:
```
sudo apt install sbuild
sudo sbuild-adduser $LOGNAME
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg --arch arm64 stretch /srv/chroot/stretch-arm64-sbuild http://deb.debian.org/debian
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg --arch armhf stretch /srv/chroot/stretch-armhf-sbuild http://deb.debian.org/debian

for DISTRO in bionic xenial; do
for ARCH in arm64 armhf; do
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg --arch $ARCH $DISTRO /srv/chroot/${DISTRO}-${ARCH}-sbuild http://ports.ubuntu.com/ubuntu-ports/ --components=main,restricted,universe,multiverse --extra-repository="deb http://ports.ubuntu.com/ubuntu-ports/ ${DISTRO}-updates main restricted universe multiverse" --extra-repository="deb http://ports.ubuntu.com/ubuntu-ports/ ${DISTRO}-security main restricted universe multiverse" 
done
done
```
Log-in and add to /etc/apt/sources.list:
```
bionic-updates
bionic-security
```

Mount build dir as tmpfs (add to /etc/fstab)
```
none    /var/lib/schroot/union/overlay  tmpfs   size=3000M,uid=root,gid=root,mode=0750 0 0
```

Get source
```
apt-get source witty/bionic
apt-get source witty/xenial

```

Build
```
sbuild --arch=arm64 -d bionic witty_3.3.12+dfsg-3~ubuntu18.04.1.dsc
```

