* Blueprints
1. Blueprints: this allows programmers to separate some of the functions from main.py to a new python file which made the code cleaner and easier to edit. They function like modules
Example: we can see in this picture that we have multiple python file which separated the code and made the code cleaner and easier to edit.
![](https://drive.google.com/uc?export=view&id=1IeOK9xjJk_GSgtSMtMsptzoqXJNCFY7L)

At the start of our website's main.py, we import these blueprints

```from crud.app_crud import app_crud

from crud.app_crud_api import app_crud_api