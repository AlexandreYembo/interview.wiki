# 1- Given 2 arrays, create a function that let's a user know (true/false) whether these two arrays contain any common items.

For example:

**const array1 = ['a', 'b', 'c', 'x']**

**const array2 = ['z', 'y', 'i']**

should return `false`

**const array1 = ['a', 'b', 'c', 'x']**

**const array2 = ['z', 'y', 'x']**

should return `true`

#### Solution:

1- we will have 2 parameters (arrays) and the function will return **true/false**

2- Do we have time, space and memory? How large will the array get? arrays(no limit)

3- come up with a brutal solution that is** not the most efficient**, but brings the result

```js
const array1 = ['a', 'b', 'c', 'x'];
const array2 = ['z', 'y', 'x'];

function containsCommonItem(arr1, arr2){
   for(let i = 0; i < arr1.length; i++){
       for(let j = 0; j < arr2.length; j++){
           if(arr1[i] == arr2[j]){
               return true;
           }
       }
   }
   return false;
}

containsCommonItem(array1, array2);
```

4- This approach is not the best (we have nested loop that is the `bigO O(a*b) = O(n^2)`)

5- A better solution:

a) create a function that takes the first array and convert to an object. This object will contain:

```json
{
 "a": true,
 "b": true,
 "c": true,
 "x": true
}
```

b) the implementation will be:

```js
const array1 = ['a', 'b', 'c', 'x'];
const array2 = ['z', 'y', 'x'];

function containsCommonItem(arr1, arr2){
    let myObj = {};
    for(let i = 0; i < arr1.length; i++){  //create object where properties === items in the array
        if(!myObj[arr1[i]]){
           const item = arr1[i];
           map[item] = true;
        }
    }

    for(let j = 0; j < arr2.length; j++){
       if(myObj[arr2[j]]){
          return true;
       }
    }
   return false;
}

containsCommonItem(array1, array2);
```

The big O of this function considering  **Time Complexity** will be `bigO = O(a+b)`

The big O of this function considering  **Space Complexity** will be `bigO = O(a)`

#### The space complexity is more heavy, because we are creating an object, and then adding the item one by one to the object, however, time complexity is light because we are not increasing the number of operation when the arrays grow.

### Now to make it more simple and readable, the result will be:
```js
function containsCommonItem(arr1, arr2){
   return arr1.some(item => arr2.includes(item));
}
```