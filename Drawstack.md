The drawstack class is for managing layers so you can draw things in a certain order. 

---------------------------------------------------------------------------------------------------
**drawstack.new()**

Returns a new drawstack object for managing layers.

---------------------------------------------------------------------------------------------------
**drawstack:add(layer,index[,xtransfactor,ytransfactor,isDrawable])**

Insert a layer at the given index. A layer is a generic table with a draw method ( **layer:draw** ). Index must start at 1 and must be sequenced so that 1,2,3,... . If no index is specified, the layer is inserted at the top of the stack. Works similar to **table.insert**. **xtransfactor** `default: 0` and **ytransfactor** `default: xtransfactor` affects how much translation is done with **drawstack:setTranslation** such that **translation = transfactor * delta**. **isDrawable** `default: true` accepts a boolean; true if the layer is visible.

---------------------------------------------------------------------------------------------------
**drawstack:remove(index)**

Remove a layer at the given index.

---------------------------------------------------------------------------------------------------
**drawstack:removeAll()**

Remove all layers.

---------------------------------------------------------------------------------------------------
**drawstack:swap(index,index2)**

Swap two layers given their indices.

---------------------------------------------------------------------------------------------------
**drawstack:move(index,direction)**

Move a layer up or down. **direction** accepts the string "up" or "down".

---------------------------------------------------------------------------------------------------
**drawstack:sort(func)**

Sort the layers with the given callback **func** like **table.sort**.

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
**drawstack:getTranslation(x,y)**

Get the total translation.

---------------------------------------------------------------------------------------------------
**drawstack:setTransFactors(index,xfactor,yfactor)**

Sets the x and y translation factors for the given layer.

---------------------------------------------------------------------------------------------------
**drawstack:getTransFactors(index)**

Returns two values: the first value is the x translation factor, and the second value is the y translation factor

---------------------------------------------------------------------------------------------------
**drawstack:draw(...)**

Draw all layers and pass additional arguments to each layer ( **layer:draw(...)** ).