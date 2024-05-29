# Selection Sort

## Definition
Selection sort is a sorting algorithm that repeatedly selects the smallest element from an unsorted list and place that element at the beginning of the list until the array is completely sorted.

## How it works
1. Set the first element as "minimum".

![image](https://github.com/dan-re/ICS4U/assets/138655138/6074300c-76aa-4b5a-b39f-9eedd61e4e0f)

2. Iterate through the array. If any value is smaller than the set minimum, assign that value as the new "minimum". 

![image](https://github.com/dan-re/ICS4U/assets/138655138/02cb99b8-4f88-4232-bf79-face49b1416d)

3. After each iteration, the "minimum" value is placed at the beginning of the unsorted list.

![image](https://github.com/dan-re/ICS4U/assets/138655138/6f3dde08-2fd7-40a3-bdc6-5c4b9ca12f96)

4. For each iteration, indexing starts from the first unsorted element. Repeat steps 1-3 until the array is completely sorted.

![image](https://github.com/dan-re/ICS4U/assets/138655138/8679a7d0-ef1a-4db0-9ab0-28b5fa834ee1)

![image](https://github.com/dan-re/ICS4U/assets/138655138/1aa530e1-0b03-41e1-94a3-274659a8afb6)

![image](https://github.com/dan-re/ICS4U/assets/138655138/d372827e-9430-4cee-a8b2-490b14970852)

![image](https://github.com/dan-re/ICS4U/assets/138655138/87370e4a-99b3-43f0-8b6e-15cf75a70379)

## Selection Sort Code in Java

// Selection sort in Java

public class SelectionSort {

  private static void swap(int[] arr, int i, int j) {

    int temp = arr[i];
    arr[i] = arr[j];
    arr[j] = temp;

  }

  public static int[] selectionSort(int[] arr) {

    for (int i = 0; i < arr.length; i++) {
      int smallestNumber = i;
      for (int j = i + 1; j < arr.length; j++) {
        if (arr[smallestNumber] > arr[j]) {
          smallestNumber = j;
        }
      }
      swap(arr, i, smallestNumber);
    }
    return arr;

  }

  // driver code
  public static void main(String args[]) {

    int[] data = { 20, 12, 10, 15, 2 };
    SelectionSort ss = new SelectionSort();
    ss.selectionSort(data);
    System.out.println("Sorted Array in Ascending Order: ");
    System.out.println(Arrays.toString(data));

  }

}

## Time Complexity of Selection Sort
* Worst case complexity: O(n2)

This is because of the nested loop in the code. The computer needs to compare an element with each element in the array, and then compare the next element with each element in the array, and then repeat. The worst case occur when the array is in descending order but you want to sort it in ascending order.

* Best case complexity: O(n2)

This occurs when the array is already sorted

* Average case complexity O(n2)

Occurs when all elements are in jumbled order (neither ascending nor descending)

## Space complexity of Selection Sort
O(1) because only the variable "temp" is used.
