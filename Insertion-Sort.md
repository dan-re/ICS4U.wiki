# Insertion Sort

## Definition
Assume that the first element is already sorted, select the next element in the array. If the next element is smaller than the first, we put it before the first. If it is larger, put it after. Repeat for other unsorted elements until the array is sorted.

## Insertion Sorting Steps (Using Ascending Order)

1. Take the first element and compare it to the second. If the second one is smaller, put it before the first. Otherwise, put it after.

2. Compare the second element with the third. Put the third element in the right spot with respect to the second one. (If it is smaller, then you need to compare it with the first one as well.)

3. Repeat until the array is completely sorted.

## Insertion Sort Code in Java

    // Insertion sort in Java

    import java.util.Arrays;

    public class InsertionSort {

      // Utility method: used to switch the positions of two elements
      private static void swap(int[] arr, int i, int j) {
         int temp = arr[i];
         arr[i] = arr[j];
         arr[j] = temp;
      }

      // Method for sorting an array by insertion sort
      public static void insertionSort(int[] arr) {
        int i = 1;
        while (i < arr.length) {
          int j = i;
          while (j > 0 && arr[j-1] > arr[j]) {
            swap (arr, j, j - 1);
            j--;
          }
          i++;
        }
      }

      // Driver code
      public static void main(String args[]) {
         int[] data = { 20, 12, 10, 15, 2 };
         data = insertionSort(data);
         System.out.println("Sorted Array in Ascending Order: ");
         System.out.println(Arrays.toString(data));
      }
    }

## Time Complexity of Insertion Sort
* Worst case complexity: O(n2)

This is because of the nested loop in the code. The worst case occur when the array is in descending order but you want to sort it in ascending order.

* Best case complexity: Ω(n2)

This occurs when the array is already sorted

* Average case complexity Θ(n2)

Occurs when all elements are in jumbled order (neither ascending nor descending)

## Space complexity of Insertion Sort
O(1) because only the variable "temp" is used.
