Excellent documentation based on this [page](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-mac-osx)

Convert the .iso to a .img file:
`hdiutil convert -format UDRW -o ~/path/to/target.img ~/path/to/ubuntu.iso`

Run `diskutil list`

Run `diskutil unmountDisk /dev/diskN` to unmount the USB drive.

Run `sudo dd if=/path/to/downloaded.img of=/dev/rdiskN bs=1m` to copy the .img file to the USB drive.