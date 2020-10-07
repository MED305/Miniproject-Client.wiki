### `public class Vector2f`
Vector2f describes a 2D vector with a magnitude and direction. Vectors is primarily used to store position and movement in 2D space. 

### Constructer Summary
| Constructers  |
|:--------------|
| **`Vector2f()`**<br> Creates a vector with a magnitude and direction of zero (0, 0).| 
| **`Vector2f(float a, float b)`**<br> Creates a vector with a magnitude and direction of the arguments (a, b).|

### Fields
| Type | Description |
|:--------------|:--------------|
| `public float` | **`x`** <br> The magnitude of the vector. |
| `public float` | **`y`** <br> The direction of the vector. |

### Public methods
| Returns | Field and Description |
|:--------------|:--------------|
| `boolean`       | **`equals(Vector2f other)`** <br> Compares the current vector object with another vector and returns true if their magnitude and direction have the same values. |
| `static double` | **`distance(Vector2f a, Vector2f b)`** <br> Compares two vector objects and returns the distance between the two as a double. |
| `void`          | **`normalize()`** <br> Normalizes the current vector so that its magnitude and direction fall between 0 and 1. |
| `Vector2f`      | **`add(Vector2f other)`** <br> Produces a new vector with magnitude and direction equal to the sum of the current vector object and another vector object.  |
| `Vector2f`      | **`subtract(Vector2f other)`** <br> Produces a new vector with magnitude and direction equal to the difference between the current vector object and another vector object.  |
| `double`      | **`dotProduct(Vector2f other)`** <br> returns the dot product of the current vector and another vector as a double.  |


