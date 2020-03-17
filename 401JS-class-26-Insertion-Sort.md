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
| j | i | temp | arr[j] | arr |
|---|---|---|---|---|
| 0 | 1 |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |