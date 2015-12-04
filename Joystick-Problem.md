I've been working through a problem with the joystick translation method and I just want to write everything down before I forget it.

## The Problem
<img src="https://raw.githubusercontent.com/MaretEngineering/MROV/master/wikiimages/screenshots/joystickup.png" width="450">
<img src="https://raw.githubusercontent.com/MaretEngineering/MROV/master/wikiimages/screenshots/joystickingrey.png" width="450">
<img src="https://raw.githubusercontent.com/MaretEngineering/MROV/master/wikiimages/screenshots/joystickpartially.png" width="450">
<img src="https://raw.githubusercontent.com/MaretEngineering/MROV/master/wikiimages/screenshots/joystickperfectdiagonal.png" width="450">

In the first two images, the red line extends all the way to the max thrust circle, but in the other images, it is too short, even though the joystick is fully pushed in that direction.

## Why
<img src="https://raw.githubusercontent.com/MaretEngineering/MROV/master/wikiimages/diagrams/joystickdiagram.png">

This is a diagram of what the joystick on the controller looks like. The circle (black with grey edges) is the area that the joystick can move in and is bounded by the joystick socket. The square (black with green corners) is the area that counts for joystick values. For the left edge x=-255, right edge x=+255, top y=+255, bottom y=-255. The grey area is just extra space that still returns 255. The main problem is that the green area is still counted even though the joystick can't reach it.

This manifests itself in the code because this function assumes that the maximum possible value for the joystick is 255 IN EVERY DIRECTION, even the ones where it can't reach 255.
```Java
int[] getTranslation(int x, int y){
    // The code below maps the joystick input vector (constrained by a square of side lengths 512 centered around (0, 0))
    // . to a joystick "output vector" constrained by a circle.
    // . This ensures that we get maximum possible thrust regardless of the direction we want to move
    // Voodoo magic alert
    float sInputMag = sqrt(x*x + y*y);
    float sOutputMag = 1.41421 * 255.0; // sqrt(2) * 255
    float dimensionScalingFactor;
    if (abs(y) > abs(x)) {
        // y-constrained regime
        dimensionScalingFactor = float(y) / 255.0;
    } else if (abs(y) < abs(x)) {
        // x-constrained regime
        dimensionScalingFactor = float(x) / 255.0;
    } else {
        // Diagonal regime
        dimensionScalingFactor = 1;
    }
    double scalingFactor = (sOutputMag / sInputMag) * abs(dimensionScalingFactor);
    x *= scalingFactor;
    y *= scalingFactor;
  
    // The code below takes a single vector of arbitrary direction and magnitude
    // . and finds the magnitudes of four vectors of fixed direction
    // . (basically translating the joystick vector to the four motor vectors)
    int[] vals = new int[6]; // vals[0:3] contain motor values, vals[4:5] contain x and y of the rescaled control vector
    int a = (int)(x + y);
    int b = -(int)(y - x);
    int c = -a;
    int d = -b;
    vals[0] = -a;
    vals[1] = -b;
    vals[2] = -c;
    vals[3] = -d;
  
    vals[4] = x;
    vals[5] = y;
    return vals;
}
```

***
### Another Explanation
In this image the joystick (green line) is about 85% of the maximum possible (green square), so the thrust (red line) is about 85% of the maximum thrust (red circle). In reality, the joystick is actually at its max because of the diagram above.

<img src="https://raw.githubusercontent.com/MaretEngineering/MROV/master/wikiimages/screenshots/joystickpartially.png" width="450">

## Solutions
I have two ideas about how to solve this problem.

The simple solution is to use a smaller circle, which in this diagram is the green one, with a radius of 255. This would mean resetting any values where the radius was above 255 to just 255, and counting a radius of 255 as the max value.

<img src="https://raw.githubusercontent.com/MaretEngineering/MROV/master/wikiimages/screenshots/joystick00.png" width="450">

Here is an example of the joystick being over radius 255 (look at the green line)

<img src="https://raw.githubusercontent.com/MaretEngineering/MROV/master/wikiimages/screenshots/joystickpartially.png" width="450">

The other, more difficult solution is to set the max value to the edge of the black shape in this diagram. I'm not going to write too much about this because, at least for now, I'm going to use the other solution.

<img src="https://raw.githubusercontent.com/MaretEngineering/MROV/master/wikiimages/diagrams/joystickdiagram.png">