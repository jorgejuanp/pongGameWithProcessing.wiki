Develop a program with a circle bouncing against all the walls on the screen. 

## The basic structure is as follows:

**Setup:**
+ initialize Ball object 
 
**Draw:**
+ Erase background
+ Set Ball to initial position
+ Move Ball
+ Display Ball

## The basic stuff we need to do that is:  

**Data:**
+ X and Y location
+ Radius
+ Speed in X and Y directions

**Functions:**  
Constructor:  
+ Set initial X and Y location
+ Set X and Y speed
+ Set radius 
 
Move:  
+ Increment X by speed in X direction
+ Increment Y by speed in Y direction
+ If Ball hits any edge, reverse direction  

Display:  
+ Draw a circle at X and Y location

## Here is the code for Part I

```processing
/* MAIN PROGRAM */
Ball ball;
color bgColor = color(0, 43, 54);

void setup() {
  size(600, 400);
  smooth();
  frameRate(30);
  ball = new Ball();
}

void draw() {
  background(bgColor);
  
  // Ball
  ball.move();
  ball.display();
}

/* THE BALL */
class Ball {
  float r;                          // radius
  float x, y;                       // x and y position
  float xspeed, yspeed;             // x and y speed
  color c = color(72, 242, 142);    // color
  
  Ball() {
    r = width/15;
    x = r;
    y = r;
    xspeed = 10;
    yspeed = 8;
  }
  
  void move() {
    x += xspeed;
    y += yspeed;
    
    // check top-bottom edge collission
    if (y < 0 + r/2 || y > height - r/2) {
      yspeed *= -1;
    }
    
    // check right-left edge collission
    if (x < 0 + r/2 || x > width - r/2) {
      xspeed *= -1;
    }
    
  }
  
  void display() {
    fill(c);
    ellipse(x, y, r, r);
  }
  
}
```
