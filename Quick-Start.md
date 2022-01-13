A step by step guide to go from BOM to a working Tonio using from pre-built images.

# Bring the Hardware together

You can use one of our [Reference Assemblies](https://github.com/comick/tonio/wiki/Reference-Assembly) for supported boards.

# SD card setup

Navigate to [CI Builds](https://github.com/comick/tonio/actions) and grab the image artifacts for your supported board.

Extract the artifcts into some folder and from there, using a terminal, run:

`$ ./flash.sh sdcard.img /dev/sdX`

where `X` is the letter identifying you SD card block device, e.g.: `/dev/sdb`.

> NOTE: The script will also expand the data partition to its max possible extent. Just make sure `fatresize` and `parted` commands are in path.

# Boot you brand new Tonio

Plug the SD card into your board and switch it on: after a few seconds, the wireless network `tonio` should be around.

Connect to it using the default password `toniocartonio` and point your browser to [192.168.10.1](192.168.10.1).

Follow the instructions for first time setup (not available until https://github.com/comick/tonio/issues/4 is done) and enjoy Tonio!
