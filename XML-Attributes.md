## Maze Related Attributes
#### `app:columnCount`
Specifies the number of columns in the maze.

Data type: `int`

#### `app:rowCount`
Specifies the number of rows in the maze.

Data type: `int`

#### `app:cellBorderWidth`
Specifies the width of the border of each maze cell.

Data type: `float`

#### `app:cellBorderColor`
Specifies the color of the border of each maze cell.

Data type: `color`

## Entity Related Attributes
#### `app:entityScale`
Specifies the ratio of the entity size in relation to a maze cell. For example, the value of 1 means that the entity is as big as the maze cell.

Data type: `float`
#### `app:indicatorScale`
Specifies the ratio of the orientation indicator size in relation to the entity size. For example, the value of 1 means that the orientation indicator bitmap is as big as the entity size.

Data type: `float`

#### `app:robotColor`
Specifies the color of the entity.

Data type: `color`
#### `app:robotDiameterCellSize`
Specifies the diameter of the entity in maze cells. For example, the value of 3 means that the entity will take up 3x3 maze cells.

Data type: `int`
#### `app:orientationIndicatorDrawable`
Specifies the image to be used as the entity's orientation indicator.

Data type: `reference` for a drawable

## Axis Related Attributes
#### `app:coordinatesEnabled`
Specifies whether the X and Y axes should be drawn.

Data type: `boolean`

#### `app:coordinateTextColor`
Specifies the color of the axes texts.

Data type: `color`
#### `app:coordinateTextScaleFactor`
Specifies the ratio of the axes' text size in relation to a maze cell. For example, the value of 1 means that the text is as big as the maze cell.

Data type: `float`

## Animation Related Attributes
#### `app:ringWidth`
Specifies the thickness of the pulsating ring.

Data type: `float`
#### `app:ringSizeMultiplier`
Specifies the maximum size that the ring can grow to. For example, the value of 2 means that the ring will grow from 0 to 2 times the size of the entity.

Data type: `float`
#### `app:ringAnimationDurationMs`
Specifies the duration of a single pulsating ring animation in milliseconds.

Data type: `int`
#### `app:moveAnimationDurationMs`
Specifies the duration of the entity rotation and the entity movement in milliseconds.

Data type: `int`
