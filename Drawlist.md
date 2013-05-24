The drawlist class is for managing layers so you can draw things in a certain order. 

---------------------------------------------------------------------------------------------------
**drawlist.new()**

or

**drawlist()**

Returns a new drawlist object for managing layers.

---------------------------------------------------------------------------------------------------
**drawlist:setLayerPath(index,path)**

Sets the relative path and filename of a layer when saving. The path is relative to the directory containing 
the saved drawlist. If no path is set, the filename defaults to "drawlistname_layer_index.map". If the layer 
is not a **map** or **isomap**, it will be skipped when saving.

---------------------------------------------------------------------------------------------------
**drawlist:getLayerPath(index)**

Returns the relative path of a layer.

---------------------------------------------------------------------------------------------------
**drawlist:getLayer(index)**

Returns the layer at the given index.

---------------------------------------------------------------------------------------------------
**drawlist:insert(layer,index[,xtransfactor,ytransfactor,isDrawable])**

Insert a layer at the given index; it works similar to **table.insert**. A layer is a generic table with a 
draw method ( **layer:draw** ). The list must be continuous such that 1,2,3,... are the indices of each layer. 
**xtransfactor** `default: 1` and **ytransfactor** `default: xtransfactor` affects how much translation is 
done with **drawlist:setTranslation** such that **translation = transfactor * delta**. **isDrawable** 
`default: true` accepts a boolean; the layer is invisible if `false`.

---------------------------------------------------------------------------------------------------
**drawlist:remove(index)**

Remove a layer at the given index.

---------------------------------------------------------------------------------------------------
**drawlist:removeAll()**

Remove all layers.

---------------------------------------------------------------------------------------------------
**drawlist:swap(index,index2)**

Swap two layers given their indices.

---------------------------------------------------------------------------------------------------
**drawlist:move(index,direction)**

Move a layer "up"/"down"/"front"/"back". Layers on the bottom are prioritized first, and the front layer is 
drawn before every other layer.

---------------------------------------------------------------------------------------------------
**drawlist:sort(func)**

Sort the layers with the given callback **func** like **table.sort**.

---------------------------------------------------------------------------------------------------
**drawlist:totalLayers()**

Returns the total amount of layers in the drawlist.

---------------------------------------------------------------------------------------------------
**drawlist:setDrawable(index,bool)**

Sets true for the layer to be drawable.

---------------------------------------------------------------------------------------------------
**drawlist:isDrawable(index)**

Returns true if the layer is drawable.

---------------------------------------------------------------------------------------------------
**drawlist:translate(dx,dy)**

Translates the drawlist and apply the translation factors per layer.

---------------------------------------------------------------------------------------------------
**drawlist:setTranslation(x,y)**

Sets the absolute translation.

---------------------------------------------------------------------------------------------------
**drawlist:getTranslation(x,y)**

Get the total translation.

---------------------------------------------------------------------------------------------------
**drawlist:setTransFactors(index,xfactor[,yfactor])**

Sets the x and y `default: xfactor` translation factors for the given layer.

---------------------------------------------------------------------------------------------------
**drawlist:getTransFactors(index)**

Returns two values: the first value is the x translation factor, and the second value is the y translation 
factor

---------------------------------------------------------------------------------------------------
**drawlist:iterate()**

Returns an iterator for the layers. It functions the same as **ipairs**.

---------------------------------------------------------------------------------------------------
**drawlist:callback(callback_name,...)**

Pass a callback and arguments to each layer in order. If a layer has a function with the matching name, call 
the function with the arguments (**layer[callback_name](layer,...)**)

---------------------------------------------------------------------------------------------------
**drawlist:draw(...)**

Draw all layers and pass additional arguments to each layer ( **layer:draw(...)** ).

---------------------------------------------------------------------------------------------------
**drawlist(index)**

Returns the layer at the given index