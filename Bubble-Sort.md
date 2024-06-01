# Bubble Sort

## Definition
Bubble sort is a sorting algorithm that repeatedly compares two adjacent values and swap them until they are in the intended order.

## Bubble Sorting Steps (Using Ascending Order)

1. Take two elements at the beginning of an array and compare them. If the first element is larger than the second, swap them.

2. Take the second element and compare it to the third one. If the second one is larger, swap them.

3. Repeat as you iterate through the array.

4. Iterate through the array again until the array is completely sorted.

## Bubble Sort Code in Java

    // Bubble sort in Java

    import java.util.Arrays;

    public class BubbleSort {

      // Utility method: used to switch the positions of two arrays
      private static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
      }

      // Method for sorting an array by bubble sort
      public static int[] bubbleSort(int[] arr) {
        int n = arr.length;
        int k = 0;
    
        while(k < n) {
          for (int i = 0; i < n - 1; i++) {
            if (arr[i] > arr[i + 1]) {
              swap(arr, i, i + 1);
            }
          }
          k++;
        }
        return arr;
      }

      // Driver code
      public static void main(String args[]) {
        int[] data = { 20, 12, 10, 15, 2 };
        data = bubbleSort(data);
        System.out.println("Sorted Array in Ascending Order: ");
        System.out.println(Arrays.toString(data));
      }
    }

## Time Complexity of Bubble Sort
* Worst case complexity: O(n2)

This is because of the nested loop in the code. The worst case occur when the array is in descending order but you want to sort it in ascending order.

* Best case complexity: Ω(n2)

This occurs when the array is already sorted

* Average case complexity Θ(n2)

Occurs when all elements are in jumbled order (neither ascending nor descending)

## Space complexity of Bubble Sort
O(1) because only the variable "temp" is used.
