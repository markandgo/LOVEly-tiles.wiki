The map class is used to create a drawable map object.

---------------------------------------------------------------------------------------------------
**map.new(image,atlas[, tw,th])**

or

**map(image,atlas[, tw,th])**

Returns an empty map object. A map object is a collection of sprite batches. The tilewidth `default: 
quadwidth` and tileheight `default: tilewidth or quadheight` arguments are optional. **setViewRange** must 
also be used to draw the map.

---------------------------------------------------------------------------------------------------
**map:export([dimension,reverse])**

Exports the map data as a 1d (`default`) or 2d array. The array has fields **width** and **height** for 
the map size. If the array is 2d, tile indices can be accessed by `array[x][y]`. If `reverse` is `true`, 
the 2d array is accessed by `array[y][x]`. Empty tiles have the **0** index. For 1d array, the tiles are 
sorted by columns then by rows.

---------------------------------------------------------------------------------------------------
**map:setLayerName(filename)**

Sets the filename (and path) of the map when saving. The path is relative to the directory containing 
the saved drawlist.

---------------------------------------------------------------------------------------------------
**map:getLayerName()**

Returns the filename of the map.

---------------------------------------------------------------------------------------------------
**map:setAtlasName(filename)**

Sets the filename (and path) of the atlas when saving. The path is relative to the directory containing 
the saved map. If nothing is set, the atlas is saved with a default name, "mapname.atlas".

---------------------------------------------------------------------------------------------------
**map:getAtlasName()**

Returns the relative path for the atlas.

---------------------------------------------------------------------------------------------------
**map:setImageName(filename)**

Sets the filename (and path) of the image. This **MUST** be set for the map loader to find the image.

---------------------------------------------------------------------------------------------------
**map:getImageName()**

Returns the relative path to the image.

---------------------------------------------------------------------------------------------------
**map:getAtlas()**

Returns the **atlas** used by the map.

---------------------------------------------------------------------------------------------------
**map:getTileSize()**

Returns the width and height of each tiles.

---------------------------------------------------------------------------------------------------
**map:setAtlasIndex(tx,ty[,index,angle,flipx,flipy])**

Assign an atlas index to a tile. The index parameter accepts a table or number like an atlas. If no index is 
given, the tile will not be drawn. Assigning an index will reset the angle and flip status or use the optional 
arguments.

---------------------------------------------------------------------------------------------------
**map:getAtlasIndex(tx,ty)**

Get the atlas index of a tile. Returns a number or nil if nothing is assigned.

---------------------------------------------------------------------------------------------------
**map:setProperty(tx,ty,v)**

Assigns a custom value to the tile coordinates. This is similar to **grid:set**. Could be useful for tagging 
additional information to a tile.

---------------------------------------------------------------------------------------------------
**map:getProperty(tx,ty)**

Returns the custom value assigned to the tile coordinates. This is similar to **grid:get**

---------------------------------------------------------------------------------------------------
**map:setImage(image)**

Sets an image for the tile textures.

---------------------------------------------------------------------------------------------------
**map:getImage()**

Returns the image in use by the map.

---------------------------------------------------------------------------------------------------
**map:setFlip(tx,ty,flipx,flipy)**

Sets the flip status of a tile. **flipx** and **flipy** must be true to flip horizontally and vertically, 
respectively.

---------------------------------------------------------------------------------------------------
**map:getFlip(tx,ty)**

Returns the flip status as two values; they are **flipx** and **flipy**.

---------------------------------------------------------------------------------------------------
**map:setAngle(tx,ty,angle)**

Sets the angle in radians of a tile. All tiles have a starting angle of 0.

---------------------------------------------------------------------------------------------------
**map:getAngle(tx,ty)**

Returns the angle of a tile.

---------------------------------------------------------------------------------------------------
**map:setViewRange(x1,y1,x2,y2)**

Sets the viewing range of tiles. All sprite batches found in viewing range are drawn. Note that the origin is 
located on the top left corner of tile (1,1). For example, to draw from tile (1,1) to tile (2,2), do 
**map:setViewRange(1,1,2,2)**.

---------------------------------------------------------------------------------------------------
**map:draw([x,y,r,sx,sy,ox,oy,kx,ky])**

Draws the map. The arguments are like the ones in love.graphics.draw. The draw origin is by default located at 
the top left corner of tile (1,1).

---------------------------------------------------------------------------------------------------
**map(tx,ty)**

Shortcut for **map:getAtlasIndex**

## TMX Related ########################

The following functions are available when using the TMX loader.

**map:getOpacity()**

Returns the opacity of the layer.

---------------------------------------------------------------------------------------------------
**map:setOpacity(opacity)**

Sets the opacity of the layer. It must be value from 0 to 1.

---------------------------------------------------------------------------------------------------
**map:getLayerProperty(name)**

Returns `value` for the associated `name`. The properties are the same as the ones under layer properties.

---------------------------------------------------------------------------------------------------
**map:setLayerProperty(name,value)**

Set a `name` and `value` as a property for the layer. The `name` and `value` can only be strings, numbers, 
or booleans.