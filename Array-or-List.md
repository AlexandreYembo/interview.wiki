1. Organize items sequentially

| Indice| Item|
| --- | --- |
| 0 | Pineapple |
| 1 | Apple |
| 2 | Orange|
| 3 | Banana|

2. Probably the simplest and most widely used data structures.

3. Least amount of rules

4. Store in contiguous memory, that is in order

5. Have the smallest footprint of any data structure.

# Operation performance:

| lookup  |  O(1)| Constant time (Super fast)|
| ------------- | ------------- | --------|
|**push**|  **O(1)**  | **Constant time (Super fast)**|
| **insert**|**O(n)** | **Linear time**|
| **delete**|**O(n)** |**Linear time** |

## Example:
```js
const strings = ['a', 'b', 'c', 'd'];



```
In system that is 32 bits, for each letter we store 4 shelves, it means that for the array that has a size = 4 we will store `4*4 = 16 bytes`.

```
var a = 1;

memory:
| Indice  |  number of bits| total of bits| variable stored|
| ------- | ------| --------|
|0| 00000000| 8 bits| **a = 1**|
|1| 00000000| 8 bits|**a = 1**|
|2| 00000000| 8 bits|**a = 1**|
|3| 00000000| 8 bits|**a = 1**|
|4| 00000000| 8 bits|-------- |
|5| 00000000| 8 bits|-------- |
|6| 00000000| 8 bits|---------|
|7| 00000000| 8 bits|---------|

```
