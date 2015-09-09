For the Simple library, all you have to do is make a new class and extend Game.  
Example

    public class UserGame extends Game {
    
    }

Extending it will ensure that you have the right methods to do things 

First, create a main method and add this line 
 
    new Runner(new YourClass());  

Next, find the returnGameName method. Have it return your Game Name as a string.  

    return "Game";

Then go find the checkIfDead method. This should return true when you want to game to end. You don't have to do anything right away, just know for your game to end, that method has to return true

The setup method is where you should set any variables or things that should happen before the game starts. This gets called whenever the game is about to start.

The reset method is for returning everything back to default or clearing out previous things

The draw and drawPlaying methods are where you draw your shapes and text  
to draw a shape, you have to have a shape object. Examples are  
rectangles, lines, ellipses  
to draw these, type this  

    g.draw(shapeObject);  
Where shapeObject is a rectangle object or some kind of shape.  
to have the shape filled,  

    g.fill(shapeObject);  


The moves method is where everything happens. In this method you should have whatever changes need to be made happen. It gets called constantly. So to have a rectangle move, you would have something like this. deltaX and deltaY are variables already set in a super class. So you only have to set what they are in setup and not declare them. Same with the left and right pressed and up and down pressed variables. They are set in a superclass and are true if the key is pressed down.


    public BSRectangle player;


    public void setup() {

		deltaX = 2;
		deltaY = 2;
		playerX = 100;
		playerY = 100;
		player = new BSRectangle(playerX, playerY, 20, 20);
    }
    public void moves() {

		 if (upPressed) {
		 deltaY = -5;
		 } else if (downPressed) {
		 deltaY = 5;
		 } else {
		 deltaY = 0;
		 }
		
		 if (leftPressed) {
		 deltaX = -5;
		 } else if (rightPressed) {
		 deltaX = 5;
		 } else {
		 deltaX = 0;
		 }
		
		player.x += deltaX;
		player.y += deltaY;
	}