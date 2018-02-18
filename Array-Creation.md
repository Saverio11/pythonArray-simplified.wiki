# Array Creation
After you imported the generic module in your code you can start to use arrays.

You can create both static and dynamic arrays*:

**Static Arrays:**

```python
arrayStaticInteger = creaArrayIntStatico(n_elementi)
arrayStaticFloat = creaArrayFloatStatico(n_elementi)
# n_elementi takes an integer greater than 0 that is going to be the length of the array you're creating
```

**Dynamic Arrays:**

```python
arrayDynamicInteger = creaArrayIntDinamico()
arrayDynamicFloat = creaArrayFloatDinamico()
# These function take no parameters
``` 


_*The static arrays are not really static, in fact the are just normal arrays initialized with -1 in all the array's cells with index smaller than n_Elementi_