# Feature List of random_utils0.1.2


## Colors

<details>
<summary>Conversions</summary>

&ensp;&ensp;&ensp; RGB &#8594; HSV, HLS, YIQ
<br>
&ensp;&ensp;&ensp; HSV &#8594; RGB, HLS, YIQ
<br>
&ensp;&ensp;&ensp; HLS &#8594; RGB, HSV, YIQ
<br>
&ensp;&ensp;&ensp; YIQ &#8594; RGB, HSV, HLS
<br>
&ensp;&ensp;&ensp;These conversions take an array with 3 values and return the converted color as an array
```py
   >>> rgb_to_hsv((255, 0, 255))
   array([212.5, 255. , 255. ])
```
</details>


## Funcs

<details>
<summary><code>flatten</code></summary>

&ensp;&ensp;&ensp; Flattens a list with any amount of depths into a single depth list.
<br>
&ensp;&ensp;&ensp; ```[[1, 2, 3, [4, [5], 6]], [7, [8], [9]]]``` &#8594; ```[1, 2, 3, 4, 5, 6, 7, 8, 9]```
</details>

<details>
<summary><code>crash</code></summary>

&ensp;&ensp;&ensp; Crash your program, end all the threads.
<br>
&ensp;&ensp;&ensp; Uses <code>ctypes</code>.
</details>

<details>
<summary><code>diff</code></summary>

&ensp;&ensp;&ensp; Calculate the difference of 2 lists of the same length
```py
   >>> print(diff([3, 1, 5], [2, 5, 6]))
   array([ 1, -4, -1])
```
</details>

<details>
<summary><code>map_range</code></summary>

&ensp;&ensp;&ensp;A function that maps a number from one range to another (linear interpolation)
```py
   >>> map_range(8, (0, 10), (0, 100), to_int=False)
   80.0
```
</details>

<details>
<summary><code>useless_func</code></summary>

&ensp;&ensp;&ensp;A "useless" function that returns the input. If you input multiple values it will return all of them.
</details>


## Math

<details>
<summary><code>is_prime</code></summary>

&ensp;&ensp;&ensp; Check if a number is prime or not.
&ensp;&ensp;&ensp; Input: ```int```, Output: ```bool```
```py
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
<summary><code>vector</code></summary>

A large class of very useful vector methods.
<br>
&ensp;&ensp;&ensp; ```__init__(x=0, y=0, z=0)```: Initializes a vector.
&ensp;&ensp;&ensp; ```from_degrees(degrees)```: Initializes a vector with a degrees angle.
&ensp;&ensp;&ensp; ```from_radians(radians)```: Initializes a vector with a radians angle.
</details>
