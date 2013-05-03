The loader module is for saving and loading maps/atlases/drawlists. It uses **love.filesystem** for saving and loading files. For map or atlas tile properties with type `table`, only strings, booleans, and numbers are saved as keys or values. The same limitation applies to a non `table` property.

---------------------------------------------------------------------------------------------------
**loader.saveAtlas(atlas,path)**

Saves the atlas to the specified path and filename. Returns true if successful, else it returns a second value as an error message.

---------------------------------------------------------------------------------------------------
**loader.loadAtlas(path)**

Loads the atlas from the specified path and filename. If there was an error, return nothing.

---------------------------------------------------------------------------------------------------
**loader.saveMap(map,path)**

Saves the map to the specified path and filename. It also saves the atlas; the name and location of it is dependent on using the optional **setAtlasPath**. **setImagePath** must also be used so the loader can find the image when loading a map. The function returns true if the map is saved, else it returns a second value as an error message.

---------------------------------------------------------------------------------------------------
**loader.loadMap(path)**

Loads the map from the specified path and filename. If there was an error, return nothing.

---------------------------------------------------------------------------------------------------
**loader.saveDrawList(drawlist,path)**

Saves the drawlist to the specified path and filename. It also saves each map layer and atlas; non-map layers are ignored. The name and location of a map depends on using the optional **setLayerPath**. The function returns true if the map is saved, else it returns a second value as an error message.

---------------------------------------------------------------------------------------------------
**loader.loadDrawList(path)**

Loads the drawlist from the specified path and filename. If there was an error, return nothing.