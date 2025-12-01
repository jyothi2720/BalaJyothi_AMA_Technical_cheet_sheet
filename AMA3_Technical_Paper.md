# AMA3 Technical Sheet

1. Explain scopes in JS ?
2. If there is a single element in tuple, then it is a tuple or not?
3. What is the difference between for loop and forEach method?
4. Difference type of selectors in SQL?
5. Explain me what is reduce in JS?
6. What does "order by" do in SQL?
7. What is objects in JS?
8. Difference  b\w == and === ?
9. What does display none do?
10. Ways to declare variables in JS?
11. Diff b\w synch and asynch?
12. Use of alter keyword in SQL?


## 1. Explain scopes in JS ?

* Scope decides where a variable is accessible in a program.

### Types of Scope

**Global Scope**
Variables declared outside any function/block. Accessible anywhere.

**Function Scope**
Variables declared inside a function using var. Accessible only inside that function.

**Block Scope**
Variables declared with let or const inside {}. Accessible only inside that block.

## 2. If there is a single element in tuple, then it is a tuple or not?
If a tuple contains only one element, it is considered a tuple only when a comma is added.
``` python
x = (10)      # Not a tuple → just an integer
y = (10,)     # This is a tuple
```
## 3. What is the difference between for loop and forEach method?

### Difference between **for Loop** and **forEach()**

| Feature          | for Loop                          | forEach()                         |
|------------------|------------------------------------|------------------------------------|
| **Type**         | Traditional loop                   | Array method                       |
| **Break/Continue** | Allowed                         | Not allowed                        |
| **Works on**     | Any iterable (numbers, strings, arrays) | Only arrays                   |
| **Syntax**       | Manual index handling              | Automatic element access           |

## 4. Difference type of selectors in SQL?
SQL selectors/filtering keywords include:

**SELECT –** choose columns

**WHERE –** filter rows

**LIKE –** pattern matching

**IN –** match from a list

**BETWEEN –** range selection

**DISTINCT –** remove duplicates

## 5. Explain me what is reduce in JS?
* The reduce() method executes a reducer function on each array element and returns a single value.

Example
``` JavaScript
const arr = [1, 2, 3];
const sum = arr.reduce((acc, curr) => acc + curr, 0);
console.log(sum); // 6
```

**Used for:** sum, average, max/min values, flattening arrays, etc.

## 6. What does "order by" do in SQL?
ORDER BY sorts the result in ascending (default) or descending order.
``` sql
SELECT * FROM employees ORDER BY salary DESC;
```
## 7. What is objects in JS?
An object is a collection of key-value pairs (properties + methods).
``` JavaScript
const person = {
  name: "Bala",
  age: 22,
  greet: function() {
    console.log("Hello!");
  }
};
```
## 8. Difference  b\w == and === ?
### Difference between **==** and **===**

| Operator | Meaning                                             | Example                 |
|----------|-----------------------------------------------------|--------------------------|
| **==**   | Loose equality (checks value only, does type conversion) | `"5" == 5 → true`   |
| **===**  | Strict equality (checks value + type)               | `"5" === 5 → false` |

## 9. What does display none do?
* Completely removes the element from the page layout

* Does not occupy space

* Opposite of visibility: hidden (hidden but space preserved)

## 10. Ways to declare variables in JS?

| Keyword | Scope     | Reassign | Redeclare | Notes                           |
|---------|-----------|----------|-----------|---------------------------------|
| **var** | function  | yes      | yes       | old way, not recommended        |
| **let** | block     | yes      | no        | modern & safe                   |
| **const** | block   | no       | no        | used for constants (fixed value) |

## 11. Diff b\w synch and asynch?
**Synchronous**

* Executes line by line

* Next line waits for previous one

* Blocking behavior

**Asynchronous**

* Doesn't wait for previous tasks

* Uses callbacks, promises, async/await

* Non-blocking

## 12. Use of alter keyword in SQL?

**ALTER** is used to **modify an existing table structure.**

**Example**
``` sql
ALTER TABLE students ADD age INT;
```