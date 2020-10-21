**EncounteringType** - There are 2 more types added to this, those being `LeftToRightDiagonal` and `RightToLeftDiagonal` and they do what they are named. `LeftToRightDiagonal` will walk in a path from top left to bottom right and `RightToLeftDiagonal` will walk in a path from top right to bottom left.

**InvertStartingMovement** - This will switch the direction of the first movement. Say the `HorizontalLine` EncounteringType starts going left while this is set to `false`, when this is set to `true` it will start by going right instead of left.

**SwitchDirectionDelay** - Set the duration of time to wait before changing direction in milliseconds. This is helpful for smaller grass patches so that no time is wasted running into a wall.