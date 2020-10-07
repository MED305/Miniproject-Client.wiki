### `public abstract class Actor`
An abstract class which represents a character that can act. 

### Constructer Summary
| Constructers  |
|:--------------|
| **`Actor()`**<br> Creates a new actor with the default information.| 

### Fields
| Type | Description |
|:--------------|:--------------|
| `protected final int` | **`UP, DOWN, LEFT, RIGHT`** <br> Tracks the current direction input. |
| `protected int`     | **`currentAnimation`** <br> Tracks the current animation frame. |
| `protected int`     | **`attackSpeed`** <br> The actors attack speed or fire rate.  |
| `protected boolean` | **`movingUp, movingDown, movingLeft, movingRight, isAttacking`** <br> Tracks state of the Actor. |
| `protected float`   | **`maxSpeed, acceleration, deacceleration`** <br> The maximum velocity the actor can move at. |
| `protected float `  | **`acceleration, deacceleration`** <br> The rate at which changes in velocity can occur. |
| `protected` <span style="font-family: 'Consolas Mono';">[Vector2f](https://github.com/MED305/Miniproject-Client/wiki/math.Vector2f)</span>| **`position, direction`** <br> Describes the current position and direction. Movement occurs when they are added together. |



