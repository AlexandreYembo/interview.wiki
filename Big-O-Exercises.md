# Twitter case
### Considering that your boss asked to you to create a algorithm that I will take the first and the last tweets, considering everything that was learnt about Big notation, what would be a good solution, considering the time complexity?

```js
//Find 1st, Find nth...

const array = ['tweet 1', 'tweet 2', 'tweet 3', 'tweet 4', 'tweet 5', 'tweet 6'
'tweet 7', 'tweet 8', 'tweet 9', 'tweet 10', 'tweet 11']

array[0]; //O(1)
array[array.length-1] //O(1)
```

The big O of this operation is **O(1)**

***

### Then your boss ask you to create an algorithm to compare the dates or tweets:
```js
//Find 1st, Find nth...

const array = [{
  tweet: 'tweet 1'
  date: 2012
},{
  tweet: 'tweet 2'
  date: 2014
},
{
  tweet: 'tweet 3'
  date: 2018
}]
```
The big O of this operation is **O(n^2)**. The reason is because we will need to create a nested loop in order to compare the date. So this is a problem and we can come up with an alternative solution, more scalable code.

***
What is the Big O of this code?
```js
'HiIAmYourBigO'.length
```
It will depending on the language that you are working on, but in fact you have to consider that depending on the language, the **length** can go one caracter per time counting one by one.
However in javascript we are accessing this as property `length` instead of a function `length()` and for javascript this case the big O is **O(1)**.

