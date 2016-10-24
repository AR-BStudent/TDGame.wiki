# The MapReader Class
The MapReader class is a singleton designed to parse map files into both the tiles and paths that each map consists of.

# Inner Types
## TileType
The TileType enum is used to store the type of tile to be created. This is mainly used to spawn the tile images. The tile types are:
* NONE
* WEST_EAST
* NORTH_SOUTH
* WEST_NORTH 
* NORTH_EAST
* EAST_SOUTH
* SOUTH_WEST

# Functions
## getInstance()
Returns the static instance of the class.

## loadMap(String fileName, Map map)
Loads the map from the file with the given fileName (excluding 'maps/', and loads the passed in Map with all of the required map data. This is the only public method available.

## associatedFileName(TileType type)
Returns the fileName associated with the given Tile Type for ease of use.

## createBuildingMap(int[][] parsedMap)
Takes the parsed map and sets all non-0 IDs to -1, meaning that the player will not be allowed to place buildings on the path.

## createTiles(TileType[][] typedMap)
Uses the typed map to spawn in the tile map.

## getOrderedPathVectors(int[][] parsedMap)
Returns the list of vectors representing points on the path in order from first point to last.

## getTileLocation(int x, int y)
Transforms the x and y of the grid location of a tile into world space.

## getTileType(int flag)
Returns the type of tile based on a bitmask flag. Used during the getTypedMap function.

## getTypedMap(int[][] parsedMap)
Uses the parsed map to figure out the type of each tile, store that in a 2D array, and pass that out for future use.

## loadPath(int[][] parsedMap)
Creates the path from the parsed map. Includes a way to 'curve' corners.

## parseFile(String fileName)
Parses the file into the parsedMap, and also gets other information such as entry direction, exit direction and path length.

## readMapFile(String fileName)
Reads the specified file and returns it as an array of String rows. i.e. Each line is returned in a single array.
