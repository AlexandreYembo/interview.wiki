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
Given an array:
```js
const myArray = ['a', 'b', 'c', 'd'];
```
### Push
Add a new item to the end of the array
```js
myArray.push('e'); 
```
Time complexity = O(1)

['a', 'b', 'c', 'd', 'e']

### Pop
Remove the last item from the array
```js
myArray.pop();
```
['a', 'b', 'c']

Time complexity = O(1)

### Unshift
Add the item at the beginning of the array. This function realocate all the elements that are allocated for the index in the memory, because we are adding an item to the beginning, it means that we are performing a looping.
```js
myArray.unshift('x'); 
```
Time complexity =  O(n)

['x', 'a', 'b', 'c', 'd']

### Splice
Add the item to the middle of the array. Splice(index, number of items to be deleted, items to be added)

This function replace the item that was specified in the function and shift the rest of items to the next positions
```js
myArray.splice(2, 0, 'x')
```

Time complexity =  O(n/2) = O(n)

['a', 'b', 'x', 'c', 'd']

**O(n/2) means because when we splice to add the value in a specific position, we perform only half of the operation, however we remove the constants and the time complexity will be O(n)**

***

In system that is 32 bits, for each letter we store 4 shelves, it means that for the array that has a size = 4 we will store `4*4 = 16 bytes`.

```
var a = 1;
```
This variable will take **4 bytes** of the memory

### Memory store:

| Indice (Shelve)  |  number of bits| total of bits| total of bytes| variable stored|
| ------- | ------| --------|---------|--------|
|0| 00000000| 8 bits| 1 byte | **a = 1**|
|1| 00000000| 8 bits| 1 byte |**a = 1**|
|2| 00000000| 8 bits| 1 byte |**a = 1**|
|3| 00000000| 8 bits| 1 byte |**a = 1**|
|4| 00000000| 8 bits| 1 byte |-------- |
|5| 00000000| 8 bits| 1 byte |-------- |
|6| 00000000| 8 bits| 1 byte |---------|
|7| 00000000| 8 bits| 1 byte |---------|

# Static Arrays vs Dynamic Arrays
### Static Arrays 
Are defined with size fixed, you will need to specify t he number of elements that your array will have.

Arrays are allocated with adjacent blocks of memory when they are created, there is not guarantee that after allocating that you can keep adding items on, specially in order.

| lookup  |  O(1)| Constant time (Super fast)|
| ------------- | ------------- | --------|
|**push**|  **O(1)**  | **Constant time (Super fast)**|
| **insert**|**O(n)** | **Linear time**|
| **delete**|**O(n)** |**Linear time** |

### Dynamic Arrays
Allows us to copy and rebuild an array at a new location, which with more memory.

Examples:

In C++:

```c++
int a[20]; //Array has a space of 20 items
int b[5] {1,2,3,4,5} // Static Array
```

In Javascript we never allocate memory, so we do not need to care about, because it works with Dynamic Arrays

| lookup  |  O(1)| Constant time (Super fast)|
| ------------- | ------------- | --------|
|**append**|  **O(1)** or O(n)  | **Constant time or Linear time**|
| **insert**|**O(n)** | **Linear time**|
| **delete**|**O(n)** |**Linear time** |

### Append
Time complexity = O(1) / O(n)

When we have 4 blocks of space, and we add another letter, it is going to loop to the items in the array, it will copy them and will move to a different location now with 8 blocks of space. So when we have this lopping the operation becomes `O(n)`
['a', 'b', 'c', 'd', 'e']

append:
['a', 'b', 'c', 'd', 'e', x, '', '', '']

<details>
  <summary>Implementing an array from Scratch in Javascript</summary>

```js
class MyArray {
  constructor() {
    this.length = 0;
    this.data = {};
  }

  get(index){
    return this.data[index];
  }

  push(item){
    this.data[this.length] = item;
    this.length++;
    return this.length;
  }

  pop(){
    const lastItem = this.data[this.length-1);
    delete this.data[this.length-1];
    this.length--;
    return lastItem;
  }

  delete(index){
    const item = this.data[index];
    this.shiftItems(index);
    return item;
  }

  shiftItems(index){
    for(let i = index; i < this.length-1; i++){
      this.data[i] = this.data[i+1];
    }
    delete this.data[this.length-1];
    this.length--;
  }
}
```