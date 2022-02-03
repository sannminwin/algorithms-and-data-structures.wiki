**Big-O** is a standard mathematical notation that shows how efficient an algorithm is in the worst-case scenario relative to its input size. To measure the efficiency of an algorithm, we need to consider two things:

* Time Complexity: How much time does it take to run completely?
* Space Complexity: How much extra space does it require in the process?

Big-O notation captures the upper bound to show how much time or space an algorithm would require in the worst case scenario as the input size grows. It is usually written as:

```f(n) = O(inputSize)f(n)=O(inputSize)```

## How is complexity calculated?

Time complexity is determined by taking two factors into account: the input size and the solution of the algorithm. Here’s a generic way to calculate the complexity:

* List down all the basic operations in the code
* Count the number of times each gets executed
* Sum all the counts to get an equation in terms of n

**Example:**
Let’s look at the following code and see how we can calculate its complexity if the input size is equal to n:

```javascript
function sum() {
 let sum = 0;
 for(let i = 0; i < 5; i++) {
  sum += i;
 }
 return sum;
}
```
Let’s list down all the statements along with their execution count:

| Operations | Num of Executions |
| -----------| ----------------- |
| let sum = 0 | 1 |
| for(let i = 0; i < 5; i++) | 5 |
| sum += i; | 5 |
| return sum  | 1 |



