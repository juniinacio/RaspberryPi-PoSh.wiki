This module contains some useful classes that can assist you with creating Kodi disk images for your Raspberry Pi.

Follow below steps to manually create a disk image containing LibreELEC.

```powershell
# First we need to make the classes in the module available in the current PowerShell session.
using module RaspberryPi-PoSh

# Create a 4gb disk image using DD
[Utility]::DD('/dev/zero', '/home/ubuntu/images/SD-4gb.img', 1048576, 4gb/1048576)

# Get next free loopback device
$devicePath = [Losetup]::Lookup()

# Attach image to loopback device
[Losetup]::Attach($devicePath, '/home/ubuntu/images/SD-4gb.img')

# Install LibreELEC into the image
Install-LibreELEC -SDDevicePath $devicePath -FilePath '/home/ubuntu/downloads/LibreELEC-RPi2.arm-7.0.3.tar'

# Detach image from loopback device
[Losetup]::Detach($devicePath)
```