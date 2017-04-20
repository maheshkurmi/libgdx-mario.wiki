Welcome to the libgdx-mario wiki!

## Help for Map Editor
![Screen shot Map Editor](https://preview.ibb.co/hvKKMQ/Screen_Shot_2017_04_20_at_12_45_03_PM.png)
### Map Layout
Map for any level consists of 3 maps(defined in text files) 
1. map3:  main map(characters and tiles in this map only collide with creatures and Mario) 
1. fore3: foreground map 
1. back3: background map
### Import map in Gui Editor
Editor can be opened by running file /libgdx-mario/java-mario-src/com/shikhar/mario/editor/Gui.java.
Now use main menu>>open to open map file , you can choose any of above 3 map file, it will automatically load all 3 files.
### Editing maps
* Select tool from tollbar and click on map area to add the item/creature to map. 
* Right click on the item to remove it from map
* Background and foreground maps can be added by hiding other 2 maps from toolbar toggle buttons names as BM, MM and FM. For example to edit BM, hide MM and FM. 
### Testing and saving Maps
Map can be tested on fly by clicking run menu, once you are satisfied click save to overwrite all 3 map loaded
