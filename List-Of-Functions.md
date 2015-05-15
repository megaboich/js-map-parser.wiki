##Javascript Parser Functionality Guide
 
###Tree of functions
 The main panel of plugin is used to quick navigation - on double click on the function name Visual Studio set a input focus to that function.
 Main panel contains also a "Task List" section that become available if you have `//TODO:` comments in your code. 

![](https://github.com/megaboich/jsparser/blob/master/site/vs2010_errors_tasklist.png)

 In top menu of panel you can find error checking and access to various settings.

![](https://github.com/megaboich/jsparser/blob/master/site/panel_top_menu.png)

###Loading comments
 Comments are loaded and show on mouse over on function in tree.

![](https://github.com/megaboich/jsparser/blob/master/site/screen2.png)

###Runtime source support
 It is very useful in debug mode.

![](https://github.com/megaboich/jsparser/blob/master/site/screen5.png)

###Inline scripts support
 Support of `<script></script>` blocks in non-js files (*`*`.html*, *`*`.aspx*, etc)

![](https://github.com/megaboich/jsparser/blob/master/site/vs2010_html.png)

###Marks
 You can set mark to any function. This marks are saved when Visual Studio restarted and allows to remember some points in the large scripts. 

![](https://github.com/megaboich/jsparser/blob/master/site/vs2010_marks.png)

 You also can customize font of marks. 

![](https://github.com/megaboich/jsparser/blob/master/site/MarksFontStyle.png)
![](https://github.com/megaboich/jsparser/blob/master/site/SettingsUI.png)

###Find
 Search in active javascript file. If you use Camel or Pascal naming then
 you can find your function by capital letters.

![](https://github.com/megaboich/jsparser/blob/master/site/screen_FindExample.png)

 Also you can configure hotkey.

![](https://github.com/megaboich/jsparser/blob/master/site/screen_define_shortcut.png)

###Show parameters in function chain
 Usable when anonymous function is attached by jQuery.

![](https://github.com/megaboich/jsparser/blob/master/site/DisplayParametersInFunctionChain.png)