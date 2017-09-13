Welcome to the CodeBase wiki!  
Code suite for sample algorithms
  
# swap
```
#include<iostream>

void swap(int &a, int &b)
{
  int temp = a;
  a = b;
  b = temp;
}

int main()
{
  int a = 10, b = 20;
  swap(a, b);
  printf("a : %d, b : %d", a, b);
  return 0;
}
```
  
# binary search
```
#include <stdio.h>
int binarySearch(int arr[], int index, int size, int num)
{
    //printf("index is %d, size is %d", index, size);
    if(arr[index] == num)
        return index;
    else if(arr[size] == num)
        return size;
    else
    {
        int new_index = (size+1)/2;
        printf("index is %d\n", new_index);
        
        if(arr[new_index] == num)
            return new_index;
        else if(arr[new_index] < num)
            binarySearch(arr, new_index+1, size, num);
        else
            binarySearch(arr, index, new_index, num);
    }
    
}

int main(void)
{
   int arr[] = {2, 3, 4, 10, 40};
   int n = sizeof(arr)/ sizeof(arr[4]);
   int x = 30;
   
   int ret_index = binarySearch(arr,0, n-1,x);
   
   printf("index of %d is %d", x, ret_index);
   
   return 0;
}
```
  
# Quick Sort
```
/* C implementation QuickSort */
#include<stdio.h>

/* Function to print an array */
void printArray(int arr[], int size)
{
    int i;
    for (i=0; i < size; i++)
        printf("%d ", arr[i]);
    printf("\n");
}

// A utility function to swap two elements
void swap(int* a, int* b)
{
    int t = *a;
    *a = *b;
    *b = t;
}

/* This function takes last element as pivot, places
   the pivot element at its correct position in sorted
    array, and places all smaller (smaller than pivot)
   to left of pivot and all greater elements to right
   of pivot */
int partition (int arr[], int low, int high)
{
    int pivot = arr[high];    // pivot
    int i = (low - 1);  // Index of smaller element

    for (int j = low; j <= high- 1; j++)
    {
        // If current element is smaller than or
        // equal to pivot
        if (arr[j] <= pivot)
        {
            i++;    // increment index of smaller element
            swap(&arr[i], &arr[j]);
        }
    }
    printArray(arr, 6);
    swap(&arr[i + 1], &arr[high]);
    printArray(arr, 6);
    return (i + 1);
}

/* The main function that implements QuickSort
 arr[] --> Array to be sorted,
  low  --> Starting index,
  high  --> Ending index */
void quickSort(int arr[], int low, int high)
{
    if (low < high)
    {
        /* pi is partitioning index, arr[p] is now
           at right place */
        int pi = partition(arr, low, high);

        // Separately sort elements before
        // partition and after partition
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}

// Driver program to test above functions
int main()
{
    int arr[] = {10, 7, 8, 9, 1, 5};
    int n = sizeof(arr)/sizeof(arr[0]);
    
    printf("Initial array: ");
    printArray(arr, n);
    
    quickSort(arr, 0, n-1);
    
    printf("Sorted array: ");
    printArray(arr, n);
    return 0;
}
```
  
Interview Questions

1.Piece of code with static variable and whether the function is thread safe  
2.Simple program on string  
3.Big and little endian  
4.negative of a number  
5.Client & server communication using sockets  
6.structure padding  
7.Piece of code and find the errors. One was pass by reference, and the other was simple on range check.  
8.Questions on resume and previous project work   
  
It started with C questions:  
-storage classes in C  
-Dynamic memory allocation  
-Binary tree and its time complexity  
-different sorting methods, and asked to explain quick sort, time complexities  
-what is linked list, what is its time complexity  
-asked to write atoi function code using screen share  
  
Operating Systems:  
-what is a thread  
-context switching  
-inter process communication  
-preemptive and non preemptive process  
and other things which I had never heard before and don't even remember.    
  
Interview Questions  
  
Phone Interview:  
1. What is Static keyword  
2. What is for loop  
3. What are differences between Struct and Union  
4. What is Binary Tree inorder traversal  
5. What is Binary Heap  
6. Is Binary Heap totally in order  
7. What is Cache  
8. IPv4 IPv6 differences  
9. What are two parts of IPv6 addresses  
10. Programming: Byte Reverse of an integer  
  
Onsite:  
4 technical, 1 director lunch, 1HR  
Round1  
All previous projects in details.  
C programming:  
Sort an integer array. Time Complexity.  
  
Round2  
Projects in detail.  
Programming: Binary Tree inorder Traversal.  
Stack overflow  
  
Round3  
A lot of questions in C, OS, Network  
1) OSI 7 layers  
2) TCP UDP  
3) Static keyword  
4) Struct union differences  
5) Sizeof()  
6) When to use pass by value and pass by reference  
7) Process vs Thread  
8) Memory leak  
9) Context switch  
10) Stack vs Heap  
11) Interrupt  
12) Priority inversion  
13) Memory corruption  
14) Deadlock  
  
Programming  
1) Output numbers of 1 in an integer  
2) Given a number, if it is fibonacci number, output true, else false.  
  
Round4  
1) Static keyword  
2) Priority Inversion  
3) Context switch  
4) Stack overflow  
5) Struct vs union  
6) Stack vs heap  
7) Memory map  
  
Programming:  
1)Reverse Bits of an unsigned 16-bit integer  
2)All non-negative integers. First Array is missing a number to form the second array (the missing number is replaced by 0). And then shuffle the second array. Try to find the missing number.  
  
Lunch interview:  
Just check my background and then chat:)  
