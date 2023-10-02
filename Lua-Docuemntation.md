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
* A Panel <br>
Returns a panel from and index specified. <br>
Generally called when a script wants to modify the properties of the panel it created. <br>
In this case, during the initialization of that script, it is given the index of the panel <br>
and you can use that index to retrieve it again. 