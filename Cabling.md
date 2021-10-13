# Ready-made module (i.e. "NiRen" labelled)
Refer to [can_processor.h Line #10](https://github.com/Neuroquila-n8fall/JunkersControl/blob/5a476f19802a7795b31d9acf4021a6e28a0f910e/include/can_processor.h#L10) to find out which GPIO goes to which pin on the module.
If you're following the unmodified code, you are good to go using this schematic:
![CAN Bus Module Wiring](https://user-images.githubusercontent.com/29146258/137075795-a9c5e01f-9ddf-4203-a29c-7b05e5d6d603.png)

# CAN Interface BM1
To install this module and make a connection to the controller of the heating itself you have to remove the cover and gain access to the delicate parts. I strongly recommend asking a qualified technician for this task.
See:
[A word of warning](https://github.com/Neuroquila-n8fall/JunkersControl#a-word-of-warning)

If you have access to the bus wiring, for example via the room controller on the wall, you can proceed connecting the CAN-wires to your board.

The Pinout of the BM1 interface and room controller is as follows:
* 1 - 17..24VDC
* 2 - CAN High
* 4 - GND
* 6 - CAN Low

![BM1 and TA Wiring Diagram](https://user-images.githubusercontent.com/29146258/137072572-fa2e0a3c-fa75-4a0b-9302-d9e57d92a190.png)