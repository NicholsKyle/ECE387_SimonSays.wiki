### My Breakdown
I took this project and broke it down into lots of little parts or tasks.
   1. Using the MTDS examples I taught myself how to draw objects onto the display.
   2. Using the MTDS examples I taught myself how to read and work with touch messages.
   3. From there I started three separate Arduino IDE sketches. One to play with the drawings, another for the touch messages and the last one for game logic.
   4. Once I had these sketches working independently, I integrated them.
   5. Tweaking the location of these methods deserves its own bullet. The most frustrating part was trying to figure out where/ how the the game logic would work in conjunction with the MTDS. If you don't update the screen enough, i.e. inside of a loop where were waiting on data, parts or even entire drawings could be lost.
   6. Adding the game score, time out check and switching the display into portrait mode.

---
## 
   * All of the logic within my code is my own work, i.e. the way the methods are called and how the game works.
   * I only used the examples from Digilent to learn how to use the MTDS. From those examples I wrote new code to fit my needs.