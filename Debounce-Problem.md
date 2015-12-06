# The Problem
The current method for enabling/disabling the PID controller for depth is to press the center "Xbox Button" on the Xbox controller. The if statement below represents the current method in Processing for handling this event: 
```Java
if (buttons[8].pressed()) {
    xboxButtonValue = !xboxButtonValue;
    delay(DEBOUNCE_TIME);
}
```

where ```buttons[8]``` refers to the Xbox Button and ```xboxButtonValue``` is the boolean that indicates whether the PID controller should be on or off. When the button is pressed, ```xboxButtonValue``` changes from ```true``` to ```false``` and vice versa.

The problem is that when someone presses the button, the Xbox controller relays the state of the button multiple times a second, much more quickly than a human can press the button. Another way of explaining this issue is that the period which someone presses the button is a relatively long time, and so the controller sends back that the button is pressed multiple times. 

Since each time the button is "pressed" ```xboxButtonValue``` changes values, when the person takes his finger off the Xbox button, depending on how long he pressed the button, ```xboxButtonValue``` could be ```true``` or ```false``` independently of what it previously was.


# Solutions
### Original
As depicted in the code above, the original solution to this problem was to add a constant ```DEBOUNCE_TIME``` of around 175 milliseconds and then use the ```delay()``` method so that the program waits 175 milliseconds after the button press before it checks again. This delay gives enough time for a person to quickly press the button.

This solution is partially flawed, however, because if someone presses the button for a longer time than ```DEBOUNCE_TIME```, the controller will again read in ```true``` for ```buttons[8].pressed()```, changing ```xboxButtonValue```. 

### New
My new approach is to add in another boolean, ```xboxButtonPressed```, which reads the previous state of the Xbox button. So when ```buttons[8].pressed() == true```, ```xboxButtonPressed == false``` and vice versa. I then modified the original code so that ```xboxButtonValue``` only changes when both ```buttons[8].pressed() == true``` and ```xboxButtonPressed == false```.

This way ```xboxButtonValue``` only changes when the Xbox button was previously not pressed and does not change while it is pressed. Therefore, someone can hold the Xbox button down for an indefinite amount of time 

The full code is provided below:

```Java
boolean xboxButtonPressed = false;

void debounce() {
    if (!buttons[8].pressed()) {
	xboxButtonPressed = false;
    }
    else if ((buttons[8].pressed())&&(!xboxButtonPressed)) {
        xboxButtonValue = !xboxButtonValue;
        xboxButtonPressed = true;
        delay(5); //Just to stabalize the code. Take out if not needed
    }
    else {
        xboxButtonPressed = true;
    }
}
```