1. Library: a collection of functions that you can use in your own program, for example, if you want to use random numbers in your list. You can type _ran(list)_ which saved much time. 
2. Dependencies: A program depends on another program, for example, if we use flash to build a game, then the game cannot leave the flash environment(like google had banned flash which cause the flash game cannot run on google, or If your computer doesn't have flash, then you can't run the flash game). Or If my website's function is based on an API of another website, and the website was banned, the API will not work which causes my website doesn't work too. That is dependencies.
3. Import: allows users to transfer data from one to another object. For example, in the Blender, we can see a button name import, and it allows users to transfer the 3D model from one program to another. And we can also see the word "Import" in many places like some websites or software.

```
import requests
from flask import render_template
from __init__ import app
from crud.app_crud import app_crud
from crud.app_crud_api import app_crud_api