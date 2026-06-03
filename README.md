# Selection Sort Algorithm Implementation and Analysis

## Overview

This project demonstrates the implementation, testing, and analysis of the Selection Sort algorithm. The goal of this assignment is to strengthen understanding of sorting algorithms through practical coding, algorithm analysis, and performance evaluation.

The program sorts arrays of integers in ascending order using the Selection Sort technique and includes multiple test cases to validate correctness under different scenarios.

## Features

* Implementation of the Selection Sort algorithm
* Sorting arrays in ascending order
* Multiple test cases including edge cases
* Time and space complexity analysis
* Stability discussion and algorithm observations
* Optional enhancement for descending order sorting

## How to Run

```bash
python3 test_selection_sort.py
```

This runs the full test suite, performance analysis, and stability demonstration.

## Test Cases Included

The project tests the algorithm using:

* Randomly generated arrays
* Already sorted arrays
* Reverse sorted arrays
* Arrays with duplicate values
* Arrays with all identical elements
* Empty arrays
* Single-element arrays
* Two-element arrays (sorted and unsorted)
* Negative numbers
* Mixed positive and negative numbers
* Large values

## Algorithm Analysis

### Time Complexity

Selection Sort uses two nested loops:

* The outer loop selects the current index
* The inner loop searches for the minimum element

Because each element is compared against the remaining unsorted elements, the total number of comparisons grows quadratically.

| Case     | Complexity |
|----------|------------|
| Best     | O(n²)     |
| Average  | O(n²)     |
| Worst    | O(n²)     |

### Space Complexity

Selection Sort is an in-place sorting algorithm because it only uses a small constant amount of additional memory during execution.

* **Space Complexity:** O(1)

### Stability

Selection Sort is generally considered **unstable** because swapping elements can change the relative order of duplicate values.

For example, if two equal elements exist and one is swapped ahead of the other, their original order may not be preserved. The program includes a demonstration of this behavior.

## Technologies Used

* Python 3
* Standard libraries only (`time`, `random`)

## Learning Outcomes

Through this assignment, I learned:

* How Selection Sort works internally
* How nested loops affect performance
* The importance of algorithm efficiency
* The difference between stable and unstable sorting algorithms
* How to design effective test cases

## Conclusion

This project provided hands-on experience with one of the fundamental sorting algorithms in computer science. While Selection Sort is simple to understand and implement, its O(n²) time complexity makes it inefficient for large datasets compared to modern sorting algorithms.
