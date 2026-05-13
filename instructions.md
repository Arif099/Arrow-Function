Here's a simple program that demonstrates using an arrow function to create an even numbers filter:

## Steps
1. Create an array of numbers named `numbers` with the values `[1, 2, 3, 4, 5, 6]`.
```javascript
const numbers = [1, 2, 3, 4, 5, 6];
```
2. Use the `filter` array method with an arrow function to filter out even numbers.
```javascript
const evenNumbers = numbers.filter(number => number % 2 === 0);
```
3. Use `console.log` to output the filtered `evenNumbers` array using template literals.
```javascript
console.log(`Even numbers: ${evenNumbers}`);
```
Output:
```
Even numbers: 2,4,6
```
Here's the link to the MDN documentation for arrow functions: [Arrow functions - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)

<details>
<summary>Full Code</summary>

```javascript
const numbers = [1, 2, 3, 4, 5, 6];

const evenNumbers = numbers.filter(number => number % 2 === 0);
console.log(`Even numbers: ${evenNumbers}`);
```
</details>