# Creating a menu
After installing the plugin a menu folder is created in each package.
To create a new menu just create a new `.yml` file in this folder and the plugin will automatically detect it on reload.
The id which can be used to identify each menu will be the same as the filename, but without the `.yml` extension.
Therefore you shouldn't use `.` characters in the filename.
Make shure that you are using `UTF8` as file encoding.
You can check if the syntax of your config is correct by using [this tool](http://www.yamllint.com/).

The following section will tell you about each setting which has to be set (or can optionally be set) to configure your menu.
# The menu settings
* `title`: *(string)*  
  Fist of all you have to set the title of your menu. 
  This will be displayed in the top left corner of your menu.
  You can use [Formattingcodes](https://minecraft.gamepedia.com/Formatting_codes) with `&` instead of `§` to color the 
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
    
* `open_conditions`: *(string)* ***-optional***  
  You can add a list of conditions, each one separated by a `,` which all have to be true to open the menu with a bound item or a bound command. Use `packageName.id` to use conditions from other packages and `!` before the id to invert the condition.   
  **Example:** ``

* `items`: *(configuration section)*   
  In this section you define the items which should be displayed in the menu.
  Have a look at [the items section](#the-items-section) part of the wiki which is covering this topic.

* `slots`: *(configuration section)*   
  In this section you define which items form the `items` sction should be displayed in which slot.
  Have a look at [the slots section](#the-slots-section) part of the wiki which is covering this topic.

## The `items` section
The items section contians all items which should be displayed in the menu, defined as individual sections of the config.  
Each item has the following settings:

* `item`: *([quest item](https://github.com/Co0sh/BetonQuest/wiki/Reference#items))*  
  The id of a quest item as defined in the `items.yml`. This item will be displayed in the menu.
  Use `packageName.id` to display the item from another package.   
  **Example:** ``

* `amount`: *(variable number)*  ***-optional***  
  The size of the stack that will be displayed in the menu.
  You can also use [variables](https://github.com/Co0sh/BetonQuest/wiki/Variables-List) here to have the amount based on  a variable. Amount is optional so you can leave it out to have a stack size of `1`.  
  **Example:** ``

* `condition`/`conditions`: *(string)*  ***-optional***  
   You can define one or multiple conditions (seperated by `,`) which all have to be true so that the item is displayed in the menu. Use `packageName.id` to use conditions from other packages and `!` before the id to invert the condition.  
  **Example:** ``  
  
* `click`: *(string)*  
  You can define events (each one separated by `,`) that are run whenever the item is clicked. Use `packageName.id` to use events from other packages.  
  **Example:** ``    

  If you want to have other events when you left click than when you right click create a section with the two settings:  
   * `left`: events that are run on left click
   * `right`: events that are run on right click

  **Example:** 
  ```
  click:
      left: 'give_xp,msg_give_xp'
      right: 'take_xp,msg_take_xp'
  ```    
* `close`: *(boolean)* ***-optional***   
  If the menu should close after the item was clicked. If this is not set the `default_close` value from the plugins config will be used.  
  **Example:** ``

*  `text`: *(list of strings)*  
  In the text section you can specify the text that is displayed if you hover over the item.
  The lore and the display name of the item specified in `items.yml` will be overwritten by this. 
  You can use [formatting codes](https://minecraft.gamepedia.com/Formatting_codes) with `&` and [variables](https://github.com/Co0sh/BetonQuest/wiki/Variables-List)
  
   **Example:**
   ```
   text:
       - ' '
       - ' '
   ```
   Also like the text in conversations you can provide translations for all languages:
   ```
   text:
      en:
         - ' '
         - ' '
      de:
         - ' '
         - ' '
   ```

### An example for a `items` section:
```yml
items:
```
## The `slots` section
In the slots section you define which items from the items section should be displayed in which slot.
You can also assign multiple items to the same slot and use conditions in [the items section](#the-items-section) specify which one should be used.
If you assign multiple items the first one for which all conditions are true will be displayed.

### An example for a `slots` section:
```yml
slots:
```

# Example menu

```yml




```

