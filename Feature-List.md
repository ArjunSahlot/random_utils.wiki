# Feature List

## Colors

<details>
<summary>Conversions</summary>

&ensp;&ensp;&ensp; RGB &#8594; HSV, HLS, YIQ
&ensp;&ensp;&ensp; HSV &#8594; RGB, HLS, YIQ
&ensp;&ensp;&ensp; HLS &#8594; RGB, HSV, YIQ
&ensp;&ensp;&ensp; YIQ &#8594; RGB, HSV, HLS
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
&ensp;&ensp;&ensp; ```[[1, 2, 3, [4, [5], 6]], [7, [8], [9]]]``` &#8594; ```[1, 2, 3, 4, 5, 6, 7, 8, 9]```
</details>

<details>
<summary><code>crash</code></summary>

&ensp;&ensp;&ensp; Crash your program, end all the threads.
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