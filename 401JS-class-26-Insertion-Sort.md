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

The For loop is initiated with i = 1, j is set to 0 (i-1), and temp is set 4 (arr[i].  In the While loop The number 8 at index 0 is greater than 4, 8 is placed into the index 1 and j is set to -1, 4 in index 0

| j | i | arr[j] | temp |        arr        |
|---|---|--------|------|-------------------|
| 0 | 1 |    8   |   4  | [4,8,23,42,16,15] |
