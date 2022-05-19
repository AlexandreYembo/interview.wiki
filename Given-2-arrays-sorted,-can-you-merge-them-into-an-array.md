### Input:
Array1 [0,3,4,31]

Array2 [4,6,30]

### Output:
Array: [0,3,4,4,6,30,31]

### My implementation:
```js 
var arr1 = [0,3,4,31];
var arr2 = [4,6,30]

var arr1 = [0,3,4,7,14,31,51,56,38,94];
var arr2 = [4,6,30,95]
function reverseString(input1, input2){
    var totalItems = (input1.length) + (input2.length);
    var newArray = [];
    var auxInput1 = 0;

     for(var i = 0; i < input2.length;){
	 //the item in the current position of array1 is less then array2, add value to the array1
       if(input1[auxInput1] <= input2[i] && input1[auxInput1] !== undefined){
          newArray.push(input1[auxInput1]);
	  auxInput1++;
       }
	  //the item in the current position of array2 is less then array1, add value to the array2
       else if(input1[auxInput1] >= input2[i] && input2[i] !== undefined){
          newArray.push(input2[i]);
	  i++;
        
	 //at the very end we validate, array2 is undefined, means that we are in the out of range index, so we also compare the array1, if still has item, we add to the last position of the array
         if(input2[i] === undefined && input1[auxInput1] !== undefined){
	   newArray.push(input1[auxInput1]);
	 }
       }
	//We also make sure that if the array1 is undefined but we still in the index range of the second array, we add the items, until the very last index of the array 2
       else if(input1[auxInput1] === undefined){
	   newArray.push(input2[i]);
 	  i++;
	 }
     }
     console.log(newArray);
}
```
This function has a big O(n)

###  Another alternative (better way)
```js
function mergeSortedArray(array1, array2){
  const mergedArray = [];

  let array1Item = array1[0];
  let array2Item = array2[0];
  let i = 1;
  let j = 1;

  //Check inputs
  if(array1.length === 0){
      return array2;
  }

   if(array2.length === 0){
      return array2;
  }

  while(array1Item || array2Item ){
    if(!array2Item || array1Item < array2Item){
        mergedArray.push(array1Item);
        array1Item = array1[i];
        i++;
    }else {
       mergedArray.push(array2Item);
       array1Item = array2[j];
       j++;
    }
  }

  return mergedArray;
}
```