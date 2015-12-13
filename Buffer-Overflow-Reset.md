http://forum.arduino.cc/index.php?topic=152400.0

### Some things
* The Arduino buffer is a circular buffer

!256/256/256/256/256/256/000/000/000$!256/256/256/256/256/256/000/000/000$

### Possible Solution: Shorten Message
One way to prevent the buffer from overflowing would be to shorten message. In C++ and many other languages, a char data type corresponds to 1 byte, which means that every character represents a value from 0-255. Instead of sending a 3-digit number, the program would send a single character for every motor value. 

While this would definitely work for the servo motors, which only have 180 values, each thrust motor requires values from 0-511 [-256-255]. However, controlling the ROV should never require 512 different values, and so instead once the Arduino code parses each motor value, it would first subtract 128 to determine the sign (+/-) and then multiply each value by 2 so the range is still [-256-255].

Another issue with this solution is that the start delimiter, !, and the end delimiter, $, correspond the char values 33 and 36 respectively, and so if the Xbox controller ever reads in these values for motor values, they would mess up the message. Therefore, the start and end delimiters would be the character values associated with the values 254 and 255, and the motor values would then be constrained to [0-253]. The exact motor values would be tweaked on the Arduino side so that full throttle in either direction would still correspond to +/- 255. The motor delimiters are not necessary and would be taken out.

This solution would change the message from: ```!100/100/100/100/100/090/090/090$``` to ```þdddddZZZÿ```, an approximately 70% reduction in size