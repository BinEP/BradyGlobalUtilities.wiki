In the advanced library, you can add in more advanced shapes, sound, actions, and triggers.
Theres: ShapeListenerManager, ObjectListenerManager, and KeyManager
Each of these have similar methods to use, but slightly different parameters and they apply to different things

##ShapeListenerManager
To use this, you have to implement the BSGameListener interface. it ensures you have the right methods to be called when things are triggered
Parameters are Action, Movement, Direction(optional), Rectangle, String, and Trigger
Rectangle is where the action should get triggered.
The trigger is what triggers the action.
An example would be a soccer goal and the ball. The ball would be the trigger, and the goal would be the rectangle.
This is because a trigger has other settings. That is the action, movement, and direction.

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