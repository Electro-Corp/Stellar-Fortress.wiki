# Documentation for Lua scripting
Stellar Fortress uses Lua for game scripting. 


## API
* Graphics
* UIManager



## UIManager

### `UIManager:getPanel(index)`
#### Input:
* Index of panel
#### Returns:
* A Panel 

<br> Returns a panel from and index specified. <br>
Generally called when a script wants to modify the properties of the panel it created. <br>
In this case, during the initialization of that script, it is given the index of the panel <br>
and you can use that index to retrieve it again. 

### `UIManager:setPanel(panel, index)`
#### Input:
* Panel
* Index
#### Returns:
* None

<br> Allows you to set an index to a panel. <br>
Generally called after using `UIManager:getPanel` and modifying the returned panel <br>

## Graphics
### `Graphics:getMouseX()`
#### Input:
* None
#### Returns:
* Mouse X

<br> Returns the current mouse X position 
### `Graphics:getMouseY()`
#### Input:
* None
#### Returns:
* Mouse Y

<br> Returns the current mouse Y position 