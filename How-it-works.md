### How does BigNbr can handle such large numbers?
>BigNbr handle the number like you are calculating on paper. Digit by digit using an string (char array). Because it's easier for the computer the string will be prepared by setting the value of the letter to its int like counterpart. This means that the letter 0 which has the value 48 will be saved with the value of 0. Before printing it will add 48 to make it the letter 0 again.

### Why using additions?
>Because a lot of arithmetic functions can be done using additions, its a lot easier to implement this way. Also its easier to understand and maintain.

## Addition
* 11 + 5 = 16

* 11 + (-5) = 6

* (-11) + 5 = -6

* (-11) + (-5) = -16

## Subtraction
* 11 - 5 = 6 :point_right: 11 + (-5)

* 11 - (-5) = 16 :point_right: 11 + 5

* (-11) - 5 = -16 :point_right: -(11 + 5)

* (-11) - (-5) = -6 :point_right: (-11) + 5

## Multiplication
* 11 x 5 = 55 :point_right: 5 + 5 + 5 + 5 + 5 + 5 + 5 + 5 + 5 + 5 + 5

* 11 x (-5) = -55 :point_right: (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5)

* (-11) x 5 = -55 :point_right: (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5) + (-5)

* (-11) x (-5) = 55 :point_right: 5 + 5 + 5 + 5 + 5 + 5 + 5 + 5 + 5 + 5 + 5

## Power
>:information_source: Because converting this into addition would be to long, this is converted to multiplication. The section above explains how to convert multiplication into addition.

* 11 ^ 5 = 161051 :point_right: 11 x 11 x 11 x 11 x 11