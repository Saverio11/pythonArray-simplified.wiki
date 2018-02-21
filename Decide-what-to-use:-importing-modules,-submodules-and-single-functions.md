# Importing the package in the code

**Before you write the code, make sure that the arrayPack is in the same folder of the program you'll write.**

The structure of the package is this:
***
![Structure of the package](https://image.ibb.co/hkeBYH/Array_Pack.png)
***
Now, depending on what you need, you'll have to import the package in the script.
If you want to use all the functionality just import everything by typing:

```python
import arrayPack
```
If you want to use just a module, a submodule or a single function use:

```python
from arrayPack import generic as arr # import just the generic module
from arrayPack.sorting import sortAndSearch as sort # import just the sorting module
from arrayPack.stack import stack as st # import just the stack module
```
_The **Generic** module contains function to create, delete and manipulate arrays in python;_

_the **sortAndSearch** module implements 5 kind of sorting algorithms, 2 kind of research algorithms and a related function;_

_the **stack** module adds the "Stack" class._


Now you are ready to use the package!