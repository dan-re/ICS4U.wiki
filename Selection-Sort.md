# Definition
Selection sort is a sorting algorithm that repeatedly selects the smallest element from an unsorted list and place that element at the beginning of the list until the array is completely sorted.

# How it works
1. Set the first element as "minimum".

![image](https://github.com/dan-re/ICS4U/assets/138655138/6074300c-76aa-4b5a-b39f-9eedd61e4e0f)

2. Iterate through the array. If any value is smaller than the set minimum, assign that value as the new "minimum". 

![image](https://github.com/dan-re/ICS4U/assets/138655138/02cb99b8-4f88-4232-bf79-face49b1416d)

Find the lowest element in an array or list and switch its position with the element with the lowest index. Then, increase the base index by one. Find the lowest element between the element in that index and the last element, and switch its position with the new index. Repeat until it is sorted.