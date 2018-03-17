# Creating a menu
After installing the plugin a menu folder is created in each package.  
To create a new menu just create a new `.yml` file in this folder and the plugin will automatically detect it on reload.  
Make shure that you are using `UTF8` as file encoding.

The following section will tell you about each setting which has to be set (or can optionally be set) to configure your menu.
# The menu settings
* `title`: *(string)*  
  Fist of all you have to set the title of your menu. 
  This will be displayed in the top left corner of your menu.  
  You cann use [Formattingcodes](https://minecraft.gamepedia.com/Formatting_codes) with `&` instead of `§` to color the 
title.  
  **Example:** ``

* `height`: *(integer `>0`, `<7`)*  
  This sets how many lines of slots your menu will have.  
  **Example:** ``

* `bind`: *([quest item](https://github.com/Co0sh/BetonQuest/wiki/Reference#items))* ***-optional***   
  You can use this to bind the menu to an item, so that it opens if the player clicks while holding it.   
  The item should be defined in the items.yml and you should specify its id here. Use `packageName.id` to use items from other packages.  
  This setting is optional so you can leave it out to bind no item.  
  **Example:** ``

* `command`: *(string)* ***-optional***  
  You can use this to create a new command which opens the menu if it is executed by a player.  
  The command should only contain letters, numbers and `-`. Spaces are not allowed.  
  **Example:** ``
    
  