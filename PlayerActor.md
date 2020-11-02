### `public class KeyBind`
A profile to store and retrieve keybindings for the current player.

### Constructer Summary
| Constructers  |
|:--------------|
| **`PlayerActor(SpriteBatch c_batch, TextureAtlas c_atlas)`**<br> Creates the player sprite from a sprite atlas.| 

### Fields
| Type | Description |
|:--------------|:--------------|
| `public` | **`sprite`** <br> initiates sprite. |
| `public` | **`score`** <br> initiates scoresystem. |

### Public methods
| Returns | Field and Description |
|:--------------|:--------------|
| `public void`       | **`update(float deltaTime)`** <br> Is called once every frame. whithin this method position, collision box and sprite is held |
|`public void`        |**`collision(ArrayList<Entity> others`<br>This method accounts for any collisions made between the Entities player, Enemy and PickUp|
|`public void`        |**`detectInput(float deltaTime)`<br>This method holds account of external inputs for movement of the player.|




