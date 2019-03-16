The serial protocol that Luminance uses has a simple syntax and is immensely easy to implement.
Data is sent at 9600 baud with no kind of flow control. This prevents devices, particularly Arduinos, from resetting immediately when written to for the first time

Data is sent as a code, which finishes with a semicolon.

`00;`, `1;`, and `210FFFFFF;` are all valid codes. 

The first digit corresponds to the 'type' of message being sent. These types are:

### Type 0: Initialisation
Type 0 is used to ensure that the device connected is in fact using the Luminance protocol and isn't another device, and is also used to get a device name. 
The message sent should be either `00;` or `01;`, with no extra information. If the message is `00;`, then the response should be `OK;`, and if it's `01;`, then the device will return its name, for example `Test Device;`.

### Type 1: Get Endpoints
Type 1 is used by the host to retrieve the list of endpoints attached to a device. The message sent should be `1;`, with no extra information. The type of data returned by the device varies a lot. Here's an example response:

`Header 1&0&0&0&FF&FF&FF,Header 2&1&0&1&0&FF&FF&FA&1;`

Each endpoint has a string of information, and each of these are separated by a comma, so here there are two endpoints.
Each piece of data within this string is separated by an ampersand (&).

* The first piece contains the name of the device, so for the first header that would be "Header 1".
* The second piece contains the index of the endpoint, an integer value used to identify that particular endpoint.
* The third piece states whether the endpoint is an addressable (NeoPixel) strip - 1 if it is, 0 if it isn't.
* The fourth piece contains the current endpoint state. See [this list](https://github.com/SamPoulton/LuminanceRGB/wiki/Endpoint-States) for a list of states. The following pieces of data contain the information specified by its current state - this corresponds with the code formats for each state shown on the list.

### Type 2: Set Endpoint
Type 2 is used to set an endpoint's state. The message sent varies by state, similar to type 1. 

* The second digit contains the state code, see [this list](https://github.com/SamPoulton/LuminanceRGB/wiki/Endpoint-States) for a list of states and codes.
* The third digit contains the index of the endpoint you are setting.
* All other information and formatting varies on the state, see the link above for state-specific info.