# Searching Algorithms

## Definition
Searching is used for locating a “key” within a collection of data (an array, list, or other data collection representations). A search method returns the index/indices of where these keys are located.

## Different Types of Searching Algorithms
Two common types of searching algorithms include linear search and binary search.

### Linear Search
Iterate through an entire array until the desired element is found.

Linear Searching Steps
1. Start with the first element in an array and iterate through the entire array. Compare the current element with your desired value called the “key”.

2. If the current element is equal to the key, return the index of that element. Otherwise, move on to the next.

3. If reaching the end of the array and no element matches your key, return that the element is not in the array.

Linear Search Code in Java

// Linear search in Java 

Public class LinearSearch {

    public static int search(int arr[], int key) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == key)
                return i;
        }
        return -1;
    }

    // Driver code
    public static void main(String args[]) {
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

Time Complexity of Linear Search
* Best Case: O(1) - Occurs when the key is the first element.

* Worst Case: Ω(n) - Occurs when the key is the last element. 

* Average Case: Θ(n) - Occurs when the key is at a random spot in the array.

Space Complexity of Linear Search

* O(1) because no variable is used except for the one used to iterate through the array.

### Binary Search
Compare the middle value of a sorted array with the key. If the middle value is equal to the key, return the index of that element. If the key is larger than the middle value, choose the right half to continue with the process, and compare the middle value of this new array with the key again. Choose the left half is the key is smaller. Repeat until the key is found or the array is exhausted.

Binary Searching Steps
1. Find the middle value of a sorted array.

2. Return the middle value if it is equal to the key. If the key is larger than the middle value, move the search space to the right half of the middle value. If it is smaller, move the search space to the left half.

3. Repeat step 2 until the key is found or the array is exhausted.

Binary Search Code in Java

// Binary search in Java

Public class BinarySearch {
  
    // Returns index of key if it is present in arr.

    Public int binarySearch(int arr[], int key) {

        int low = 0, high = arr.length - 1;
        while (low <= high) {
            int mid = arr.length / 2;

            // Check if key is present at mid
            if (arr[mid] == key)
                return mid;

            // If key greater, ignore left half
            if (arr[mid] < key)
                low = mid + 1;

            // If key is smaller, ignore right half
            else
                high = mid - 1;
        }

        // If we reach here, then element was
        // not present
        return -1;

    }

    // Driver code
    Public static void main(String args[]) {

        BinarySearch ob = new BinarySearch();
        int arr[] = {2, 3, 4, 10, 40};
        int n = arr.length;
        int key = 10;
        int result = ob.binarySearch(arr, key);
        if (result == -1)
            System.out.println(
                "Element is not present in array");
        else
            System.out.println("Element is present at index " + result + “.”);

    }

}

Time Complexity of Binary Search
* Best Case: O(1) - When the key is the middle value of the original array.
* Worst Case: Ω(log(n)) - When the key is found at the beginning or end of the original array.
* Average Case: Θ(log(n)) - When the key is at a random position in the original array.

Space Complexity of Binary Search
* O(1) for iterative binary search (as shown in the code example above). This is because of the fixed number of variables used for the operation, no matter how big or small the array size is.