## map ###################################################

The map class is used to create a drawable map object.

---------------------------------------------------------------------------------------------------
**map.new(image,atlas[, tw,th])**

Returns an empty map object. A map object is a collection of sprite batches. The tilewidth `quadwidth` and tileheight `quadheight` parameters are optional.

---------------------------------------------------------------------------------------------------
**map:setAtlasIndex(tx,ty[,index])**

Assign an atlas index to a tile. The index parameter accepts a table or number like an atlas. If no index is given, the tile will not be drawn. Assigning an index will reset the angle and flip status.

---------------------------------------------------------------------------------------------------
**map:getAtlasIndex(tx,ty)**

Get the atlas index of a tile. Returns a number or nil if nothing is assigned.

---------------------------------------------------------------------------------------------------
**map:setProperty(tx,ty,v)**

Assigns a custom value to the tile coordinates. This is similar to **grid:set**. Could be useful for tagging additional information of a tile.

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

Sets the flip status of a tile. **flipx** must be true to flip horizontally and likewise for **flipy** to flip vertically.

---------------------------------------------------------------------------------------------------
**map:getFlip(tx,ty)**

Returns the flip status of a tile. Two values are returned; the first value is true if the tile is flipped horizontally and likewise for the second value for a vertical flip.

---------------------------------------------------------------------------------------------------
**map:setAngle(tx,ty,angle)**

Sets the angle in radians of a tile. All tiles have a starting angle of 0.

---------------------------------------------------------------------------------------------------
**map:getAngle(tx,ty)**

Returns the angle of a tile.

---------------------------------------------------------------------------------------------------
**map:setViewport(x,y,w,h)**

Sets the rectangular viewport. All sprite batches found in viewing range are drawn. The parameters are relative to the origin, which is located at the top left corner of tile (1,1). Note that graphical transformations are not applied.

---------------------------------------------------------------------------------------------------
**map:draw(x,y,r,sx,sy,ox,oy,kx,ky)**

Draws the map. The parameters are like the ones in love.graphics.draw. The draw origin is by default located at the top left corner of tile (1,1).
