## Level file structure

Here is described structure of a binary files saved by the Map Editor.
For example code, which properly decodes Level files, you can refer to [entirelevel.cpp](https://github.com/ppelikan/game-map-editor/blob/master/entirelevel.cpp) file in the Map Editor sources.

Thanks to the use of file section headers you can selectively ignore unneeded data (for example animations if they are not used by your game).

Data type | Example value | Description
--------- | ------------- | -----------
int32   | always: `99` | File type header part 1
int32   | always: `85` | File type header part 2
string<br>(see below) | `"My own level"` | Level name
int32 | `32` | Tile size X in pixels
int32 | `32` | Tile size Y in pixels
int32 | `3`  | Number of animations
Animations<br>(see below) | `Animation1`<br>`Animation2`<br>`Animation3` | Animations data
int32 |  always: `99` | Start map data header part 1
int32 |  always: `80` | Start map data header part 2
int32 | `3` | Number of layers (maps)
Layers<br>(see below) | `Layer1`<br>`Layer2`<br>`Layer3` | Layers data
int32 |  always: `99` | Start events data header part 1
int32 |  always: `90` | Start events data header part 2
int32 | `3` | Number of events
Events<br>(see below) | `Event1`<br>`Event2`<br>`Event3` | Events data
int32 |  always: `99` | End of file header part 1
int32 |  always: `99` | End of file header part 2


#### String structure:

Data type | Example value | Description
--------- | ------------- | -----------
uint32| if string is empty: `0xFFFFFFFF`, <br> otherwise string length in bytes: `8` | String size
uint16<br> array | 2-byte letters: <br>`'T'`<br>`'e'`<br>`'x'`<br>`'t'` | UTF-16 string letters data array 

### Animation data structure

Data type | Example value | Description
--------- | ------------- | -----------
int32 | `3` | Number of frames
bool  | false:`0`<br>true:`1` | Is this a ping-pong type of animation
int32 | `15` | Animation speed (FPS value)
int32<br>array | `4`<br>`6`<br>`7` | Respective indexes of tiles from texture file


### Layer data structure

Data type | Example value | Description
--------- | ------------- | -----------
int32 | `50` | Layer map size X
int32 | `50` | Layer map size Y
int32<br>2D array | `0`,`0`,`8`, ...<br>`5`,`2`,`-1`, ...<br>`5`,`5`,`3`, ...<br> ...  ...  ... | Respective indexes of tiles <br>(value `< 0` - index of animation, <br> value `>= 0` - index of tile from texture file)


### Event data structure

Data type | Example value | Description
--------- | ------------- | -----------
string | `"Wall"` | Event name
string | `"bounce_factor=5"` | Event parameters
int32 | `3` | Number of event occurrences in level
int32<br>2D array | x:`5`, y:`3`<br>x:`5`, y:`4`<br>x:`6`, y:`4`<br> ... ... | Respective X and Y positions of the occuring events

