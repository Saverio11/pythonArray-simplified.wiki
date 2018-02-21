# Brief introduction
The generic module implements basic functions for array manipulation such as creation, destruction and status check.
Let's start with array creation.

## How to create arrays
ArrayPack supports two type of data for arrays, which are integer and floating point numbers.
Moreover it supports two different kind of arrays: static and dynamic.

**`arrayPack.newStaticArray(typeOfData, length)`**:
* Returns a new empty* static array with type based on the typeOfdata parameter and a length. typeOfdata takes a character, 'i' for integer or 'f' for floating points.


**`arrayPack.newDynamicArray(typeOfData)`**:
* Returns a new empty dynamic array with type based on the typeOfdata parameter and no length. typeOfdata takes a character, 'i' for integer or 'f' for floating points.


 _***The static arrays are not really static, in fact the are just normal arrays initialized at 0**_

***

## How to delete arrays
ArrayPack doesn't have a function to physically remove an array, it acts on the elements of the array.

**`arrayPack.emptyStaticArray(myVector)`**:
* If the array is inizialized, this function will set all of his values to 0 if the array contains integer, otherwise it will set them to 0.0.


**`arrayPack.emptyDynamicArray(myVector)`**:
* If the array is inizialized, this function will remove all array's elements except for the one with index 0.