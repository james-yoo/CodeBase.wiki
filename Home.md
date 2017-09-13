Welcome to the CodeBase wiki!
Code suite for sample algorithms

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
