The following states are currently available for endpoints:

### Solid, code 0
Solid is simple - it sets an LED to a solid colour, specified as a 24-bit RGB 0-255 hex value (with _no_ preceding #). 
#### Code format:
20**XRRGGBB**;

X = endpoint index
R, G, B = red, green, blue

### Gradient, code 1
Gradient is a bit more complex, it provides an LED with two hues, a saturation, a value and a speed. All of these values are 16-bit 0-255 hex values. The _device_ is responsible for fading from hue 1 to 2 _and_ then back at a set speed. This speed is calculated as follows:

Milliseconds it takes for hue to increase/decrease by 1 = 255 - speed
#### Code format:
21**XHHhhSSVVPP**;

X = endpoint index
HH, hh, SS, VV, PP = hue 1, hue 2, saturation, value, speed

### Addressable gradient, code 2 (WIP)
Addressable gradient is for strips of addressable LEDs, similar to gradient, but the gradient is in "waves" between LEDs.
#### Code format:
22**XHHhhSSVVPPDD**;

X = endpoint index
HH, hh, SS, VV, PP = hue 1, hue 2, saturation, value, speed, density
(TODO: how to calculate speed and density)