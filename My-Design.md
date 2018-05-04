### My Breakdown
I took this project and broke it down into lots of little parts/tasks.
   1. Using the MTDS examples I taught myself how to draw objects onto the display.
   2. Using the MTDS examples I taught myself how to read and work with touch messages.
   3. From there I started three separate Arduino IDE sketches. One to play with the drawings, another for the touch messages and the last one for game logic.
   4. Once I had these sketches working independently, I integrated them.
   5. Tweaking the location of these methods deserves its own bullet. The most frustrating part was trying to figure out where/ how the the game logic would work in conjunction with the MTDS. If you don't update the screen enough, i.e. inside of a loop where were waiting on data, parts or even entire drawings could be lost.
   6. Adding the game score, time out check and switching the display into portrait mode.

---

### Game Logic   

 <img src="https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Media/Game_Explanation.png" width="800" height="650" /> 
 
---   

### Schematic Drawing

 <img src="https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Media/Schematic_Diagram.png" width="480" height="440" />    

| Key: Arduino to MTDS       | Key: Arduino to piezo speaker |
|---|---|
| GND -> pin 11-GND          | pin 2 -> pin-VCC 
| pin 13/SCK -> pin 4-SCK    | GND -> pin-GND 
| pin 12/MISO -> pin 3-MISO  |  
| pin 11/MOSI -> pin 2-MOSI  |   
| pin 10/SS -> pin 1/CS      |   
| pin 5/PWM -> pin 8-RESET   |   
| 5V -> pin 12-VCC           |  







