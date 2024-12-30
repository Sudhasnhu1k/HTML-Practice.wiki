## 1. Unique Array

**Unique Array Using Set Method **
const array = [1,1,2,3,4,4,5];

const uniqArray = [...ne Set(array)]; 
console.log("uniqArray"); // [1, 2, 3, 4, 5]
1. new Set(array) creates a new Set from the array, which automatically removes duplicates.
2. [...new Set(array)] converts the Set back into an array using the spread operator (...).

**Using filter() and indexOf():**

const array = [1, 1, 2, 3, 4, 4, 5]; or const array = [1, b, 2, b, 4, 4, 5];
const uniqArray = array.filter((value, index, self) => self.indexOf(value) === index);

Explanation:

1. array.filter() iterates over each element of the array.
1. self.indexOf(value) finds the first occurrence of value in the array.
1. If the current index is the same as the first occurrence, it means the value is unique, so it is included in the filtered result.
 **Using a for loop and a helper array:**

const array = [1, 1, 2, 3, 4, 4, 5];
const uniqArray = [];
for (const value of array) {
  if (!uniqArray.includes(value)) {
    uniqArray.push(value);
  }
}
console.log(uniqArray);   // Outputs the unique array
Explanation:

1. We create an empty uniqArray.
1. We loop through each value of the original array and check if that value is already in the uniqArray using includes().
1. If it's not in uniqArray, we add it to the array.

## 2. Reverse The String "ABCDE"

const array = "ABCDEF";

//const reversed = array.split('').reverse().join('');

let reversed = '';
for (let i = array.length - 1; i >= 0; i--) {
  reversed += array[i];
}
console.log(reversed);