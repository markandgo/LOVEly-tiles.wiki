## mapdata ###################################################
	
Mapdata is a subclass of the grid. It converts a map data into a useful mapdata object.

---------------------------------------------------------------------------------------------------
**mapdata.new(data[,func])**

Returns a new mapdata object. The first argument is a map data to be converted. It can be a string, array, grid, or imagedata. If the data is an array, The table field "width" and "height" must contain the dimensions of the map. If the data is a grid, the values must be indexed by rows then by columns such that **v = grid[row][column]**.

The second argument is an optional callback function for mapping values. It iterates through all values in data and call **func** to set mapdata values such that **v = func(x,y,...)**. **...** is dependent on the type of data. Note that the origin is located on the top left corner of tile (1,1).

**Callback arguments**:

For **imagedata**, the mapdata coordinates and pixel colors are passed as arguments. If no callback is given, a table is returned containing the colors such that **{r=r,g=g,b=b,a=a} = func(x,y,r,g,b,a)** (same colors return the same tables). 

For **string**, the mapdata coordinates and non-space characters and are passed as arguments. If no callback is given, **char** is returned such that **char = func(x,y,char)**. 

For **grid**/**array**, the mapdata coordinates and grid/array values are passed as arguments. If no callback is given, **v** is returned such that **v = func(x,y,v)**.

---------------------------------------------------------------------------------------------------
**mapdata.imageData(imagedata)**

Returns an iterator which iterates through all pixels. The returned values for each iteration are **x,y,r,g,b,a**. Note that top left pixel starts at (**1,1**).

---------------------------------------------------------------------------------------------------
**mapdata.string(string)**

Returns an iterator which iterates through all non-space characters. The returned values for each iteration are **x,y,char**.

---------------------------------------------------------------------------------------------------
**mapdata.array(array,width,height)**

Returns an iterator which iterates through all values in the array. The returned values for each iteration are **x,y,v**. The **width** and **height** parameters accept the dimensions of the map.

---------------------------------------------------------------------------------------------------
**mapdata.grid(grid)**

Returns an iterator which iterates through all values in the grid. The returned values for each iteration are **x,y,v**. The grid is row ordered such that **v = grid[y][x]**.

---------------------------------------------------------------------------------------------------
**mapdata.iterateData(data)**

Autodetects the data type and returns one of the above iterators.