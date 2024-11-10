# Description
This section shows a practical example of this repo being used to measure full system latency. Below is a diagram of the system used for this use case. What is measured here is the time in milliseconds from a click or button press by the `Input device` until an arbitrary `Event` on the `Host under test`.

![total_system_latency drawio(1)](https://github.com/user-attachments/assets/0ae920fb-6629-417f-ac4c-19fbd78cb8c2)

Note that this setup requires the input device to be "hardwired" to a GPIO on the `OpenLDAT` device. Read on for more info on that.

# Equipment
- [OpenLDAT device](https://github.com/moults31/OpenLDAT/wiki/Hardware:-OpenLDAT-Device-(Elite-C))
- [Input device that can be hardwired to a GPIO input of the OpenLDAT device](https://github.com/moults31/OpenLDAT/wiki/Hardware:-Reworked-Xbox-One---Series-Controller)
- `OpenLDAT host` (any computer that can run the the OpenLDAT java app and connect to the `OpenLDAT device` over USB)
- `Host under test` (machine that your `Input device` will trigger an `Event` on. This can be the same machine as `OpenLDAT host`, or can be any other system that can understand your `Input device` (even a game console, iPad, etc).

