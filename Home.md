# Simon Says Memorization

## -Background-
This uses an Arduino UNO board, 3 LEDs, and a piezo speaker to create a Simon Says memorization game. Made as a final project for my Engineering class.
...

## -How It Works-

![](https://raw.githubusercontent.com/mizzu/engineeringfinal/master/images/FritzingBreadBoard.png)


Three LEDs are connecting to output pins 13, 12, and 11 with the piezo speaker connecting to pin 9. The push buttons are connected to input pins 4, 3, and 2. When the Arduino starts, it plays an intro sound before beginning to help distinguish the start from what Simon will first say. Simon's sequence is randomized upon each restart.

When the game begins, the user must repeat what Simon says in the same order by pressing the corresponding buttons, the input is only registered when Simon is done repeating his sequence. If the wrong button is pressed, a losing theme inspired by Oregon Trail will play and the lights will flash. Upon winning, a short theme will play and the lights will flash as well. Either result will restart the game.

## -Getting Started-
You will need:

![](https://raw.githubusercontent.com/mizzu/engineeringfinal/master/images/FritzingPartsList.png)

And will be assembled like so:



## -TinkerCad Examples-

...