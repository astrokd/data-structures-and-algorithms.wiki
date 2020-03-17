# Insertion Sort: Class 26 Code Challenge blog

```  
InsertionSort(int[] arr)
  
    FOR i = 1 to arr.length
    
      int j <-- i - 1
      int temp <-- arr[i]
      
      WHILE j >= 0 AND temp < arr[j]
        arr[j + 1] <-- arr[j]
        j <-- j - 1
        
      arr[j + 1] <-- temp
```

Input Array: `[8,4,23,42,16,15]`

### Pass 1

The For loop is initiated with i = 1, j is set to 0 (i-1), and temp is set 4 (arr[i]).  In the While loop the number 8 at index 0 is greater than 4, 8 is placed into index 1 and j is set to -1.  This while loop ends and 4 (temp) is placed in index 0.

| j | i | arr[j] | temp |        arr        |
|---|---|--------|------|-------------------|
| 0 | 1 |    8   |   4  | [4,8,23,42,16,15] |

### pass 2

In the for loop i = 2, j is set to 1, and temp is set 23.  In the While loop 23 is greater than 8 so the loop is terminated.  The value in temp is assigned to arr[j+1] aka arr[i] (it doesn't move).

| j | i | arr[j] | temp |        arr        |
|---|---|--------|------|-------------------|
| 1 | 2 |   8    |  23  | [4,8,23,42,16,15] |

### pass 3

In the for loop i = 3, j is set to 2, and temp is set 42.  In the While loop 42 is greater than 23 so the loop is terminated.

| j | i | arr[j] | temp |        arr        |
|---|---|--------|------|-------------------|
| 2 | 3 |   23   |  42  | [4,8,23,42,16,15] |

### pass 4

In the for loop i = 4, j is set to 3, and temp is set 16.  In the While loop at index 0 is greater than 4, 8 is placed into index 1 and j is set to -1.

| j | i | arr[j] | temp |        arr        |
|---|---|--------|------|-------------------|
| 3 | 4 |   42   |  16  | [4,8,16,23,42,15] |