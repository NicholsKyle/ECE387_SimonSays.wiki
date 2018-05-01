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
   1. Getting the MTDS examples to work properly and to learn the MTDS.
   2. Using the examples to draw ovals on the screen
   3. Using the examples to get the touch messages working. I tested this by turning an LED on and off. If the MTDS got a touch message I told it to turn on the LED, wait and then turn it off. 
   4. I then combined steps 2 and 3 together; and with a ton more tweaking I was able to integrate them.
   5. Added the game variables, methods and logic.
   6. A ton more tweaking.
   7. Added in the piezo speaker.

---

### Added Value
   * All of the logic within my code is my own work, i.e. the way the methods are called and how the game works.
   * I only used the examples from Digilent to learn how to use the MTDS. From those examples I wrote new code to fit my needs.
 
---

### Finished Product

[Video](https://www.youtube.com/watch?v=GthTbt1nBUk&feature=youtu.be) of my project working.

<img src="https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Media/20180417_160121.jpg" width="400" height="250" />

<img src="https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Media/20180417_160110.jpg" width="400" height="250" />
