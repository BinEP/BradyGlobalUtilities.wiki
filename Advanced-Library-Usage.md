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
* -BSActionListener
* -BSDirectionKeyListener
* -BSFocusListener
* -BSGameListener
* -BSKeyListener
* -BSMouseListener
* -BSSoundListener
If you want to have all the listeners, implement only BSAllListeners