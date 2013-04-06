The drawstack class is for managing layers so you can draw things in a certain order. 

---------------------------------------------------------------------------------------------------
**drawstack.new()**

Returns a new drawstack object for managing layers.

---------------------------------------------------------------------------------------------------
**drawstack:add(layer,index[,xtransfactor,ytransfactor,isDrawable])**

Insert a layer at the given index. Index must start at 1 and must be sequenced so that 1,2,3,... . If no layer is specified, one will be created automatically. If no index is specified, the layer is inserted at the top of the stack. Works similar to **table.insert**. **xtransfactor** `default: 0` and **ytransfactor** `default: 0` affects how much translation is done with **drawstack:translation** such that **translation = transfactor * delta**. **isDrawable** `default: true` accepts a boolean; true if the layer is visible.

---------------------------------------------------------------------------------------------------
**drawstack:addObj(obj[,index,position])**

Add a table to to the drawstack at the given layer index and position in the layer. All tables must have a draw method ( **obj:draw** ). If no index is given, The object is inserted into the last layer. If no position is given, add the table to the last position in the layer. 

---------------------------------------------------------------------------------------------------
**drawstack:remove(index)**

Remove a layer at the given index.

---------------------------------------------------------------------------------------------------
**drawstack:removeAll()**

Remove all layers.

---------------------------------------------------------------------------------------------------
**drawstack:copy(index)**

Copy a layer and insert it to index+1.

---------------------------------------------------------------------------------------------------
**drawstack:swap(index,index2)**

Swap two given layer indices.

---------------------------------------------------------------------------------------------------
**drawstack:move(index,direction)**

Move a layer up or down. **direction** accepts the string "up" or "down".

---------------------------------------------------------------------------------------------------
**drawstack:merge(index,direction)**

Merge a layer up or down.

---------------------------------------------------------------------------------------------------
**drawstack:sort(func)**

Sort the layers with the given callback **func** like **table.sort**.

---------------------------------------------------------------------------------------------------
**drawstack:sortObj(index,func)**

Sort the objects for the given layer.

---------------------------------------------------------------------------------------------------
**drawstack:totalLayers()**

Returns the total amount of layers in the drawstack.

---------------------------------------------------------------------------------------------------
**drawstack:setDrawable(index,bool)**

Sets true for the layer to be drawable.

---------------------------------------------------------------------------------------------------
**drawstack:isDrawable(index)**

Returns true if the layer is drawable.

---------------------------------------------------------------------------------------------------
**drawstack:translate(dx,dy)**

Translates the drawstack and apply the translation factors per layer.

---------------------------------------------------------------------------------------------------
**drawstack:setTranslation(x,y)**

Sets the absolute translation.

---------------------------------------------------------------------------------------------------
**drawstack:setTransFactors(index,xfactor,yfactor)**

Sets the x and y translation factors for the given layer.

---------------------------------------------------------------------------------------------------
**drawstack:draw(...)**

Draw all layers and pass additional arguments to each object such that **object:draw(...)**.