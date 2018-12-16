Devices are connected to the host using the host-device-endpoint architecture. This architecture allows devices to be controlled in a versatile manner and allows more than 1 endpoint to connect to a device.

Let's define some key terms here.

**Host** - the computer driving the system (your PC)

**Device** - a physical device connected to the host that drives the LEDs themselves and communicates with the host

**Endpoint** - an LED (or a strip) that can be controlled separately to all other endpoints. Connected directly to its parent device, for example through PWM pins on an Arduino

An example of a device using the HDE architecture would be a single LED strip connected to an Arduino, plugged into a computer. The computer is the _host_, the Arduino is the _device_, and the LED strip is the _endpoint_. 