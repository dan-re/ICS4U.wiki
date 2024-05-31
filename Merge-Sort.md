# Merge Sort

## Definition
Repeatedly divide an array into smaller subarrays, then sort these subarrays, then merging them back together to obtain a sorted product.

## Merge Sorting Steps (Using Ascending Order)
1. Divide an array into two smaller halves recursively until each element is in its own array.

2. Merge two smallest arrays together, with the smaller one to the beginning of the newly combined array and the larger one to the end.

3. Repeat step two until the array is completely sorted.

## Merge Sort Code in Java

// Merge sort in Java

import java.util.Arrays;

public class MergeSort {

  // Method for recursively dividing an array into smaller subarrays, as well as for sorting an array by merge sort

  public static void mergeSort(int[] arr) {

    int n = arr.length;
    int mid = n / 2;
    int[] l = new HockeyPlayer[mid];
    int[] r = new HockeyPlayer[n - mid];

    if (n < 2) {
      return;
    }

    for (int i = 0; i < mid; i++) {
      l[i] = arr[i];
    }

    for (int j = mid; j < n; j++) {
      r[j - mid] = arr[j];
    }

    mergeSort(l);
    mergeSort(r);
    merge(arr, l, r);

  }

  private static void merge(int[] arr, int[] l, int[] r) {

    int left = l.length;
    int right = r.length;
    int i = 0, j = 0, k = 0;

    while (i < left && j < right) {
      if (l[i] <= r[j]) {
        arr[k++] = l[i++];
      } else {
        arr[k++] = r[j++];
      }
    }

    while (i < left) {
      arr[k++] = l[i++];
    }

    while (j < right) {
      arr[k++] = r[j++];
    }

  }

  // Driver code

  public static void main(String args[]) {

    int[] data = { 20, 12, 10, 15, 2 };
    data = mergeSort(data);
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
