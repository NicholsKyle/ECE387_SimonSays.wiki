# Welcome to the ECE387_SimonSays wiki!
### See the [readme](https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/README.md) for pre-requisites and getting started.

---

### Road Blocks
   * Trying to connect the MTDS to the Arduino was a pain. I couldn't find any documentation on the subject so I had to ask Digilent directly. 
   * Once the MTDS was connected, it took a lot of time to sift through examples from Digilent to find ones that applied to my application. 
   * Drawing objects on the display took a lot of tweaking. The documentation from Digilent is incorrectly commented in multiple sections.
   * It was difficult to know where I would need to update my screen. It took maybe 20 tries for me to get the button objects to stay on the screen when I wanted them to be there.

---

### My Apporach
I took this project and broke it down into lots of little parts.
   1. I went through the MTDS examples and taught myself how to draw shapes on the screen. 
   2. I then went back through the examples and taught myself how to get touch messages from the MTDS.
   3. From there I started two separate Arduino IDE sketches. One to play with the drawings and the other for the touch messages.
   4. Once I had these two sketches were working independently, I integrated them.
   5. Then I added in the game logic, it took a lot of trials to get the display calls in the right place. If you don't update the screen often you'll lose parts, even sections of your drawings.
   6. I then added the game variables, methods and logic.
   7. A ton more tweaking.
   8. Then added in the game score and time out check.

---

### Added Value
   * All of the logic within my code is my own work, i.e. the way the methods are called and how the game works.
   * I only used the examples from Digilent to learn how to use the MTDS. From those examples I wrote new code to fit my needs.
 
---

### Miscellaneous References
   * Download the MTDS library for Arduino IDE [(HERE)](https://reference.digilentinc.com/reference/software/mtds/start)
   * How to connect the MTDS to an Arduino Uno [(HERE)](https://forum.digilentinc.com/topic/9302-how-to-connect-a-pmod-mtds-to-an-arduino-uno/)
   * Learn how to draw shapes/ text onto the MTDS display. For shapes go to line 669 and for text go to 2403 [(HERE)](https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Example_Code/MtdsDemo1_DRAW.ino)
   * Learn how to read MTDS touch messages [(HERE)](https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Example_Code/MtdsDemo4_TOUCH.ino)
   * Review how to connect/ use a piezo speaker [(HERE)](https://programmingelectronics.com/an-easy-way-to-make-noise-with-arduino-using-tone/)
   * Arduino IDE main reference page [(HERE)](https://www.arduino.cc/reference/en/)
      * Arduino IDE millis() reference page [(HERE)](https://www.arduino.cc/reference/en/language/functions/time/millis/)
      * Arduino IDE array reference page [(HERE)](https://www.arduino.cc/reference/en/language/variables/data-types/array/)
   * How to convert an int to a string [(HERE)](http://www.cplusplus.com/reference/cstdlib/itoa/)

---

### Finished Product

[Video](https://www.youtube.com/watch?v=GthTbt1nBUk&feature=youtu.be) of my project working.

<img src="https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Media/20180417_160121.jpg" width="400" height="250" />

<img src="https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Media/20180417_160110.jpg" width="400" height="250" />
