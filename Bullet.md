### `public class Bullet`
`main.java.entity`

A class which shows a moving bullet on the screen fire by a PlayerActor or a Guest.

### Constructer Summary
| Constructers  |
|:--------------|
| **`Bullet(Spritebatch c_batch, Textureatlas c_atlas, PlayerActor c_player, float deltaTime)`**<br> Creates a bullet at the c_players location which flies towards the mouse cursor.| 

### Fields
| Type | Description |
|:--------------|:--------------|
| `protected Spritebatch` | **`batch`** <br> Determines the Spritebatch which handles the rendering of the Entity's sprite. |
| `protected TextureAtlas`     | **`atlas`** <br> Determines the atlas where the Entity's sprite is contained. |
| `protected Sprite`     | **`sprite`** <br> The Entity's visual sprite.  |
| `protected Rectangle` | **`collisionBox`** <br> The box that determines the actors collision with other objects. |
| `protected Vector2`   | **`position`** <br> Determines the Entity's position in 2D space. |
| _DEPRECIATED_ `protected float`  | **`xPosition, yPosition`** <br> Determines the Entity's position in 2D space. |

### Public methods
| Returns | Field and Description |
|:--------------|:--------------|
| `abstract void`       | **`update()`** <br> Is called once every frame. |
| `abstract void`       | **`collision()`** <br> Is called when objects collide. |
| `void`       | **`remove()`** <br> Adds the entity to the garbage which removes it on the subsequent frame. |
| `Rectangle`       | **`getCollisionBox(int a)`** <br> Returns the collisionBox of the entity. |
| `public void`       | **`setCollisionSize(float xSize, float ySize)`** <br> Sets the size of the collision box. |








