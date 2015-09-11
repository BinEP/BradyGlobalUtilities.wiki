In the advanced library, you can add in more advanced shapes, sound, actions, and triggers.
Theres: ShapeListenerManager, ObjectListenerManager, and KeyManager  
Each of these have similar methods to use, but slightly different parameters and they apply to different things

##ShapeListenerManager
To use this, you have to implement the BSGameListener interface. it ensures you have the right methods to be called when things are triggered  
Parameters are Action, Movement, Direction(optional), Rectangle, String, and Trigger.  
Rectangle is where the action should get triggered. The trigger is what triggers the action.  
An example would be a soccer goal and the ball. The ball would be the trigger, and the goal would be the rectangle. This is because a trigger has other settings. That is the action, movement, and direction.

    public enum Action {
        score, death, sound;
    }

    public enum Movement {
        enter, exit, intersect, none;

        public enum Direction {
            right, left, up, down, any, none;
        }
    }

####Direction
Direction defines which way the ball has to be going to trigger the action.
####Movement
Movement is if the ball should trigger if it enters, leaves, or just touches the goal
####Action
Action is what type of trigger it will be. A score, death, or sound


##ObjectListenerManager
This is for when you want to run a specific method when an action happens. These actions are triggered by ShapeListenerManager, mouse clicks, and window focuses.
Parameters are String (Use constants from ObjectListenerManager), Object, and String.
The String should be from the constants defined in ObjectListenerManager
Ex.

    ObjectListenerManager.addAction(ObjectListenerManager.MOUSE_CLICKED, this, "mouse");

The object is an object that the method you want called is in. The string is the name of the method  
Another way to use it is to have one of the methods from a listener in your class. An example would be a score trigger. You could have a score trigger from a mouse click. Or a death trigger an increase in points.


##Library Listeners
The library has custom listeners that have special functions in the library and are automatically called. To use them, just implement the interfaces. The list of interfaces are:
* BSActionListener
* BSDirectionKeyListener
* BSFocusListener
* BSGameListener
* BSKeyListener
* BSMouseListener
* BSSoundListener  
If you want to have all the listeners, implement only BSAllListeners

##Example Class


package game_actions;

import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.Rectangle;

import listener_control.KeyManager;
import listener_control.KeyManager.KEY;
import listener_control.ObjectListenerManager;
import listener_control.SceneManager;
import listener_control.ShapeListenerManager;
import listener_control.ShapeListenerManager.Action;
import listener_control.ShapeListenerManager.Movement;
import custom_listeners.BSGameListener;
import events.GameEvent;
import game_state.GameStateManager;
import game_state.ScoreCordReference.ScoreCoords;
import shapes.BSRectangle;
import utility_classes.CenteredText;

public class AdvancedUsage extends Game implements BSGameListener {

	private static final long serialVersionUID = 6772560356584757192L;

	public BSRectangle player;
	private BSRectangle goal;

	/**
	 * Used to draw custom graphics on the screen Anything in this method will
	 * be painted on all screens unless the painting part is inside of if
	 * statements so that it only drawn when that is true
	 * 
	 */
	public void draw(Graphics2D g) {
	}

	/**
	 * Overrides the drawPlaying method in the Control class. So if you want
	 * something different than a box that you can change the size of, change
	 * what is in here. Gets called when the screen in repainted
	 */
	@Override
	public void drawPlaying(Graphics2D g) {
		g.setColor(Color.CYAN);

		CenteredText.draw("Draw 1", 20, g);
		g.drawRoundRect(0, 0, 800, 40, 5, 5);
		
		CenteredText.draw("Draw 2", new Rectangle(50, 70, 100, 60), g);
		g.drawRoundRect(50, 70, 100, 60, 5, 5);
				
		g.drawString(String.valueOf(getTime()), 5, 15);
		g.drawString("" + score, ScoreCoords.bottom_middle.getCoords().x, ScoreCoords.bottom_middle.getCoords().y);
	}

	/**
	 * Gets called constantly. Put code here that will modify the player or
	 * other variables
	 * 
	 */
	public void moves() {

		 if (upPressed) {
		 deltaY = -movementVar;
		 } else if (downPressed) {
		 deltaY = movementVar;
		 } else {
		 deltaY = 0;
		 }
		
		 if (leftPressed) {
		 deltaX = -movementVar;
		 } else if (rightPressed) {
		 deltaX = movementVar;
		 } else {
		 deltaX = 0;
		 }
		
		player.deltaX = deltaX;
		player.deltaY = deltaY;
	}

	/**
	 * This should return a boolean indicating if the player is dead or not. By
	 * default returns false
	 */
	public boolean checkIfDead() {
		// return playerX > 500;
		return false;
	}

	/**
	 * Gets called when the game is reset and you start over. Also calls the
	 * setup method. Can be used so make sure everything is cleared so the game
	 * starts new
	 */
	public void reset() {

		resetDirectionPressed();
		deltaX = 0;
		deltaY = 0;
		player.x = playerX;
		player.y = playerY;
	}

	/**
	 * Sets up the game before it starts. Sets all variables needed to any
	 * certain values
	 */
	@Override
	public void setup() {

		deltaX = 2;
		deltaY = 2;
		playerX = 100;
		playerY = 100;
		goal = new BSRectangle(30, 190, 60, 100);
		player = new BSRectangle(playerX, playerY, 20, 20);
		goal.setFilled(false);
		Scene scene = SceneManager.getScene("Playing");
		scene.addShapeToBeDrawn(goal);
		scene.addShapeToBeDrawn(player);
		ShapeListenerManager.addTrigger(Action.death, Movement.exit, outerbox,
				"Stuff", player);
		ShapeListenerManager.addTrigger(Action.score, Movement.enter, goal.getBounds(),
				"Stuff", player);
		
		ShapeListenerManager.addTrigger(Action.sound, Movement.enter, goal.getBounds(),
				"bgb.wav", player);
		
		ObjectListenerManager.addAction(ObjectListenerManager.MOUSE_CLICKED, this, "mouse");
		
		setBackgroundMusic("chu.wav");
		
		KeyManager.addKey('a', "aTest", this, KEY.PRESSED);
		player.rotateContinuous(10);

	}

	@Override
	public String getGameName() {
		return "Game";
	}

	@Override
	public int getScore() {
		return score;
	}

	public static void main(String[] args) {
		new Runner(new UserGame());
	}

	@Override
	public void scored(GameEvent g) {
		score++;
		System.out.println(score);
	}

	@Override
	public void death(GameEvent g) {
		GameStateManager.setDead(true);
	}
	
	public void mouse() {
		System.out.println("Mouse");
		//getBackgroundMusic().changeSoundLevel(-10);
		//getBackgroundMusic().changeLevelOverTime(5, -50);
	}

	@Override
	public void playSound(GameEvent g) {
	}
	
	public void aTest() {
		System.out.println("WORKS!");
	}

}
