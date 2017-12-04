**Introduction**
	In “Microprocessor and Applications”, we were assigned the task to create a Simon Says game using an Arduino Uno. This was the final project for ICEN 353, and was to be presented on Tuesday, December 4. Throughout the course, we were taught about the software and hardware used for the Arduino which helped us build and complete our program and circuit. Our group members consited of Jade Fenton, Michael Buswell, Bradey Liverio, and Anthony Khalil.  


**List of Parts**
LED x3 (Red, Blue, Yellow)
Push Buttons x3
Wires x13
Arduino Uno x1
Small Breadboard x1
10k Ohms Resistors x3
330 Ohms Resistors x3
USB connector x1


**Summary**
	Given the task to create a Simon Says game, our team first used the schematics given by the professor.  We created a system on a breadboard which uses three LEDs and three buttons with one piezo buzzer to play the game.  You may see the schematics of our breadboard and Arduino on page !@#@!#.   The game starts off by using all three lights and blinks them one by one in linear order.  Waiting till the user presses a button, the game will then start.  If the user correctly presses the the button corresponding with the random LED, then the arduino will automatically go onto the next round.  We programmed it so that there are 13 rounds to win and there is a 3 second pause before you forfeit the game.
	
       The program works by using a random seed generator and if the user correctly inputs the output that was generated, then that output will be saved.  Then the next round, an output will be generated on top of the previous and it will be saved and played back.  Through all of this, there is a counter which is used in the for loop which will cause the program to end once the counter equals 13.  The code can be found on page !@#@!#.  
	
       In order to configure the hardware, we used the schematics that the professor gave to us to use.  We used three LEDs and three buttons with one piezo buzzer. The red LED was connected to pin 11, and along with it, the push button for that LED was connected to pin 2. The blue LED was connected to pin 12, and along with it, the push button for that LED was connected to pin 3. The yellow LED was connected to pin 13, and along with it, the push button for that LED was connected to pin 4. The 330 Ohms resistors connect each push button to its respective LED light. By pressing the button, the LED will turn on when you click on the button, and stay off when the button is not pressed.




     A major issue we were having in creating the Simon Says game on the Arduino was with the three colored LEDs. The problem was that while the program did work correctly, the LED lights were very dim and were hard to see flash unless the Arduino was in the dark. In actual light, it was impossible to see the LED lights. Our method for solving this issue was using a lesser resistor instead of the 







