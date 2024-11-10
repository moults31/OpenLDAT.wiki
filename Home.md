# Showcase: Full System Latency (Hardwired Input Device)

## Description
This section shows a practical example of this repo being used to measure full system latency. Below is a diagram of the system used for this use case. What is measured here is the time in milliseconds from a click or button press by the `Input device` until an arbitrary `Event` on the `Host under test`.

![total_system_latency drawio(1)](https://github.com/user-attachments/assets/0ae920fb-6629-417f-ac4c-19fbd78cb8c2)

Note that this setup requires the input device to be "hardwired" to a GPIO on the `OpenLDAT` device. Read on for more info on that.

## Equipment
- [OpenLDAT device](https://github.com/moults31/OpenLDAT/wiki/Hardware:-OpenLDAT-Device-(Elite-C))
- [Input device that can be hardwired to a GPIO input of the OpenLDAT device](https://github.com/moults31/OpenLDAT/wiki/Hardware:-Reworked-Xbox-One---Series-Controller)
- `OpenLDAT host` (any computer that can run the the OpenLDAT java app and connect to the `OpenLDAT device` over USB)
- `Host under test` (machine that your `Input device` will trigger an `Event` on. This can be the same machine as `OpenLDAT host`, or can be any other system that can understand your `Input device` (even a game console, iPad, etc).

## Methodology
### System Setup
The system can be wired up as follows:

![20241109_160744](https://github.com/user-attachments/assets/8a134568-9a6e-4813-866c-1975c20f6378)

Then, when a button press is registered on the `Input Device`, the `OpenLDAT device` will record the timestamp when the GPIO input toggled, and wait for an `Event` on the `Host under test`.

### Event Example
An `Event` can be anything that meets these two conditions:
- The `Input device` button press triggers it
- The `Host under test` is running a program that causes the light intensity to increase in any section of the display.

The `Event` used in this showcase is the scoreboard in [Rocket League](https://www.rocketleague.com/en). The button hardwired from the `Input device` to the `OpenLDAT device`'s GPIO is mapped in-game to bring up the scoreboard.

Before a button press on the `Input device`:
![20241109_155659](https://github.com/user-attachments/assets/eb445d6c-c1b1-4768-aec1-bcc11a029a05)

After a button press on the `Input device` (note that the ALS-PT19 light sensor is held in place on a section of the screen that becomes illuminated by the `Event`:
![20241109_155701](https://github.com/user-attachments/assets/f6f16f26-0953-44c7-bef8-3ccd5b81ffa2)

### Result in OpenLDAT Java App
Below is a screen capture of the OpenLDAT app running on the `OpenLDAT host` and capturing the time between the button press and the light intensity increase during repeated `Events`.

A quick explainer on this capture:
- The white curve on the x-axis is the light intensity streaming in real time from the ALS-PT19 light sensor
- The horizontal green line is the user-configurable threshold that specifies when an `Event` has occurred. This can be adjusted by clicking and dragging the arrow on the rightmost edge
- The vertical blue lines represent the time that the GPIO input from the `Input device` was toggled, which represents the true instant that the button was pressed
- The table in the bottom left shows the measured latency in ms for each `Event`

![vlcsnap-2024-11-09-23h43m11s892](https://github.com/user-attachments/assets/1fb13f53-f1dd-4032-bb3f-b870c91f6ea0)

