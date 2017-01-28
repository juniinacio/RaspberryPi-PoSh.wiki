This module contains some useful classes that can assist you with creating disk images for your Raspberry Pi.

Follow below steps to manually create a disk image containing for example LibreELEC.
```powershell
# make classes in module available in session
using module RaspberryPi-PoSh

# create 4gb disk image
[DD]::Copy('/dev/zero', '/home/ubuntu/images/SD-4gb.img', 1048576, 4gb/1048576)

# get free loop device
$devicePath = [Losetup]::Lookup()

# attach image to loop device
[Losetup]::Associate($devicePath, '/home/ubuntu/images/SD-4gb.img')

# install LibreELEC
Install-LibreELEC -SDDevicePath $devicePath -FilePath '/home/ubuntu/downloads/LibreELEC-RPi2.arm-7.0.3.tar'

# detach loop device
[Losetup]::Disassociate($devicePath)

# write image to SD (optional)
[DD]::Copy('/home/ubuntu/images/SD-4gb.img', '/dev/mmcblk0', 4mb)
```
That's all Folks!