1. The MTDS:
   * Touching ones nail to the screen will not register as a touch. 
2. The system as a whole:
   * Touch messages received outside of the 'getUserCode' method will be saved and read later. Meaning that if you touch the screen when you arent supppose to, the system saves that message and reads it later - even if you have not touched the screen since the error touch.
   * That being said: the user might use this flaw to cheat. The user is able to touch the screen while the computer is displaying its code. If the user is fast enough, it is possible to copy the compluter as it displays its code rather than waiting for the computer to finish.