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



**`arrayPack.cloneArray(myVector)`**:
* Returns a new copy of the array given as parameter.


 _***The static arrays are not really static, in fact the are just normal arrays initialized at 0**_

***

## How to delete arrays
ArrayPack doesn't have a function to physically remove an array, it acts on the elements of the array.

**`arrayPack.emptyStaticArray(myVector)`**:
* If the array is inizialized, this function will set all of his values to 0 if the array contains integer, otherwise it will set them to 0.0.


**`arrayPack.emptyDynamicArray(myVector)`**:
* If the array is inizialized, this function will remove all array's elements except for the one with index 0.


## How to basically manipulate arrays' data
In this section will be described some function to manipulate array's data.

**`arrayPack.printArray(myVector)`**:
* If the array is inizialized, this function will print on terminal all of his values, one per line.

**`arrayPack.fillStaticArray(myVector, typeOfData)`**

and

**`arrayPack.fillDynamicArray(myVector, typeOfData, numberOfElementsToInitialize)`**:
* These functions will fill the given array with random data of the given type. If the array is static, the first function will set all the values to random ones, if the array is dynamic, in the second function you will have to specify the number of element to inizialize.

**`arrayPack.deleteDuplicates(myVector)`**:
* If the array is inizialized, this function return an array, which is the given one, but without any duplicate value inside. For instance `a = [1,3,4,3,7,4]` will become `a = [1,3,4,7]`

**`arrayPack.reverseInNewArray(myVector)`**:
* This function will return the given vector, but reversed.

## How to check arrays' states

**`arrayPack.isStaticEmpty(myVector)`**

and

**`arrayPack.isDynamicEmpty(myVector)`**:
* These functions will check if the given vector is empty and return true or false accordingly. in the static case, it will check that every value is 0; in the dynamic case, it will check if the array has a length

**`arrayPack.isFull(myVector)`**:
* This function will check if the given vector is full and return true or false accordingly. in the static case, it will check that every value is not 0.