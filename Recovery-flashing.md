The first time the CBA-FD is plugged into your Windows PC, it should request the driver (e.g. unpack APGDT006-driver-Oct2023.zip) to be installed. We had reports that some devices were actually showing up as USB-CDC serial port.

This can happen for two reasons. You have received an unflashed CBA-FD, in this case please provide us your serial number as it indicates trouble with our manufacturing partner. Or you have shorted the erase pin on your CBA-FD, resetting ATSAMV71 MCU back to it's factory settings.

In both cases please find the recovery flasher from https://github.com/MicrochipTech/CBA-FD/releases/tag/1.3.1 and follow the next steps:

1. Retrieve the COM port assigned in your device manager (e.g. COM9)
2. Unpack the flasher into a new folder, open a console window and change the path to your new folder
3. Execute "samba_bootloader_flasher.cmd COM<x> app". It's important that COM needs to be uppercase and your port number is inserted. Also add app to flash the application, otherwise it will only flash the CBA bootloader.
4. If the flash goes correctly, it should display:
`Signature written!`
`Success`
`Flash complete - success`
5. If the flash did not go correctly, it's most likely due to the CBA-FD driver not being installed. As soon as the bootloader has been flashed, the CBA-FD will enumerate as "MBABootloader". This bootloader requires to install the same driver as mentioned above!
6. After installing the driver, you now can simply call "bootldr_flasher MBA.bin".

If you still encounter troubles, please use the github ticket system to raise awareness.


