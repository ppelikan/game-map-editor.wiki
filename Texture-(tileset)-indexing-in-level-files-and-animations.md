Map Editor saves tilesets (texture file) as one file containing all the tile images used in level. Tiles can be refereed from the game by their index number. Each tile has its own index. The two-dimensional array of the tile indexes is saved by the Map Editor as the level map layer. Also the animated tile definitions consist of an array containing those indexes in desired order.

In generated tileset image the tiles are indexed in the following order:  
```
0 1 2 3 4 5 6
7 8 9 ...
```

Level array also may contain animated tiles, which are indexed using negative numbers. That provides differentiation from the regular tiles:
```
-1
-2
-3
-4
-5
...
```    

So regular tile indexes are starting from `0` and increasing, and animated tile indexes are staring from `-1` and decreasing.