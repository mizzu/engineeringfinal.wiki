# Simon Says Memorization Arduino Game

## -Background-
This uses an Arduino UNO board, 3 LEDs, and a piezo speaker to create a Simon Says memorization game. Made as a final project for my Engineering class. Many things have been accounted for in the game, such as the layout to easily recognize corresponding buttons, as well as an certain delays to help distinguish the start as well as the period between turns. However, all of this can be customized as much as the player wishes.


## -How It Works-

![](https://raw.githubusercontent.com/mizzu/engineeringfinal/master/images/FritzingBreadBoard.png)


Three LEDs are connecting to output pins 13, 12, and 11 with the piezo speaker connecting to pin 9. The push buttons are connected to input pins 4, 3, and 2. When the Arduino starts, it plays an intro sound before beginning to help distinguish the start from what Simon will first say. Simon's sequence is randomized upon each restart.

When the game begins, the user must repeat what Simon says in the same order by pressing the corresponding buttons, the input is only registered when Simon is done repeating his sequence. If the wrong button is pressed, a losing theme inspired by Oregon Trail will play and the lights will flash. Upon winning, a short theme will play and the lights will flash as well. Either result will restart the game.

## -Getting Started-
You will need:

![](https://raw.githubusercontent.com/mizzu/engineeringfinal/master/images/FritzingPartsList.png)

And will be assembled like so:

![](https://raw.githubusercontent.com/mizzu/engineeringfinal/master/images/fritzingschematic.png)

Any layout will work. The layout I used in the images is to help distinguish which buttons correspond to which LED.

## -TinkerCad Examples-

![](https://raw.githubusercontent.com/mizzu/engineeringfinal/master/images/TinkerCad.png)

A [TinkerCad .brd File](https://github.com/mizzu/engineeringfinal/blob/master/SimonSaysTinkerCad.brd) is also included to test out the circuit.

## Configuring the Circuit

The layout can be configured as needed, this one is used to help distinguish which buttons power which LED.

Some settings can be configured as well to manage the difficulty of the game. One way is to change the delay in Simon's sequence repetition. This can be easily configured by changing the `simondelay` constant in the global variable field to whatever delay you want in milliseconds. The shorter the delay, the faster the sequence will play.

Another way is to reduce or increase the size of Simon's sequence. This must be done in two places. The array `simons` in the global field will need to be changed to how large you want the sequence to be, which by default is 20. The second place that needs to be changed is the

`if(at == 20){ // if the input is at the max value`

`win(); // play the win sound and reset`

`}`

section of code. The `at` variable will need to be compared to the size one sets the `simons` variable to. For example, if `simons` was reduced to 10, it will need need to be changed to `if(at == 10)`. This section of code is used to determine if the player has reached the end.

What happens on win and lose can be configured in the `win()` and `lose()` functions. Right now they both play sounds, flash the LEDs, and set the game to reset.

Adding an addition LED will require a few steps. First, you must wire them correctly as the other LED/button pairs are, and give them a corresponding output/input pin respectively.


`  int k = random(3); // gets a random number 0-2`

The 3 will need to be incremented for every pin added. This is so the range of values will be incremented to accommodate for the new LED.


`void says(int r) { // this just plays simons current sequence`

`buttonState0 = digitalRead(buttonPin0);`

`if (r == 0) {`

A new comparison and button state will have to be added as for detecting the input. If one new additionally LED is added, a new comparison of

`if ( r == 3) {...`

Will need to be added. The code can be copied from the previous comparison as it is all the same. The LED and piezo frequency functions will need to be changed, however, in order to distinguish the new LED from the new button.

## Conclusion

This is a fairly basic implementation of the Simon Says memorization game, and can be configured to one's own liking, such as adding new LEDs, changing sounds, etc. The difficulty can be adjusted a few ways such as changing the delay in Simon's repetition and the max length of the sequence. Issues of randomness is handled with the `randomSeed(analogRead(0));` so it guarantees a new sequence will be generated upon each restart. Holding the button during the sequence input will also not break the game as semaphores are set up to present this. This is also implemented during Simon's playback of the sequence.