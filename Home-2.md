### 1. Unique Array [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)

* Unique Array Using Set Method
`const array = [1,1,2,3,4,4,5];`

`const uniqArray = [...new Set(array)]; `
`console.log("uniqArray"); // [1, 2, 3, 4, 5]`

1. new Set(array) creates a new Set from the array, which automatically removes duplicates.
2. [...new Set(array)] converts the Set back into an array using the spread operator (...).

* Using filter() and indexOf():

`const array = [1, 1, 2, 3, 4, 4, 5]; or const array = [1, b, 2, b, 4, 4, 5];`
`const uniqArray = array.filter((value, index, self) => self.indexOf(value) === index);`

Explanation:

* array.filter() iterates over each element of the array.
* self.indexOf(value) finds the first occurrence of value in the array.
* If the current index is the same as the first occurrence, it means the value is unique, so it is included in the filtered result.


* **Using a for loop and a helper array:**

`const array = [1, 1, 2, 3, 4, 4, 5];`
`const uniqArray = [];`
`for (const value of array) {`
  `if (!uniqArray.includes(value)) {`
    `uniqArray.push(value);`
  `}`
`}`
`console.log(uniqArray);   // Outputs the unique array`

### 2. Reverse The String "ABCDE" [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)

const array = "ABCDEF";

* `const reversed = array.split('').reverse().join('');`

* `let reversed = '';`
`for (let i = array.length - 1; i >= 0; i--) {`
  `reversed += array[i];`
`}`
`console.log(reversed);`

### 3. Using Map update the newArray with the last array [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)

`const array = [1, 2, 3, 9, 12];`
`let totalSum = 0;`
`const newArray = array.map(num => totalSum += num);`

`console.log(newArray); // [1, 3, 6, 15, 27]`

### 4. Reverse String
![reverse_str](https://github.com/user-attachments/assets/49df0dd2-a959-4883-833e-19d56adf0180)