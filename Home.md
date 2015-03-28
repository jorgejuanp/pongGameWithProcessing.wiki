# create Pong game With Processing
This is the Processing sketch I used to create a simple Pong game.

Controls for Left Player: Q key / UP, A key / DOWN
Controls for Right Player: Arrow keys for UP / DOWN

## Basic Process
1. **Idea**—Start with an idea.
2. **Parts**—Break the idea down into smaller parts.
....*Algorithm Pseudocode—For each part, work out the algorithm for that part in pseudocode. 
....*Algorithm Code—Implement that algorithm with code.
....*Objects—Take the data and functionality associated with that algorithm and build it into a
class.
3. **Integration**—Take all the classes from Step 2 and integrate them into one larger algorithm.

***

### 1. The idea
The object of this game is to have a ball bouncing on the top and bottom walls. 
Each player has to avoid the ball to get away through his side of the field. 
To make so, each player controls a paddle that moves from top to bottom (and viceversa),
in order to hit the ball. If the player hits the ball, it rebounds. 
If the ball gets away through one side, the player that scored, gets 1 point; 
the player that failed has to kick-off again.

### 2. Parts 
#### Part I
Develop a program with a circle bouncing against all the walls on the screen.

#### Part II
Make a rectangle whose Y position is controled by the user with the keyboard arrows; make another rectangle whose Y position is controled by the user with the keyboard (other keys).

#### Part III
Write a programm that tests if a rectangle and the ball intersect. This will be used to check if the ball hit the rectangle and has to rebound.