1. Create a new directory under maps/
1. Menu: Scene -> New Inherited Scene
1. Go to: res://maps/base and select BaseMap.tscn
1. Save your scene as MapName.tscn inside the directory you created in Step 1
1. Now you need to select a Tile Set work work with.
1. Under the "map" node in your new scene, add a child: TileMap
1. Rename it to "ground"
1. On the new TileMap node, set it's Tile Set. Click load, and select: res://maps/tilesets/neighborhood/ground.tres
1. Under Cell, set size to: 11x11
1. Under Colision, set layer to: car_walls, set mask to nothing
1. Under the "map" node in your new scene, add a child: TileMap
1. Rename it to "walls"
1. On the new TileMap node, set it's Tile Set. Click load, and select: res://maps/tilesets/neighborhood/walls.tres
1. Under Cell, set size to: 11x11
1. Under Colision, set layer to: walls, set mask to nothing
1. Under the "map" node in your new scene, add a child: TileMap
1. Rename it to "features"
1. On the new TileMap node, set it's Tile Set. Click load, and select: res://maps/tilesets/neighborhood/features.tres
1. Under Cell, set size to: 1x1
1. Under Colision, set layer to: walls, set mask to nothing

Now you're setup to use the Neighborhood tileset!

Paint your ground tiles first, then enclose the map with walls. And finally pepper in some features.

## Other map making notes
Make sure you spread out the spawn points so they are not on top of each other.

Make sure to move the win zone area to where ever your win zone is.

If you have a section of map where a Car could possibly escape the road, you can create an instance of the actor **RoadWall** and block it off, for instance where parking lot tiles are.

Other actors you maybe interested in:
* Street Light
* Motion Sensor
