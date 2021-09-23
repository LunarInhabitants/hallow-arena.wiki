# Adding a map to the map pool

Adding a map to the available map pool is a three step process.

## Make sure the scene is built

The first step is ensuring that the scene is actually built at all. To do this, open up your scene, then go to File -> Build Player Settings. In the window that pops up, click 'add currently open scenes', then note down the number next to your scene in the list.

## Create a map definition file

Next we need a map definition file. This contains metadata that can then be used by the UI. Ideally, this should be placed next to your scene, and can be named the same. To create a map definition asset, right click in the asset browser then go to 'Hallow Arena/Maps/Map Definition' to create it. When selected, enter info about your map, and specify the map build index as gathered from the previous step.

## Add map definition to the Game Database

Last step is to add the map definition to the [[Game Database]]. Select the game database asset at the root of the 'prefabs' director, then in 'Available Maps', add your new map definition to the list. The main menu and other places that details maps will now be able to see and load your map.