## Prepare Docker container

Configure binfmt support.

```
$ docker run --rm --privileged multiarch/qemu-user-static:register --reset --credential yes
```

After the container shuts down, all is prepared for us to start the build container.

```
$ docker run -it -u build -w /home/build blackthrow/alpine-devel:aarch64 /bin/sh
```

You should now be seeing command line prompt.

## Prepare build environment

_This section follows instructions from [wiki](https://wiki.alpinelinux.org/wiki/How_to_make_a_custom_ISO_image_with_mkimage). If stuck, make sure to read the instructions there._

Bootable image is built using customized mkimage script. The script is a part of aports repository. Start by cloning the forked version.

```
$ git clone https://github.com/blackthrow/aports -b blackthrow-devel
```

The repository is rather large so be patient while it's being cloned. After the cloning is done, change to the new directory.

```
$ cd aports/scripts/
```

Run the helper script. This will generate a .tar.gz file in the same directory.

```
$ sh ./blackthrow_build.sh
```

Optionally you may want to customize which version of Alpine Linux to base the image on.

```
$ ALPINE_VERSION=v3.8 sh ./blackthrow_build.sh
```