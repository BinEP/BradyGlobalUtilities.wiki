In the advanced library, you can add in more advanced shapes, sound, actions, and triggers.
Theres: ShapeListenerManager, ObjectListenerManager, and KeyManager
Each of these have similar methods to use, but slightly different parameters and they apply to different things

##ShapeListenerManager
Parameters are Action, Movement, Direction(optional), Rectangle, String, and Trigger

    public enum Action {
        score, death, sound;
    }

    public enum Movement {
        enter, exit, intersect, none;

        public enum Direction {
            right, left, up, down, any, none;
        }
    }

    public enum State {
        entered, exited;
    }