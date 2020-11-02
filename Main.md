### `public class Main extends ApplicationAdapter`
`main.java.main`

The main class meant to string everything together. The 3 methods of the Main class are called at different times. The class is automatically instantiated when the LwjglApplication is created in the main() method of the DesktopLauncher class. 

### Fields
| Type | Description |
|:--------------|:--------------|
| `static public` | **`ArrayList<Entity> entities`** <br> Contains all "active" entities in the scene. Entities in this list have their sprites drawn to the screen and check for collision with other objects.|
| `static public` | **`ArrayList<Entity> garbage`** <br> Contains all entities which are to be removed. Entities in this list are removed from the entities list after their update step.|
| `static public` | **`ArrayList<Enemy> enemies`** <br> Contains all enemies in a scene.|


### Public methods
| Returns | Field and Description |
|:--------------|:--------------|
| `Inheritance`       | This class inherits `create()`, `render()` and `dispose()` from its parent. |
| `public`| **`create()`** <br> Is run once when the LwjglApplication is created.|
| `public`| **`render()`** <br> Is run once on every new frame. |
| `public`| **`dispose()`** <br> Is run once when the program exits.|








