The CircleCI build currently only works with amd64, since the many dependencies of Wt have not been all converted to multiarch.

To cross-compile the remaining the packages after the CircleCI job completes, we use an AWS Arm based build server.

```
sudo apt install sbuild
sudo sbuild-adduser $LOGNAME
sudo sbuild-createchroot --include=eatmydata,ccache,gnupg stretch /srv/chroot/stretch-arm64-sbuild http://deb.debian.org/debian
```
