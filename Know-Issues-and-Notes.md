1. The MTDS:
   * Touching ones nail to the screen will not register as a touch.     
   * Touch messages received outside of the 'getUserCode' method will be saved and read later. Meaning that if you touch the screen when you aren't suppose to, the system saves that message and reads it later - even if you have not touched the screen since the error touch.     
      * That being said: the user might use this flaw to cheat. The user is able to touch the screen while the computer is displaying its code. If the user is fast enough, it is possible to copy the compluter as it displays its code rather than waiting for the computer to finish.   

2. The system as a whole:
   * In order to conserve memory space, the size of the master and player arrays are set to 50, which is equal to the maxLevel of the game. This means that if a player were to pass level 50, the program would exit the game loop and return to the welcome screen.
