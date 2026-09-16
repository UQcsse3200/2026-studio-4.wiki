First see: [UI](https://github.com/UQcsse3200/2026-studio-4/wiki/UI) 
# Introduction
Inventory UI utilises libgdx's Scene2D class to render the relevant UI elements such as image buttons.

##  Key Components
* `InventoryDisplay.Java`- Constructs the visual grid of boxes and text on the screen using libGDX Scene2D UI widgets to create the players inventory.
* `InventoryActions.Java`- Receives user requests from the UI display and alters the backend data inside the `InventoryComponent` without directly manipulating the graphics.
* `InventoryComponent.Java`- Stores the players true inventory 

## Config
All UI skins were used by being added to `InventoryUI.atlas`, `InventoryUI.json`, and `InventoryUI.png` files found in `source/core/assets/flat-earth/skin`. This is because `InventoryUI.json` gets loaded as a `Skin` object which allows libGDX Scene2D UI widgets to use it as a skin/texture.

# Usage 

## Actions
The change page arrow has a listener attached which when pressed triggers an event for `InventoryActions` to call for the change page method found in `InventoryDisplay`. 
