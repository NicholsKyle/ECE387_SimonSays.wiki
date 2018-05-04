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

 <img align="right" src="https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Media/Game_Logic.png" width="360" height="650" />    

   1. Displays the welcome screen and pervious games score. Waits for the player to start the game by touching two fingers to the screen.
   2. In order to delete the text from the welcome screen we have to draw a black square over the screen. Then on top of the black square we draw the buttons. To simplify the code, the drawButtons method simply calls on the four individual draw button methods. 
   3. The master code is then created. A number between 1-4, corresponding to the four buttons, is randomly selected and stored into an array. The array is then displayed on the screen, ex) exArray= (1,2,1,3) after sending this array to the display method, button1 then button2 then button1 then button3 would display. As each round passes one number is added to the array.
   4. After the last button of the master code displays a timer is started, the player has two seconds to make their first 'move'. Each move is saved to an array and after each move the timer is reset. When the player has entered the correct number of 'moves' the players array and the master array are compared. 
   5. testMatch: seeing if the master and the player code are the same.

      * (a) If they are the same and a time out did not occur; the user code is cleared for the next round and the program loops back to step 3.
      * (b) If they aren't the same OR if a time out occurred; gameLost is called.
   6. If the player lost, a tune will play and a big red oval is displayed on the screen.
   7. The game variables and both arrays now need to be reset/ cleared of data. The program then loops back to step 1 and waits for the player to start a new game.
 
---   

 <img src="https://github.com/NicholsKyle/ECE387_SimonSays/blob/master/Media/Screen%20Shot%202018-05-04%20at%209.55.57%20AM.png" width="780" height="700" />     

### Added Value 
Methods that I wrote without references:
   * clearMasterCode
   * clearUserCode
   * testMatch
   * printMaster
   * printUser

Methods where I modified MTDS examples:
   * getTwoTouch
   * drawWelcomeScreen
   * coverWelcomeScreen
   * drawScore
   * displayMasterCode
   * getUserCode
   * gameLost
   * All of the draw button methods






