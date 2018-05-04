| Problem | Solution |
| --- | --- |
| Documentation on how connect the MTDS to the Arduino is sparse at best. | I went to Digilents help form and asked them how to do it. [Here's](https://forum.digilentinc.com/topic/9302-how-to-connect-a-pmod-mtds-to-an-arduino-uno/) what I got. |
| Drawing objects on the display for the first time was frustrating. Comments within one example may contradict comments in another. Here's a diagram of where (0,0) is for both portrait and landscape mode. Also included, are the values of where the screen ends. | <img src="https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Media/Z_Z.png" width="1500" height="250" /> |
| It was difficult to know where I would need to update the screen. It took maybe 20 tries for me to get the button objects to stay on the screen when I wanted them to be there. | This is going to be different for every application. If you're waiting for user input, lets say in a while loop, then draw whatever you want the screen to show within that while loop. If you don't some funky stuff can happen when you start to draw again. |
| 
