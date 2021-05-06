## Drawing the Maze
To render the maze, you need to specify the dimension of the maze, the maze string, and the decoder.

The dimension of the maze is specified in the XML attribute `app:rowCount` and `app:columnCount`. The dimension of the maze should be equal to the length of the maze string.

The maze string contains characters, each corresponds to a maze cell. The characters used to represent the cells are up to the developer, as long as the same character is used in the decoder. The maze will be drawn from the top left corner to the bottom right corner.

The decoder is responsible to translate the maze string into the maze cells. It is a `Map` that contains the maze string characters as the key and the `Tile` object as the value. If you need the cell to be a solid color, use `Tile.SolidTile`. If you want to put an image on top of the color, use `Tile.BitmapTile`.<br><br>

![Maze View - Drawing the Maze](https://drive.google.com/uc?export=view&id=16o3-qmzik7EDsRqXop5h6oXLUMNEebcv)

## Drawing the Entity
The entity is a circle with a pulsating ring animation. The position is specified as the center point of the circle in the maze string.



<img src="https://drive.google.com/uc?export=view&id=1rmxA7ApEMP6i8G2wkdiiGjUZ6bir1gYa" width="50%" min-width="400px" alt="Maze View - Drawing the Entity">