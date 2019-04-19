The CircleCI build currently only works with amd64, since the many dependencies of Wt have not been all converted to multiarch.

To cross-compile the remaining the packages after the CircleCI job completes, we use pbuilder-dist manually:
```
apt-get source witty
```

Create pbuilder chroots if they don't exist
```
for arch in armhf arm64; do for distro in xenial bionic stretch; do pbuilder-dist $distro $arch create; done; done
```
