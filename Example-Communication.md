Here's an example 'conversation' between a host and device. In this example communication from the host to device is shown in blue, and communication from the device to host is in black, preceded by a hashtag (#).

### Initialisation
This is used to get basic information about the device, before its LEDs are controlled.
```c#
// ensure this is a Luminance device
  00;
# OK;

// get the device's name
  01;
# Test Device;
```

### Endpoint Information
This is used to get details on all available endpoints and their current states.
```c#
// get the information
  1;
# Header 1&0&0&0&&FF&FF&FF,Header 2&1&0&1&0&FF&FF&FA&1;