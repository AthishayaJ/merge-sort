# Merge Sort

**Merge Sort** is a classic **Divide and Conquer sorting algorithm** that splits an array into halves, sorts each half recursively and merge them back into a sorted array.
It is **stable**, **predictable** and works well even for **large datasets**.

---

## How Merge Sort Works
The process involves three main steps:
- Divide: The algorithm repeatedly splits the unsorted list into two halves until each sublist contains only one element. A list with a single element is considered sorted by definition.
- Conquer: This is the recursive sorting of each half.
- Combine (Merge): The core of the algorithm involves merging adjacent pairs of sorted sublists to produce new, larger sorted sublists. This merging process compares the first elements of the two sublists, placing the smaller element into a new array, and repeating until all elements from both halves are in the new combined list in sorted order. 

This process continues until only one fully sorted list remains. 

---

## Complexity Analysis
Merge sort's performance is highly predictable, making it a reliable choice for various applications. 

|Feature  | 	Performance |	Description   |
|---------|-----------------|-------------|
|Time Complexity (Best, Average, Worst Case)  |	O(n log n)  |	The algorithm's time complexity is consistent across all cases because it always divides the array in half and performs a linear-time merge operation at each level of recursion. |
|Space Complexity  |	O(n)  |	Standard implementations require an additional temporary array proportional to the input size to facilitate the merging process, thus it is not an in-place algorithm. |
| Stability |	Stable |	Merge sort preserves the relative order of equal elements as they appeared in the original input, which can be useful when sorting data with multiple fields. |

---
## Visual Example

![Merge Sort Diagram](image/merge-sort-example.png)

---
### Why Merge Sort?
- Stable and predictable
- Works efficiently with large datasets
- Easy to implement recursively
- Good for linked lists and complex data

---

## File Structure

    mergesort/
    ├── README.md                 # This file with full explanation
    ├── src/                      # Source code in different languages
    │   ├── mergesort.cpp
    │   ├── mergesort.py
    │   └── mergesort.java
    └── images/                   # Diagram showing merge sort steps
        └── merge-sort-example.png

---
## Author
Athishaya J