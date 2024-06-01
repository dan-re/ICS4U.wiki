# Selection Sort

## Definition
Repeatedly find the lowest/highest elements (according to the desired order) and put them at the beginning of the unsorted list until the array is sorted.

## Selection Sorting Steps
1. Find the lowest element in the unsorted array.

2. Place the lowest element at the beginning of the unsorted array.

3. Repeat until the array is completely sorted.

## Selection Sort Code in Java

    // Selection sort in Java

      import java.util.Arrays;

      public class SelectionSort {

      // Utility method: used to switch the positions of two elements
      private static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
      }

      // Method for sorting an array by selection sort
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

      // Driver code
      public static void main(String args[]) {
        int[] data = {20, 12, 10, 15, 2};
        data = selectionSort(data);
        System.out.println("Sorted Array in Ascending Order: ");
        System.out.println(Arrays.toString(data));
      }
    }

## Time Complexity of Selection Sort
* Worst case complexity: O(n2)

This is because of the nested loop in the code. The computer needs to compare an element with each element in the array, and then compare the next element with each element in the array, and then repeat. The worst case occur when the array is in descending order but you want to sort it in ascending order.

* Best case complexity: Ω(n2)

This occurs when the array is already sorted

* Average case complexity Θ(n2)

Occurs when all elements are in jumbled order (neither ascending nor descending)

## Space complexity of Selection Sort
O(1) because only the variable "temp" is used.
