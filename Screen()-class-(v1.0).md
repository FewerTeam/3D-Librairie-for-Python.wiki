# Usage
This class allow you to have the screen where the 3D objects will be.
For import the file where it is : 

`from screen import *`

## Instance it : 

`screen = Screen(width, height, title, background="white")`

## Arguments : 

`width` : the width of the "screen" ;

`height` : the height of the "screen" ; 

`title` : the title of the "screen" ;

`background` : the background color of the "screen".

**Other arguments do nothing in this version.**

## Methods

`Screen.addquitbutton(text)` add a button to the screen, with the text `text`. When you click on it, the screen is destroyed. Return 1 if succes, else return 0.

`Screen.removequitbutton()` remove the quit button. Return 1 if succes, else return 0.

`Screen.mainloop()` show the screen. It freeze everythings except the librairie (loop). For stop it : Ctrl + c in the terminal, click on the quit button if created or close the screen with the crow.

`Screen.add_object(object3d)` add an object to the screen and reload it (`Screen.reload()` is called), **but don't recall `Screen.build()`**)