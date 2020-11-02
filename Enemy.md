### `public class Enemy extends Entity`
`main.java.entity`

A class which represents and evil zombie which follows and tries to hit the closest player.

### Constructer Summary
| Constructers  |
|:--------------|
| **`Bullet(Spritebatch c_batch, Textureatlas c_atlas)`**<br> Creates an enemy at a location which starts moving towards a player. | 

### Fields
| Type | Description |
|:--------------|:--------------|
| `Inheritance` | Inherits `batch`, `atlas`, `sprite`, `collisionBox` and `location` from parent. |
| `private PlayerActor` | **`target`** <br> The current target. |
| `private float` | **`speed`** <br> The speed at which `this` moves across the screen. | 


### Public methods
| Returns | Field and Description |
|:--------------|:--------------|
| `Inheritance` | Inherits `update()` and `collision()` from parent. |
| `public void` | **`update()`** <br> Is called once every frame. Moves `this` towards its `target` at a its `speed`. |








