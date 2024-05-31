# Sorting Algorithms

## Definition
A sorting algorithm is used to arrange elements in an array in a specific order. Most commonly, the order is either ascending or descending, although the ascending order is the more common one.

![image](https://github.com/dan-re/ICS4U/assets/138655138/922d884d-8dc8-4752-ba31-5bbd997c150e)

Above is an example of sorting in ascending order. There are various algorithms we can use to achieve this final results. Here is some basic sorting algorithms that beginning programmers can try.

## Basic Sorting Algorithms

### [[Bubble Sort]]: 
Compare an element with the element next to it, then switch the positions of those two elements according to the desired order. Iterate through the array repeatedly until it is sorted.

### [[Selection Sort]]: 
Repeatedly find the lowest/highest elements (according to the desired order) and put them at the beginning of the unsorted list until the array is sorted.

### [[Insertion Sort]]: 
Divide an array into two parts, one is sorted and the other is unsorted. Iterate through the unsorted side and transfer every element in this side to the sorted side, with smaller value to the left and larger number to the right of the sorted part (if using ascending order). 

### [[Merge Sort]]: 
Repeatedly divide an array into smaller subarrays, then sort these subarrays, then merging them back together to obtain a sorted product.

## Complexity of Sorting Algorithms
The efficiency of a sorting algorithm is determined by the time complexity and space complexity of the algorithm.
1. Time complexity: the time it takes an algorithm to sort an array or list. Represented by 3 different notations:
* Big-O Notation (O): the maximum amount of time an algorithm takes to sort an array
* Omega Notation (Ω): the minimum amount of time an algorithm takes
* Theta Notation (Θ): the average amount of time an algorithm takes
2. Space complexity: the total amount of memory used by an algorithm for a complete execution.

Generally, an efficient algorithm is one that takes less time and/or less space. However, time and space complexity are disproportional to each other. An algorithm that takes less time most likely will take more space in the computer's memory. An example for that is merge sort.