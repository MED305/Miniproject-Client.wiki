### `public class EnemyFactory extends Entity`
`main.java.entity`

A class which spawns `Enemy` class entities in the game.

### Constructer Summary
| Constructers  |
|:--------------|
| **`EnemyFactory(Spritebatch c_batch, Textureatlas c_atlas, float c_x, float c_y)`**<br> Creates an `EnemyFactory` at c_x, and c_y. | 

### Fields
| Type | Description |
|:--------------|:--------------|
| `Inheritance` | Inherits `batch`, `atlas`, `sprite`, `collisionBox` and `location` from parent. |

### Public methods
| Returns | Field and Description |
|:--------------|:--------------|
| `Inheritance` | Inherits `update()` and `collision()` from parent. |
| `public void` | **`update(float deltaTime)`** <br> Is called once every frame. Increments the counter based on deltaTime and spawns new enemies when the counter reaches the threshold. |









