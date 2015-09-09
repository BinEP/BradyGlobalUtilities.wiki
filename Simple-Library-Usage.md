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


