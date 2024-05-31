# Searching Algorithms

## Definition
Searching is used for locating a “key” within a collection of data (an array, list, or other data collection representations). A search method returns the index/indices of where these keys are located.

## Different Types of Searching Algorithms
Two common types of searching algorithms include linear search and binary search.

### Linear Search
* Iterate through an entire array until the desired element is found.

* Linear Searching Steps
1. Start with the first element in an array and iterate through the entire array. Compare the current element with your desired value called the “key”.

2. If the current element is equal to the key, return the index of that element. Otherwise, move on to the next.

3. If reaching the end of the array and no element matches your key, return that the element is not in the array.

* Linear Search Code in Java

// Linear search in Java 

Public class LinearSearch {

    public static int search(int arr[], int key)
    {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == key)
                return i;
        }
        return -1;
    }

    // Driver code
    public static void main(String args[])
    {
        int arr[] = {2, 3, 4, 10, 40};
        int key = 10;

        // Function call
        int result = search(arr, key);
        if (result == -1)
            System.out.print(
                "Element is not present in array.");
        else
            System.out.print("Element is present at index " + result + “.”);
    }
}

* Time Complexity of Linear Search
> Best Case: O(1)

Occurs when the key is the first element.

> Worst Case: Ω(n)

Occurs when the key is the last element. 

> Average Case: Θ(n)

Occurs when the key is at a random spot in the array.

* Space Complexity of Linear Search

O(1) because no variable is used except for the one used to iterate through the array.