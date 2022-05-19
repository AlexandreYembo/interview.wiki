### Input:
Array1 [0,3,4,31]

Array2 [4,6,30]

### Output:
Array: [0,3,4,4,6,30,31]

```js my implementation
var arr1 = [0,3,4,31];
var arr2 = [4,6,30]

function reverseString(input1, input2){
    var totalItems = (input1.length) + (input2.length);
    var newArray = [];
    var auxInput1 = 0;

     for(var i = 0; i < input2.length;){
       if(input1[auxInput1] <= input2[i] && input1[auxInput1] !== undefined){
          newArray.push(input1[auxInput1]);
	  auxInput1++;
       }
       else if(input1[auxInput1] >= input2[i] && input2[i] !== undefined){
          newArray.push(input2[i]);
	  i++;

         if(input2[i] === undefined && input1[auxInput1] !== undefined){
	   newArray.push(input1[auxInput1]);
	 }
       }
     }
     console.log(newArray);
}

```