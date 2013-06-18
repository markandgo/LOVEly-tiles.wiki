The atlas class creates an object that contains an atlas of quads.

---------------------------------------------------------------------------------------------------
**atlas.new(imageW,imageH,quadW[,quadH,atlasW,atlasH,ox,oy,xspacing,yspacing])**

or

**atlas(imageW,imageH,quadW[,quadH,atlasW,atlasH,ox,oy,xspacing,yspacing])**

Returns a new atlas object. The atlas object is a grid of quads, indexed by their row and column number. The 
row index increases from top to bottom, and the column index increases from left to right.

The **quadW** and **quadH** `default: quadW` arguments are the quads' dimensions. The **atlasW** `default: 
imageW` and **atlasH** `default: imageH` arguments are the dimensions of your sheet containing the sprites or 
tiles. **ox** `default: 0` and **oy** `default: 0` are the origin offsets for your sheet from the top left 
corner of the image. **xspacing** `default: 0` and **yspacing** `default: 0` specifies the spacing between the 
quads.

---------------------------------------------------------------------------------------------------
**atlas:getRows()**

Returns the number of rows in the atlas.

---------------------------------------------------------------------------------------------------
**atlas:getColumns()**

Returns the number of columns in the atlas.

---------------------------------------------------------------------------------------------------
**atlas:getImageSize()**

Returns the width and height of the image (not the atlas).

---------------------------------------------------------------------------------------------------
**atlas:getViewport()**

Returns **ox,oy,atlasW,atlasH**, which are the dimensions and offsets of the atlas.

---------------------------------------------------------------------------------------------------
**atlas:getSpacings()**

Returns **xs,ys**, which are the spacings between quads.

---------------------------------------------------------------------------------------------------
**atlas:getqSize()**

Returns the width and height of each quad.

---------------------------------------------------------------------------------------------------
**atlas:getqViewport(index)**

Returns the viewport **x,y,w,h** of a specific quad. The **index** can be a number or a table that contains 
the column index as the first element and the row index as the second element. For the numerical **index**, 
the number starts at 1 and count left to right from the first row to the last row.

---------------------------------------------------------------------------------------------------
**atlas:setProperty(index,value)**

Assigns a custom value to an index.

---------------------------------------------------------------------------------------------------
**atlas:getProperty(index)**

Returns the assigned value of an index.

---------------------------------------------------------------------------------------------------
**atlas:draw(image,index[,...])**

Draws a quad with the specified image and index. **...** are standard drawing arguments in LOVE.

---------------------------------------------------------------------------------------------------
**atlas(index)**

This is a shortcut for **atlas:getqViewport**

## TMX Related ########################

The following functions are available when using the TMX loader.

**atlas:getTileOffsets()**

Returns `x,y`, which are the tile offsets of the tileset.

---------------------------------------------------------------------------------------------------
**atlas:setTileOffsets(x,y)**

Sets the tile offsets for the tileset.

---------------------------------------------------------------------------------------------------
**atlas:getTilesetProperty(name)**

Returns `value` for the associated `name`. The properties are the same as the ones under tileset properties.

---------------------------------------------------------------------------------------------------
**atlas:setTilesetProperty(name,value)**

Set a `name` and `value` as a property for the tileset. The `name` and `value` can only be strings, numbers, 
or booleans.

---------------------------------------------------------------------------------------------------
**atlas:setAtlasName(filename)**

Sets the filename (and path) of the atlas when saving. If nothing is set, the atlas is saved with a 
default name, "atlasname.atlas".

---------------------------------------------------------------------------------------------------
**atlas:getAtlasName()**

Returns the filename for the atlas.

---------------------------------------------------------------------------------------------------
**value = atlas:getProperty(index)[name]**

Tile properties can be retrieved this way. Note that `index = local_id + 1`.