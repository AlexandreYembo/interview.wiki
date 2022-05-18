A function that reverses any string. Ex:

Alexandre -> erdnaxelA

### Implementation
```js
function reverse(input){
   //validate input
   if(!input || input.length < 2 || type of input !== 'string'){
     return 'not valid'
   }
   const backwards = [];
   const totalCharacters = input.length -1;
   for (let i = totalCharacters ; i >= 0; i --){
     backwards.push(input[i]);
   }
   return backwards.join('');
}
```

### Implementation in a better way, more readable
```js
function reverse(input){
   return input.split('').reverse().join(''); // it will reverse the string
}
```

### Another cleaner way
```js
const reverse => input) => input.split('').reverse().join(''); // it will reverse the string
```

### Another cleaner way you can use spread operator [...myArray]
```js
const reverse => input) => [...input].reverse().join(''); // it will reverse the string
```