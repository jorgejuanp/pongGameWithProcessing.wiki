Make a rectangle whose Y position is controled by the user with the keyboard arrows; make another rectangle whose Y position is controled by the user with the keyboard (other keys)  

## Structure
**Setup:**
+ initialize Paddles  
 
**Draw:**
+ erase background
+ Set Paddles to initial position
+ Move Paddles depending on user keyboard
+ Display Paddles

## Elements
**Data:**
+ Initial X location (passing by argument) and Y location 
+ Paddle's width and height
+ Speed in Y direction  

**Functions:**  
Constructor
+ Set initial X and Y position
+ Set X to fixed
+ Set Y speed  

Move  
+ Increment Y position when DOWN KEY is pressed
+ Decrement Y position when UP KEY is pressed  

Display  
+ Draw two Paddles specifying its X location