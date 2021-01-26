# Feature List of random_utils0.2.1


## Colors

<details>
<summary>Conversions</summary>

&ensp;&ensp;&ensp; RGB &#8594; HSV, HLS, YIQ  
&ensp;&ensp;&ensp; HSV &#8594; RGB, HLS, YIQ  
&ensp;&ensp;&ensp; HLS &#8594; RGB, HSV, YIQ  
&ensp;&ensp;&ensp; YIQ &#8594; RGB, HSV, HLS  
&ensp;&ensp;&ensp;These conversions take an array with 3 values and return the converted color as an array

```py
   >>> from random_utils.colors.conversions import rgb_to_hsv
   >>> rgb_to_hsv((255, 0, 255))
   array([212.5, 255. , 255. ])
```

</details>


## Funcs

<details>
<summary><code>flatten</code></summary>

&ensp;&ensp;&ensp; Flattens a list with any amount of depths into a single depth list.  
&ensp;&ensp;&ensp; Note: Returns a generator. In order to convert it into list simply use list() over the output of flatten.  

```py
   >>> from random_utils.funcs import flatten
   >>> flatten([[1, 2, 3, [4, [5], 6]], [7, [8], [9]]])
   <generator object flatten at 0x7f827a214ba0>
   >>> list(flatten([[1, 2, 3, [4, [5], 6]], [7, [8], [9]]]))
   [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

</details>

<details>
<summary><code>crash</code></summary>

&ensp;&ensp;&ensp; Crash your program, end all the threads.  
&ensp;&ensp;&ensp; Uses <code>ctypes</code>.

```py
   >>> from random_utils.funcs import crash
   >>> crash()
   Segmentation fault (core dumped)
```

</details>

<details>
<summary><code>diff</code></summary>

&ensp;&ensp;&ensp; Calculate the difference of 2 lists of the same length

```py
   >>> from random_utils.funcs import diff
   >>> print(diff([3, 1, 5], [2, 5, 6]))
   array([ 1, -4, -1])
```

</details>

<details>
<summary><code>map_range</code></summary>

&ensp;&ensp;&ensp;A function that maps a number from one range to another (linear interpolation)

```py
   >>> from random_utils.funcs import map_range
   >>> map_range(8, (0, 10), (0, 100), to_int=False)
   80.0
```

</details>

<details>
<summary><code>useless_func</code></summary>

&ensp;&ensp;&ensp;A "useless" function that returns the input. If you input multiple values it will return all of them.
</details>


## Datatypes

<details>
<summary><code>Stack</code></summary>

&ensp;&ensp;&ensp; A large class of very useful stack methods.  
&ensp;&ensp;&ensp; ```__init__(*args) -> None```: Initializes a stack  
&ensp;&ensp;&ensp; ```size() -> int```: Returns length of the stack, identical to ```len(<Stack instance>)```   
&ensp;&ensp;&ensp; ```push(element) -> None```: Appends a element to the stack  
&ensp;&ensp;&ensp; ```append(element) -> None```: Same as push  
&ensp;&ensp;&ensp; ```pop(element) -> Any```: Removes a element from the stack, returns that element  
&ensp;&ensp;&ensp; ```get_list() -> list```: Returns a list of the current stack  
&ensp;&ensp;&ensp; ```get_array() -> list```: Same as get_list  
&ensp;&ensp;&ensp; ```add(lst) -> Stack```: Extends the stack with a given list, similar to ```list.extend()```  
&ensp;&ensp;&ensp; ```extend(lst) -> Stack```: Same as add  
&ensp;&ensp;&ensp; ```sub(val) -> Stack```: Subtracts the given value from all the elements of the stack  
&ensp;&ensp;&ensp; ```mul(val, individually=True) -> Stack```: Duplicates the stack val number of times(when individually=False), or multiplies each element of the stack with the given value  
&ensp;&ensp;&ensp; ```div(val) -> Stack```: Divides each element of the stack with the give value  
&ensp;&ensp;&ensp; ```__getitem__(slice) -> Any```: Used for indexing a item of the stack, returns the element(s) at that index or slice  
&ensp;&ensp;&ensp; ```__iter__() -> iter```: Used in iterating over itself(in ```for``` loop)  
&ensp;&ensp;&ensp; ```__add__(lst) -> Stack```: Returns a extended stack with the given list  
&ensp;&ensp;&ensp; ```__sub__(val) -> Stack```: Returns a Stack with all elements subtracted from the given value  
&ensp;&ensp;&ensp; ```__mul__(val, individually=True) -> Stack```: Returns a Stack either duplicated val number of times(when individually=False), or a Stack with all elements multiplied by the given value  
&ensp;&ensp;&ensp; ```__div__(val) -> Stack```: Returns a Stack with each current element divided by the given value  
&ensp;&ensp;&ensp; ```__len__() -> int```: Returns the length of the stack  
&ensp;&ensp;&ensp; ```__repr__() -> str```: Returns a string, used for ```print```  
</details>

<details>
<summary><code>Queue</code></summary>

&ensp;&ensp;&ensp; A large class of very useful queue methods.  
&ensp;&ensp;&ensp; ```__init__(*args) -> None```: Initializes a queue  
&ensp;&ensp;&ensp; ```size() -> int```: Returns length of the queue, identical to ```len(<Queue instance>)```   
&ensp;&ensp;&ensp; ```push(element) -> None```: Appends a element to the queue  
&ensp;&ensp;&ensp; ```append(element) -> None```: Same as push  
&ensp;&ensp;&ensp; ```enqueue(element) -> None```: Same as push  
&ensp;&ensp;&ensp; ```pop() -> Any```: Removes a element from the queue, returns that element  
&ensp;&ensp;&ensp; ```dequeue() -> Any```: Same as pop  
&ensp;&ensp;&ensp; ```get_list() -> list```: Returns a list of the current queue  
&ensp;&ensp;&ensp; ```get_array() -> list```: Same as get_list  
&ensp;&ensp;&ensp; ```add(lst) -> Queue```: Extends the queue with a given list, similar to ```list.extend()```  
&ensp;&ensp;&ensp; ```extend(lst) -> Queue```: Same as add  
&ensp;&ensp;&ensp; ```sub(val) -> Queue```: Subtracts the given value from all the elements of the queue  
&ensp;&ensp;&ensp; ```mul(val, individually=True) -> Queue```: Duplicates the queue val number of times(when individually=False), or multiplies each element of the queue with the given value  
&ensp;&ensp;&ensp; ```div(val) -> Queue```: Divides each element of the queue with the give value  
&ensp;&ensp;&ensp; ```__getitem__(slice) -> Any```: Used for indexing a item of the queue, returns the element(s) at that index or slice  
&ensp;&ensp;&ensp; ```__iter__() -> iter```: Used in iterating over itself(in ```for``` loop)  
&ensp;&ensp;&ensp; ```__add__(lst) -> Queue```: Returns a extended queue with the given list  
&ensp;&ensp;&ensp; ```__sub__(val) -> Queue```: Returns a Queue with all elements subtracted from the given value  
&ensp;&ensp;&ensp; ```__mul__(val, individually=True) -> Queue```: Returns a Queue either duplicated val number of times(when individually=False), or a Queue with all elements multiplied by the given value  
&ensp;&ensp;&ensp; ```__div__(val) -> Queue```: Returns a Queue with each current element divided by the given value  
&ensp;&ensp;&ensp; ```__len__() -> int```: Returns the length of the queue  
&ensp;&ensp;&ensp; ```__repr__() -> str```: Returns a string, used for ```print```  
</details>


## Math

<details>
<summary><code>is_prime</code></summary>

&ensp;&ensp;&ensp; Check if a number is prime or not.  
&ensp;&ensp;&ensp; Input: ```int```, Output: ```bool```


```py
   >>> from random_utils.math import is_prime
   >>> is_prime(1)
   False
   >>> is_prime(15)
   False
   >>> is_prime(11)
   True
   >>> is_prime(98)
   False
   >>> is_prime(17)
   True
```

</details>

<details>
<summary><code>find_factors</code></summary>

&ensp;&ensp;&ensp; Find all the factors of a number.

```py
   >>> from random_utils.math import find_factors
   >>> find_factors(18)
   [1, 2, 3, 6, 9, 18]
   >>> find_factors(360)
   [1, 2, 3, 4, 5, 6, 8, 9, 10, 12, 15, 18, 20, 24, 30, 36, 40, 45, 60, 72, 90, 120, 180, 360]
   >>> find_factors(19)
   [1, 19]
   >>> find_factors(14, sort=False)
   [1, 2, 14, 7]
   >>> find_factors(21)
   [1, 3, 7, 21]
```

</details>

<details>
<summary><code>Vector</code></summary>

&ensp;&ensp;&ensp; A large class of very useful vector methods.  
&ensp;&ensp;&ensp; ```__init__(x=0, y=0, z=0) -> None```: Initializes a vector  
&ensp;&ensp;&ensp; ```from_degrees(degrees) -> None```: Initializes a vector with a degrees angle  
&ensp;&ensp;&ensp; ```from_radians(radians) -> None```: Initializes a vector with a radians angle  
&ensp;&ensp;&ensp; ```get_rad() -> float```: Gets the angle/direction the vector is pointing to in radians  
&ensp;&ensp;&ensp; ```get_deg() -> float```: Gets the angle/direction the vector is pointing to in degrees  
&ensp;&ensp;&ensp; ```copy() -> Vector```: Returns another instance of the vector class with same properties  
&ensp;&ensp;&ensp; ```get_mag() -> float```: Returns the magnitude of the vector  
&ensp;&ensp;&ensp; ```get_magsq() -> float```: Returns the squared magnitude of the vector  
&ensp;&ensp;&ensp; ```set_mag(mag) -> float```: Sets the magnitude of the vector to the given magnitude, preserves direction  
&ensp;&ensp;&ensp; ```normalize() -> None```: Same as set_mag(1), makes it a unit vector  
&ensp;&ensp;&ensp; ```rem(vec) -> None```: Sets remainder of a vector when it is divided by another vector  
&ensp;&ensp;&ensp; ```dist(vec) -> float```: Returns the distance between the terminal points of the vector  
&ensp;&ensp;&ensp; ```limit(min_val=None, max_val=None, axes=("x", "y", "z")) -> float```: Bounds the specified axes to the specified limits  
&ensp;&ensp;&ensp; ```get_list() -> list```: Returns as list of terminal point of the vector, ```[x, y, z]```  
&ensp;&ensp;&ensp; ```get_array() -> list```: Same as get_list  
&ensp;&ensp;&ensp; ```set_rad(radians) -> None```: Sets the angle of the vector in radians, preserves the magnitude  
&ensp;&ensp;&ensp; ```set_deg(degrees) -> None```: Sets the angle of the vector in degrees, preserves the magnitude  
&ensp;&ensp;&ensp; ```rotate_rad(radians) -> None```: Rotates the vector the given amount of radians counter-clockwise  
&ensp;&ensp;&ensp; ```rotate_deg(degrees) -> None```: Rotates the vector the given amount of degrees counter-clockwise  
&ensp;&ensp;&ensp; ```rad_between(vec) -> float```: Calculates the amount of radians between itself and the given vector  
&ensp;&ensp;&ensp; ```deg_between(vec) -> float```: Calculates the amount of degrees between itself and the given vector  
&ensp;&ensp;&ensp; ```linterp(vec, amt) -> None```: Linear interpolate the vector to the given vector by the given amount  
&ensp;&ensp;&ensp; ```add(vec) -> None```: Adds the given vector to itself  
&ensp;&ensp;&ensp; ```sub() -> None```: Subtracts the given vector from itself  
&ensp;&ensp;&ensp; ```div(scalar, floor=False) -> None```: Divides the given scalar by itself, floors result if specified  
&ensp;&ensp;&ensp; ```mult(val) -> None```: Multiplies the given scalar by itself  
&ensp;&ensp;&ensp; ```dot(vec) -> float```: Returns the value of a dot product between another vector  
&ensp;&ensp;&ensp; ```cross(vec) -> float```: Returns the value of a cross product between another vector  
&ensp;&ensp;&ensp; ```equals(vec) -> bool```: Returns whether or not the terminal points of both the vectors are the same  
&ensp;&ensp;&ensp; ```__add__(vec) -> Vector```: Returns sum of added vectors  
&ensp;&ensp;&ensp; ```__sub__(vec) -> Vector```: Returns difference of subtracted vectors  
&ensp;&ensp;&ensp; ```__truediv__(scalar) -> Vector```: Returns division of itself and scalar  
&ensp;&ensp;&ensp; ```__floordiv__(scalar) -> Vector```: Returns division of itself and scalar  
&ensp;&ensp;&ensp; ```__mul__(vec) -> Vector```: Returns product of multiplied vectors  
&ensp;&ensp;&ensp; ```__eq__(vec) -> bool```: Same as equals(vec)  
&ensp;&ensp;&ensp; ```__ne__(vec) -> bool```: Opposite of \_\_eq\_\_(vec)  
&ensp;&ensp;&ensp; ```__repr__() -> str```: Returns the string "Vector at (x, y, z)",used in the print statement  
&ensp;&ensp;&ensp; ```__iter__() -> None```: Used in iterating over itself(in ```for``` loop)  
&ensp;&ensp;&ensp; ```__getitem__(slice) -> Any```: Used when indexing a Vector, returns the element(s) at that index or slice  
</details>


## Pygame

Note: Not implemented yet. Soon will have various useful elements you can draw on a pygame surface.


## Time

<details>
<summary><code>time_this</code></summary>

&ensp;&ensp;&ensp; This is a decorator which prints out the amount of time it took a function to run.

```py
   import time
   from random_utils.time import time_this


   @time_this
   def my_func():
      time.sleep(1)

   my_func()

   # Outputs "Function: my_func, Time: 1.0011506080627441"
```

</details>