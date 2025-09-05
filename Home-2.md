### 1. Unique Array [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)

* Unique Array Using Set Method
`const array = [1,1,2,3,4,4,5];`

`const uniqArray = [...new Set(array)]; `
`console.log("uniqArray"); // [1, 2, 3, 4, 5]`

1. new Set(array) creates a new Set from the array, which automatically removes duplicates.
2. [...new Set(array)] converts the Set back into an array using the spread operator (...).

![deblicate](https://github.com/user-attachments/assets/f159ea2c-e72e-4434-9d37-47fef08a10c3)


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

![1000126709](https://github.com/user-attachments/assets/2795fe49-e397-433f-9160-87b7a75e8725)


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

### 4. Reverse String [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)
![reverse_str](https://github.com/user-attachments/assets/49df0dd2-a959-4883-833e-19d56adf0180)

### 5. Count Vowels and Print [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)
![Vowels count](https://github.com/user-attachments/assets/1208bf1b-447f-4567-855e-ebdd467c28a5)

### 6. Age & Name from object [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)
![Age and name from object](https://github.com/user-attachments/assets/87d2fc39-f880-4cc2-b3f9-3dd21e1604b0)

### 7. SorByName [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)

![sortByName](https://github.com/user-attachments/assets/a79aaef7-4658-4877-afc3-7c036ff037b4)

### 8. Word Count [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)
![1000126708](https://github.com/user-attachments/assets/1c9f24e8-a2b9-489f-8305-b754d0087646)



### 9. Nested array to normal array [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki/Home-2#wiki-pages-box)

<img width="1550" height="718" alt="image" src="https://github.com/user-attachments/assets/db42c07b-dad3-4cc5-8889-4028bd1e014d" />
<img width="1620" height="1050" alt="image" src="https://github.com/user-attachments/assets/bc9ed8c9-3ad3-4b46-834b-bb9be07343f2" />


