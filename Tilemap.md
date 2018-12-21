## Tilemap
Each Tilemap object has the following components:

* name - The name of the tilemap as a string. To be read correctly, the name must be one of four types used by the game. These can be found [here](https://github.com/pop4959/srmap/blob/master/srmap/tilemap.py#L4-L8)
* width - The width of the array of tiles. The default width and height sizes can be found [here](https://github.com/pop4959/srmap/blob/master/srmap/tilemap.py#L11-L14)
* height- The height of the array of tiles. The default width and height sizes can be found [here](https://github.com/pop4959/srmap/blob/master/srmap/tilemap.py#L11-L14)
* tilemap - A "jagged" 2D array of tile IDs. It is a list of lists with each sublist representing one horizontal line of the tilemap

Specific `(x, y)` coordinates can be accessed and edited with a tuple index: 

```lvl.tilemaps[index][(x, y)]```

The list of tile IDs can be found [here](https://github.com/pop4959/srmap/blob/master/srmap/tilemap.py#L17-L33)