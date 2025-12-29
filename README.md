# selectionsort
class Solution:     def selectionSort(self, arr):         n = len(arr)         for i in range(n):             min_idx = i             for j in range(i + 1, n):                 if arr[j] &lt; arr[min_idx]:                     min_idx = j             # swap after finding minimum             arr[i], arr[min_idx] = arr[min_idx], arr[i]         return arr
