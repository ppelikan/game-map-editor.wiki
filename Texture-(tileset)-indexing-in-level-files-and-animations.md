Map Editor saves tilesets (texture file) as an one file containing all the tile images used in level. Tiles can be reffered from game by their index number. Each tile has its own index. The two-dimensional array of tile indexes is saved by Map Editor as a level map layer. Also the animated tile definitions consist of an array containing those indexes in desired order.

In generated tileset image the tiles are indexed in the following order:  
```
0 1 2 3 4 5 6
7 8 9 ...
```

Level array also may contain animated tiles, which are indexed using the negative numers. That provides differentiation from regular tiles:
```
-1
-2
-3
-4
-5
...
```  
![](http://i.xomf.com/mpbkv.png)  

So regular tile indexes are starting from `0` and increasing, and animated tile indexes are staring from `-1` and decreasing.