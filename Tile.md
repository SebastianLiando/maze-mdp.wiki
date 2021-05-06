The `Tile` object represents a maze cell.

## `SolidTile`
The `SolidTile` represents a fully colored maze cell. 

### Constructor
| Property | Data Type | Description |
| ---      |   ---     |  ---        |
| `color`  |   `int`   | The color of the cell |

## `BitmapTile`
The `BitmapTile` draws an image on top of the colored cell. In other words, it is a `SolidTile` with an image on top.

### Constructor
| Property | Data Type | Description |
| ---      |   ---     |  ---        |
| `imageId` | `@DrawableRes int` | The drawable resource id of the image |
| `backgroundColor`  |   `int`   | The color of the cell |