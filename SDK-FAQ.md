This is the FAQ for the CBA-FD SDK. Please note it targets C/C++ language, but using the interface library is similar in most programming languages. Please note that every function may return an error code which is defined in the SDK. The following examples do not verify status codes due to reasons of simplicity.

***
TOC
***

# How to get a list of connected devices?

Calling function `enumDevices` allocates memory containing the list of devices. This memory location is valid until `enumDevices` is called again, which will reallocate memory at a different position. The memory stays allocated/valid until the interface library is unloaded. The serial number returned is a \0 terminated string which is required for opening a device.

    static int32_t printInterfaces()
    {
        mba_device_t* device_list = nullptr;
        int32_t numDevices = enumDevices(&device_list);

        for (int32_t i = 0; i < numDevices; i++)
        {
            std::cout << "Microchip CAN Bus Analyzer ("
                      << reinterpret_cast<char*>(device_list[i].serial.octet)
                      << ")" << std::endl;

        }

        return numDevices;
    }

***

# How to open a device?

First of all it's recommended to register a callback with the library to receive all status codes and messages before opening any device. Currently we support only a single callback which combines messages for different devices, busses, status codes etc.

    void userCallback(const mba_message_t* message, void* user_data)
    {
        ...
    }

    registerCallback(userCallback, 0);

Now the device can be opened.

    mba_handle_t* mba_device = nullptr;
    if (E_OK == openDevice(&mba_device, &serial))
    {
        // Do something
        // ...

        // Cleanup when done
        closeDevice(mba_device);
    }

If you forget to close the device after being done, it prevents accessing it until the interface library is unloaded, as this causes an implicit cleanup.

***

# How to initialize the CAN bus?

After the device has been opened it's required to configure the different bus instance that shall be used. For example CAN_BUS0 would be initialized the following way:

    // When a device is opened, there still can be settings applied from a previous session => reset the bus instance
    CAN_Reset(mba_device, CAN_BUS_0);

    // Set the bitrate for nominal and data speed. Even if CAN-FD is not used, you still have to specify a proper value as indicated in the SDK header.
    CAN_SetSpeed(mba_device, CAN_BUS_0, 500, 2000);

    // Set the operation modes.
    CAN_SetMode(mba_device, CAN_BUS_0, CAN_MODE_FDISO, CAN_TESTMODE_NORMAL, 0);

If the device is configured to `CAN_MODE_CLASSIC` no FD frames can be sent or received. By setting it to `CAN_MODE_FDISO` both classic and FD frames can be received. When transmitting a frame it can be decided if it shall be sent as classic or FD frame on individually.

***

# How set a non standard bit-rate or modify the sample point

As an advanced topic please have a look at the SDK function `CAN_SetBitTiming`. The description of the settings can be retrieved from [ATSAMV71 datasheet](https://www.microchip.com/en-us/product/ATSAMV71Q21#document-table). The clock rate of the CAN peripheral is 40MHz.