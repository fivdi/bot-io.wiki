Adding support for the 4.1.x-ti kernel with bot-io v1.0.0 required the following breaking changes:

 * The Ain rawValue() method used to return a millivolt value in the range 0 to 1800. Now it returns a value in the range 0 to 4095.
 * Ain constructor option vsenseScale was removed.
 * The Pwm constant LOW used to be used to represent normal polarity PWM. Now the Pwm constant NORMAL should be used for this purpose.
 * The Pwm constant HIGH used to be used to represent inversed polarity PWM. Now the Pwm constant INVERSED should be used for this purpose.
